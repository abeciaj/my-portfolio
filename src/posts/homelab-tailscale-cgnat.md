---
title: Remote Access to a Homelab Behind CGNAT with Tailscale
date: 2026-12-05
summary: Why DuckDNS and port forwarding can't work when your ISP puts you behind CGNAT, and how a Tailscale subnet router on the Pi-hole box gives my phone the homelab and ad blocking from anywhere, with no open ports.
tags: [homelab, tailscale, wireguard, networking, security]
draft: false
---

With [Pi-hole on its own box](/blog/homelab-pihole), everything at home gets ad blocking and can reach the homelab's apps by name. Away from home, none of it works: my phone uses the mobile network's DNS, and Grafana or Home Assistant are out of reach.

The usual homelab answer is dynamic DNS plus a VPN: a DuckDNS name that follows your changing public IP, a port forwarded on the router, and WireGuard listening behind it. On my connection, that can't work.

## Checking for CGNAT

Under **CGNAT** (carrier-grade NAT), the ISP shares one public IPv4 address between many customers. Your router doesn't get a public address of its own; it gets one inside the ISP's network.

Checking takes two numbers:

1. The public address the internet sees: `curl ifconfig.me`.
2. The address your router has on its WAN side, on its **Status** or **Internet** page.

If they match, your router faces the internet directly. Mine didn't. The router's WAN address was in `100.64.0.0/10`, the range reserved for CGNAT, and the public address belonged to my ISP.

## Why that rules out DuckDNS

Everything I start from home still works normally: browsing, streaming, updates. What breaks is anything that starts **outside** and tries to reach **in**:

- My phone, on mobile data, connects to my DuckDNS name.
- That name points at the shared public address, which belongs to the ISP's equipment, not my router.
- The ISP's equipment has no idea which of its customers the connection is for, so it drops it.
- A port forward on my router does nothing, because the traffic never reaches it.

DuckDNS would happily keep a name pointing at that shared address. Nothing would ever answer.

## Options that do work

Anything that starts from **inside** gets through CGNAT, because the home end connects out first:

| Option | What it does | Why not (or why) |
| --- | --- | --- |
| Ask the ISP for a public IPv4 | Gets me out of CGNAT | Possible, sometimes for a fee. Then I'd still be running a VPN endpoint on an open port |
| Cloudflare Tunnel | Publishes web apps through Cloudflare | Built for publishing, not private access. Cloudflare decrypts the traffic, and it can't carry DNS, so no Pi-hole on the phone |
| **Tailscale** | A private WireGuard network between my devices | Works behind CGNAT, opens no ports, carries DNS |

## How Tailscale gets through

Tailscale is WireGuard underneath; every connection between my devices is a WireGuard tunnel. What it adds is the part plain WireGuard would need a public address for:

- **Introductions.** The box at home and my phone both connect out to Tailscale's coordination service, which tells each one how to reach the other. Neither needs to be reachable from the internet.
- **Keys.** Each device's public key is handed to the others automatically. Private keys never leave the devices.
- **Relays.** When a direct connection isn't possible, which is common behind CGNAT, traffic goes through Tailscale's relay servers. It's still WireGuard-encrypted end to end, so the relays pass along packets they can't read.

The coordination service knows which devices I have and the rules between them, but it never sees my traffic.

## A subnet router on the Pi-hole box

On the homelab side, Tailscale runs on one machine only: `inf1`, the Pi-hole box. It joins my tailnet as a **subnet router** and advertises the homelab's addresses, so my phone can reach them through it. Nothing gets installed on the cluster nodes, and remote access doesn't depend on k3s being up.

