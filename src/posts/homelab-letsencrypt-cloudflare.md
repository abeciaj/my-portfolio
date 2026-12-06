---
title: Trusted HTTPS for a Private Homelab with Let's Encrypt and Cloudflare DNS
date: 2026-12-05
summary: Replacing a private CA with one Let's Encrypt wildcard certificate, issued through Cloudflare's DNS API, so every device trusts the homelab's apps without installing anything, while the apps stay unreachable from the internet.
tags: [homelab, kubernetes, cert-manager, tls, cloudflare, security]
draft: false
---

In [Trusted HTTPS in a k8s Homelab with cert-manager](/blog/k8s-cert-manager), I set up a private certificate authority, the Homelab CA, that issued certificates for `*.home.lab`. It worked well on my laptop. Then I opened Home Assistant on my iPhone over [Tailscale](/blog/homelab-tailscale-cgnat) and got "Your connection is not private".

Nothing was wrong. The phone had simply never been told to trust my CA. Every device needs that once, and on an iPhone it means AirDropping a file, installing a profile, then finding the **Certificate Trust Settings** switch three menus deep. It's fine for one phone. It's not fine for every new device, or for family and guests.

This post replaces the Homelab CA with one **Let's Encrypt** certificate that every device already trusts, without making anything reachable from the internet.

