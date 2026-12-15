---
title: Pi-hole on Its Own Box, Hardened with Ansible
date: 2026-12-05
summary: Network-wide ad blocking on a dedicated mini PC outside the k3s cluster, installed unattended and hardened by the same Ansible playbook that runs the cluster, plus the DNS surprises that came with it.
tags: [homelab, ansible, pi-hole, dns, security]
draft: false
---

[Pi-hole](https://pi-hole.net) blocks ads and trackers for every device on the network by being its DNS server. This post adds it to the homelab from the [Back to On-Prem](/blog/back-to-on-prem-part-1) series, but not on the k3s cluster. It gets its own machine, set up by the same Ansible playbook as the cluster in [Part 2](/blog/back-to-on-prem-part-2), with the same hardening.

Everything is in [abeciaj/ansible-homelab](https://github.com/abeciaj/ansible-homelab).

## Why its own box

Once the router hands out Pi-hole as the DNS server, every device in the house depends on it. When Pi-hole is down, nothing resolves, and to everyone at home the internet looks broken.

On the cluster, DNS would depend on Kubernetes: a k3s upgrade, a drained node or a bad network policy would take name resolution down for the whole house. A separate machine keeps the two apart.

The box is an **HP EliteDesk 800 G2 Mini** (i5-6500T, 8GB RAM, 256GB SSD) running Debian 13, called `inf1`. It's far more than Pi-hole needs, which leaves room for other infrastructure later. No Docker and no Kubernetes: Pi-hole runs straight on the OS.

## Why Ansible for one machine

Pi-hole's installer is one interactive command, so doing it by hand is tempting. Two things made the playbook worth it:

- **DNS has to come back fast.** If the box dies, reinstalling Debian and running one command beats reconstructing what I did months ago.
- **The hardening already existed.** Key-only SSH, fail2ban, a default-deny firewall, automatic security updates and kernel hardening were all in the playbook from Part 2. None of it is specific to Kubernetes.

## One inventory for both

Every play used to target the `k3s_cluster` group. The inventory now has a `dns` group for the new box, and a parent group, `homelab`, over both:

```ini
[k3s_cluster:children]
k3s_server
k3s_agents

[dns]
inf1 ansible_host=192.168.0.150

[homelab:children]
k3s_cluster
dns
```

Shared settings (the SSH user, the LAN subnet, fail2ban) moved to `[homelab:vars]`, k3s settings stay in `[k3s_cluster:vars]`, and the Pi-hole settings live in `[dns:vars]`. The preflight, base, security and audit plays target `homelab`. Inside them, the parts that only make sense on a Kubernetes node check the host's group first:

| | k3s nodes | DNS box |
| --- | --- | --- |
| Preflight lockout checks | Yes | Yes |
| Rolling OS updates | Yes, drained first | Yes |
| Key-only SSH, fail2ban, auto-updates | Yes | Yes |
| Kernel and module hardening | Yes | Yes |
| The six kernel values the kubelet requires | Yes | No |
| Swap disabled | Yes | No |
| k3s firewall rules | Yes | No |
| DNS and admin UI firewall rules | No | Yes |

The playbook sets each host's hostname from its inventory name, so I named the box `inf1` in the inventory rather than `pihole`: it's meant to run more infrastructure than just DNS.

## The firewall

ufw on the DNS box denies everything except SSH from the LAN, DNS (53/tcp and 53/udp) from the LAN, and the admin UI (443/tcp) from my laptop only. Port 53 never faces the internet: open DNS servers get found and used to amplify attacks on other people. Pi-hole is also set to only answer local clients, so even a firewall mistake wouldn't turn it into an open resolver.

The admin UI is HTTPS only. Port 80 is closed, so the admin password never crosses the network in plain text.

## Installing Pi-hole unattended

Pi-hole's installer has an `--unattended` flag, but reading the installer script turned up a catch: it only skips the setup dialogs when Pi-hole is **already configured**, that is, when `/etc/pihole/pihole.toml` exists. On a fresh machine it shows the dialogs anyway, and under Ansible, with no terminal to answer them, the run would hang.

So the playbook writes a minimal `pihole.toml` first:

```toml
[dns]
upstreams = ["9.9.9.9", "149.112.112.112"]
listeningMode = "LOCAL"

[webserver]
port = "443s,[::]:443os"
```

Pi-hole fills in every other default and owns the file from then on.

That workaround has a side effect. The installer only sets its random admin password on a fresh install, and a pre-seeded install doesn't count as fresh. Left alone, the admin UI would have **no password at all**. The playbook sets a random one itself and saves it only on my laptop, with every task that touches it running under `no_log`.

The upstream servers are [Quad9](https://quad9.net), which also blocks known malware domains. That turned out to matter, as described below.

## Blocklists

The installer starts with the [StevenBlack hosts list](https://github.com/StevenBlack/hosts): around 80,000 ad, tracking and malware domains, one per line in hosts-file format (`0.0.0.0 ad.example.com`). The playbook takes the list URLs from `pihole_blocklists` in the inventory, so they come back on a rebuild.

That needed some digging too. Pi-hole only reads its `adlists.list` file when its database doesn't exist yet. After the first install, lists live in the `adlist` table of `gravity.db`. The playbook inserts any missing URL there with `INSERT OR IGNORE`, running as the `pihole` user like Pi-hole's own jobs, and only rebuilds the blocklist when something was added.

Pi-hole re-downloads every list each Sunday at a random time between 03:00 and 05:00, from a cron job its installer sets up. Nothing in the playbook is needed for that.

## Settings that stay in the inventory

The playbook manages a handful of settings: upstream servers, listening mode, web ports, the admin UI's domain and certificate, and the local DNS records. It writes the values it wants to a small file on the box and, when that file changes, applies them with `pihole-FTL --config`. Everything else, like extra blocklists added in the web UI, is left alone.

The local DNS records are how my phone and laptop find the homelab's apps by name:

```ini
pihole_local_dns=192.168.0.151 grafana.home.jayabecia.com, 192.168.0.151 ha.home.jayabecia.com
```

The admin UI is served as `https://pihole.home.jayabecia.com/admin` with a trusted certificate, covered in [Trusted HTTPS for a Private Homelab](/blog/homelab-letsencrypt-cloudflare).

## Running it

Install Debian 13 the same way as the cluster nodes in [Part 1](/blog/back-to-on-prem-part-1), give the box a DHCP reservation, copy your SSH key to it, add it under `[dns]`, then run the playbook against it alone:

```bash
ansible-playbook site.yml -K --limit inf1
```

That runs the preflight checks, base setup, hardening and the Pi-hole install on the DNS box, and leaves the cluster untouched.

## What surprised me

**My laptop wasn't using it.** The first test returned "name not found" for the admin UI's name. My Mac's Wi-Fi had DNS set by hand to `1.1.1.1`, so it never asked Pi-hole. Manual DNS settings override whatever the router hands out, so it's worth checking every device.

**The router added itself as a second DNS server.** In the router's DHCP settings I set Pi-hole as the primary DNS server and left the secondary empty, so devices couldn't bypass it. The router quietly filled the gap with its own address, which forwards to the ISP:

```
domain_name_server: {192.168.0.150, 192.168.0.1}
```

iPhones ask both and take whichever answers first, so my phone sometimes got the router's "not found" for local names, and some ads got through. Putting Pi-hole in both fields fixed it.

**A site was blocked, and allowlisting didn't help.** My web host's control panel stopped loading. Pi-hole showed it as blocked, but it wasn't on any of my blocklists: Quad9 was refusing it. Shared hosting servers sometimes land on threat feeds because of one bad site on them. Adding the name to Pi-hole's allowlist does nothing here, because Pi-hole still forwards the question to Quad9, and Quad9 still says no. The fix is to send just that domain to Quad9's unfiltered servers through a `server=` line in Pi-hole's DNS server config:

```
server=/example-host.net/9.9.9.10
```

The playbook builds those lines from `pihole_unfiltered_domains` in the inventory, and only accepts plain domain names, because a malformed line would stop DNS for the whole network. Everything else keeps Quad9's malware filter.

**YouTube ads still play.** DNS blocking works by domain name, and YouTube serves its ads from the same domains as the videos. Blocking them would block YouTube. Pi-hole handles ads in apps and on websites that come from separate ad domains; for YouTube, a browser extension like uBlock Origin does the rest.

## Testing it

From any device using Pi-hole:

```bash
dscacheutil -q host -a name doubleclick.net    # macOS: ip_address: 0.0.0.0
```

A blocked domain comes back as `0.0.0.0`, and normal sites resolve as usual. The **Query Log** in the admin UI shows every lookup per device, which also tells you which devices are still bypassing Pi-hole.

## Good to know

- **A reboot is a DNS outage.** With one Pi-hole, rebooting the box takes DNS down for everyone. `--tags base` reboots it if an update needs one, so add `--limit k3s_cluster` when you only mean the cluster.
- **Don't point the box at itself.** Its own DNS stays pointed at the router, so it can still resolve names while Pi-hole restarts.
- **Pi-hole updates are manual.** It isn't a Debian package, so unattended upgrades don't cover it. `--tags pihole_update` runs `pihole -up`, in its own play so that `--tags pihole` never updates by accident.
- **Phones may bypass it.** iCloud Private Relay, Android's Private DNS and browsers' "secure DNS" settings all send queries elsewhere.

## What's next

Pi-hole only helps at home. Away from home my phone uses the mobile network's DNS, and the homelab's apps are out of reach entirely. The next post covers getting both back through [Tailscale](/blog/homelab-tailscale-cgnat), and why the usual dynamic DNS approach was never an option on my connection.