The [ansible-homelab](https://github.com/abeciaj/ansible-homelab) playbook sets it up when `tailscale_enabled=true`:

- Installs Tailscale from its own apt repository and turns on `--auto-update`, since unattended upgrades don't cover that repository.
- Advertises each homelab host as a single address, not the whole LAN, so my router and other devices stay unreachable from the tailnet even if the access rules were left open.
- Turns on IP forwarding, which a subnet router needs. Lynis flags it, and that's expected here.
- Opens ufw for DNS on the Tailscale interface, and for traffic routed from the Tailscale interface to the LAN. Never the other way round.
- Switches Pi-hole's listening mode from `LOCAL` to `ALL`, because `LOCAL` ignores queries arriving from Tailscale's `100.x` addresses. ufw still decides who can reach port 53.
- Keeps the box's own DNS off Tailscale (`--accept-dns=false`): it is the DNS server, and asking itself through Tailscale would go round in circles.

### The auth key never gets stored

Joining the tailnet needs an auth key. The playbook asks for it at the terminal without showing it, writes it to a root-only file in `/run` (memory, not disk), passes the file to `tailscale up` so the key never appears on a command line, and deletes the file afterwards, even if the login fails. It's a one-off key, so once used it's worthless anyway.

## Locking down the tailnet

I sign in to Tailscale with GitHub, so my GitHub account is now also the key to my home network. Two-factor login on it isn't optional. In the Tailscale admin console:

- **Device approval** is on, so a new device can't join until I approve it.
- **The policy** replaces the default, which lets every device reach everything:

```json
{
  "tagOwners": {
    "tag:homelab-router": ["autogroup:owner"]
  },
  "autoApprovers": {
    "routes": {
      "192.168.0.0/24": ["tag:homelab-router"]
    }
  },
  "acls": [
    {
      "action": "accept",
      "src": ["autogroup:member"],
      "dst": [
        "192.168.0.150:53",
        "192.168.0.151:443",
        "192.168.0.152:443",
        "192.168.0.153:443"
      ]
    }
  ]
}
```

My devices can reach Pi-hole's DNS and HTTPS on the cluster nodes, and nothing else: no SSH, no router, no Pi-hole admin page.

The box joins with a **tag**, `tag:homelab-router`, and the auth key is created with the same tag. A tagged machine isn't tied to my user account, its key doesn't expire, and `autoApprovers` approves its routes automatically. Tags can only be set when a machine joins, not changed afterwards with `tailscale set`, so the playbook passes `--advertise-tags` on the first login.

Finally, under **DNS**, the tailnet's nameserver is Pi-hole's address, with **Override DNS servers** on. Every device with Tailscale switched on now asks Pi-hole, wherever it is.

## What tripped me up

**The tag name.** In the admin console's tag editor, the name field wants `homelab-router`; it adds the `tag:` prefix itself. Typing `tag` there creates `tag:tag`, which doesn't match what the playbook asks for, and the login fails.

**Routes waiting for approval.** The box joined, tagged and online, but its routes sat unapproved. Auto-approval only reacts when routes are freshly advertised, and the policy with `autoApprovers` was saved after the box had already advertised them. Withdrawing the routes and letting the playbook advertise them again fixed it:

```bash
ssh -t <dns-box-ip> "sudo tailscale set --advertise-routes="
ansible-playbook site.yml -K --limit inf1 --tags tailscale
```

**SSH hanging from my laptop at home.** Once the routes were approved, my Mac started sending traffic for the homelab through Tailscale, even on my home Wi-Fi. On the box, that traffic arrives from a `100.x` Tailscale address, and the firewall only allows SSH from the LAN, so the connection just hung. That's the firewall doing its job. At home, I turn **Use Tailscale subnets** off on the laptop:

```bash
/Applications/Tailscale.app/Contents/MacOS/Tailscale set --accept-routes=false
```

Phones don't have this problem, since they're the ones away from home.

## Testing it

On the phone, with Wi-Fi off and Tailscale on:

- Open `https://grafana.home.jayabecia.com`. It loads, through the tunnel, by name.
- Pi-hole's **Query Log** shows the phone's lookups coming from its `100.x` address, with ads blocked on mobile data.

From a laptop with Tailscale on, `dig @100.100.100.100 doubleclick.net` asks Tailscale's resolver, which hands the question to Pi-hole, and comes back `0.0.0.0`.

## Good to know

- **If the box is down, DNS fails** on every device with Tailscale switched on. Turn Tailscale off on them until it's back.
- **The Pi-hole admin page stays LAN-only**, by design. It controls DNS for the whole network, and I rarely need it away from home.
- **Relayed connections are slower** than direct ones. Behind CGNAT some connections will always relay, which is fine for dashboards and DNS.

## What's next

My phone now reaches the homelab from anywhere, but every app still showed a certificate warning on it: the certificates came from my own private CA, which only my laptop trusted. The next post replaces it with [Let's Encrypt certificates through Cloudflare DNS](/blog/homelab-letsencrypt-cloudflare), so no device needs a CA installed.