Everything is in [abeciaj/k8s-homelab](https://github.com/abeciaj/k8s-homelab) under `cert-manager/`, and the Pi-hole side in [abeciaj/ansible-homelab](https://github.com/abeciaj/ansible-homelab).

## Why not Cloudflare's own certificates

My domain's DNS is on Cloudflare, so Cloudflare's certificates were the first thing I looked at. Neither kind fits private apps:

| Cloudflare option | Trusted by | Why it doesn't fit |
| --- | --- | --- |
| **Origin CA certificates** (downloadable, up to 15 years) | Only Cloudflare's own proxy | Browsers and phones connecting directly show the same warning as before. I'd be back to installing a CA on every device. |
| **Edge certificates** (Universal SSL) | Every browser | They live on Cloudflare's servers and can't be downloaded. They only work if traffic goes through Cloudflare, which means publishing the apps and letting Cloudflare decrypt everything. |

What does fit is Cloudflare as the **DNS provider** for Let's Encrypt.

## Let's Encrypt without exposing anything

Let's Encrypt has to check that you control a name before it issues a certificate. The usual check connects to your server over HTTP, which needs it reachable from the internet. Mine aren't, and behind CGNAT they couldn't be.

The **DNS-01** challenge checks a DNS record instead:

1. cert-manager asks Let's Encrypt for a certificate.
2. Let's Encrypt replies with a random token.
3. cert-manager publishes it as a TXT record, `_acme-challenge.home.jayabecia.com`, through Cloudflare's API.
4. Let's Encrypt looks the record up, sees the token, and issues the certificate.
5. cert-manager deletes the record.

Nothing connects to the homelab at any point. My public IP isn't involved either, because there's no public record pointing at it.

## Picking the name

Let's Encrypt only issues certificates for real domains, so `home.lab` had to go. I could have used `ha.jayabecia.com` directly, but there's a reason to keep a subdomain: **`*.home.jayabecia.com`**.

- **Certificate Transparency.** Every publicly trusted certificate is published in public logs. With one certificate per app, anyone could list `ha`, `grafana`, `forgejo` and `pihole` under my domain. A wildcard publishes only `*.home.jayabecia.com`.
- **Limited damage if a key leaks.** The wildcard's private key lives in the cluster and on the Pi-hole box. A wildcard for `*.jayabecia.com` would also be valid for `www.jayabecia.com`, so a leaked key could be used to impersonate my public website. `*.home.jayabecia.com` can't.

## The Cloudflare API token

cert-manager needs a token that can edit DNS records. In Cloudflare: **My Profile → API Tokens → Create Custom Token**:

- **Permissions**: Zone → DNS → Edit, and Zone → Zone → Read
- **Zone Resources**: Include → Specific zone → `jayabecia.com`
- **IP filtering**: none. Behind CGNAT my public IP isn't stable, so a filter would break renewals.

Even scoped to one zone, this token can change every DNS record of my domain, including the website's. It only exists as a Kubernetes Secret in the `cert-manager` namespace. The install script reads it from the terminal without showing it, so it never sits in a file, an argument or shell history.

## The cert-manager setup

`cert-manager/letsencrypt.yaml` holds four objects. Two `ClusterIssuer`s, one for Let's Encrypt's staging service, for testing without hitting rate limits, and one for production:

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    privateKeySecretRef:
      name: letsencrypt-account
    solvers:
      - dns01:
          cloudflare:
            apiTokenSecretRef:
              name: cloudflare-api-token
              key: api-token
        selector:
          dnsZones:
            - jayabecia.com
```

One wildcard `Certificate` in `kube-system`, next to Traefik:

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: wildcard-home
  namespace: kube-system
spec:
  secretName: wildcard-home-tls
  dnsNames:
    - "*.home.jayabecia.com"
  privateKey:
    algorithm: RSA
    size: 2048
  issuerRef:
    group: cert-manager.io
    kind: ClusterIssuer
    name: letsencrypt
```

RSA rather than ECDSA because Pi-hole serves this certificate too, and its documentation only shows RSA keys.

And a Traefik `TLSStore` that makes it the default certificate:

```yaml
apiVersion: traefik.io/v1alpha1
kind: TLSStore
metadata:
  name: default
  namespace: kube-system
spec:
  defaultCertificate:
    secretName: wildcard-home-tls
```

The `TLSStore` is what keeps the rest simple. Before, each Ingress asked cert-manager for its own certificate, stored in its own namespace. Now an Ingress only turns TLS on and names no certificate, and Traefik serves the wildcard:

```yaml
metadata:
  annotations:
    traefik.ingress.kubernetes.io/router.entrypoints: websecure
    traefik.ingress.kubernetes.io/router.tls: "true"
spec:
  rules:
    - host: grafana.home.jayabecia.com
```

### Split DNS and the challenge check

Before telling Let's Encrypt to look, cert-manager checks that the TXT record is visible. By default it asks the cluster's DNS, and my nodes resolve through Pi-hole, which answers `*.home.jayabecia.com` itself. To keep that check honest, cert-manager asks public resolvers only:

```yaml
extraArgs:
  - --dns01-recursive-nameservers-only
  - --dns01-recursive-nameservers=1.1.1.1:53,9.9.9.9:53
```

## Where the names resolve

The certificate is public; the names' addresses are not. [Pi-hole](/blog/homelab-pihole) holds the only records for them, so they resolve on my LAN and, through Tailscale's DNS setting, on my own devices anywhere. Asking public resolvers gets nothing:

```
1.1.1.1  NXDOMAIN
8.8.8.8  NXDOMAIN
9.9.9.9  NXDOMAIN
pi-hole  192.168.0.151
```

So the internet learns that `*.home.jayabecia.com` has a Let's Encrypt certificate, and nothing else: not the app names, not my IP, not a way in.

## What got simpler

- **No CA on any device.** My iPhone, my laptop and any guest's phone trust the apps out of the box.
- **CI jobs trust Forgejo as they are.** Forgejo's runner used to mount the Homelab CA into every job container and configure Git and Node to trust it for one host. With a publicly trusted certificate, all of that is gone.
- **One certificate instead of one per app**, renewed in one place.

## What got slightly harder

**Renewals are more frequent.** Let's Encrypt certificates last 90 days, and cert-manager renews them 30 days before expiry. In the cluster that's automatic. The Pi-hole box, though, gets a copy of the wildcard from the Ansible playbook, and only when the playbook runs:

```bash
ansible-playbook site.yml -K --limit inf1 --tags pihole_cert
```

So that runs once a month. If cert-manager can't renew, for example because the Cloudflare token was revoked, the `CertificateNotReady` alert in Grafana fires.

## Checking it

```bash
kubectl get certificate -n kube-system wildcard-home     # READY True

openssl s_client -connect 192.168.0.151:443 -servername grafana.home.jayabecia.com \
  </dev/null 2>/dev/null | grep -E 'issuer=|Verify return code'
```

The issuer is Let's Encrypt, and `Verify return code: 0 (ok)` means the chain is trusted with no extra CA, from any device.

## Retiring the Homelab CA

Once every app has moved over, remove the Homelab CA from the devices that trusted it: on a Mac under Keychain Access → System, on an iPhone under Settings → General → VPN & Device Management. The CA could only ever sign `home.lab` names, thanks to its name constraint, but a CA nothing uses shouldn't stay trusted.

## Good to know

- **Test with the staging issuer.** Let's Encrypt limits how often you can get a certificate for the same names. Point the `Certificate` at `letsencrypt-staging` while trying changes, and switch back once it works.
- **The wildcard covers one level.** `ha.home.jayabecia.com` works; `a.b.home.jayabecia.com` doesn't.
- **A new app** needs only `router.tls: "true"` on its Ingress and a record in Pi-hole's local DNS.
