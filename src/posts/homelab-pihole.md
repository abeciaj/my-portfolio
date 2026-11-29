---
title: Pi-hole on Its Own Box, Hardened with Ansible
date: 2026-11-29
summary: Network-wide ad blocking on a dedicated mini PC, outside the k3s cluster, installed unattended and hardened by the same Ansible playbook that runs the cluster.
tags: [homelab, ansible, pi-hole, dns, security]
draft: true
---

[Pi-hole](https://pi-hole.net) blocks ads and trackers for every device on the network by acting as its DNS server. This post adds it to the homelab from the [Back to On-Prem](/blog/back-to-on-prem-part-1) series, but not on the k3s cluster. It gets its own machine, set up by the same Ansible playbook from [Part 2](/blog/back-to-on-prem-part-2), with the same hardening as the cluster nodes.

Everything is in [abeciaj/ansible-homelab](https://github.com/abeciaj/ansible-homelab).

## Why its own box

Once your router hands out Pi-hole as the DNS server, every device on the network depends on it. If Pi-hole is down, nothing can resolve names, and to everyone at home the internet looks broken.

Running it on the cluster would tie DNS to Kubernetes: a k3s upgrade, a drained node or a broken network policy would take name resolution down for the whole house. A separate machine keeps the two apart, so the cluster can be rebuilt without anyone noticing.

The box is an **HP EliteDesk 800 G2 Mini** (i5-6500T, 8GB RAM, 256GB SSD) running Debian 13. That's far more than Pi-hole needs, which leaves room for other infrastructure services later. No Docker, no Kubernetes: Pi-hole runs directly on the OS.

## Why Ansible, for one machine

Pi-hole's installer is a single interactive command, so doing it by hand is tempting. Two things make the playbook worth it anyway:

- **Rebuilding DNS has to be fast.** When the network's DNS server dies, you want it back in minutes, not after reconstructing what you did months ago. With the playbook, a dead SSD means reinstalling Debian and running one command.
- **The hardening already exists.** Key-only SSH, fail2ban, a default-deny firewall, automatic security updates and kernel hardening are all in the playbook from Part 2. None of it is specific to Kubernetes.

## One inventory for both

Until now, every play in the playbook targeted the `k3s_cluster` group. The inventory now has a `dns` group for the new box, and a parent group, `homelab`, over both:

```ini
[k3s_cluster:children]
k3s_server
k3s_agents

[dns]
pihole ansible_host=192.168.1.53

[homelab:children]
k3s_cluster
dns
```

Settings that apply everywhere moved to `[homelab:vars]`: the SSH user, `lan_subnet` and the fail2ban thresholds. k3s settings stay in `[k3s_cluster:vars]`, and the DNS box gets its own:

```ini
[dns:vars]
# Who may open the Pi-hole admin UI (HTTPS, 443): your workstation, as a /32.
pihole_admin_cidr=192.168.1.10/32

# Where Pi-hole forwards queries it doesn't block, comma-separated.
pihole_upstreams=9.9.9.9,149.112.112.112
```

The default upstreams are [Quad9](https://quad9.net), which also blocks known malware domains.

The preflight, base, security and audit plays now target `homelab`. Inside them, the parts that only make sense on a Kubernetes node check the host's group first:

| | k3s nodes | DNS box |
| --- | --- | --- |
| Preflight lockout checks | Yes | Yes |
| Rolling OS updates | Yes, drained first | Yes |
| Key-only SSH, fail2ban, auto-updates | Yes | Yes |
| Kernel and module hardening | Yes | Yes |
| The six kernel values the kubelet requires | Yes | No |
| Swap disabled | Yes (Kubernetes requirement) | No |
| k3s firewall rules | Yes | No |
| DNS and admin UI firewall rules | No | Yes |

`/etc/hosts` is now built from the whole `homelab` group, so the nodes and the DNS box can reach each other by name.

## The firewall

ufw on the DNS box denies everything except:

| Port | From | Used for |
| --- | --- | --- |
| 22/tcp | `lan_subnet` or `ssh_allowed_cidr` | SSH |
| 53/tcp, 53/udp | `lan_subnet` | DNS |
| 443/tcp | `pihole_admin_cidr` | Pi-hole admin UI |

Port 53 is never opened to the internet. An open DNS server gets found and used to amplify attacks on other people. Pi-hole itself is also set to answer only local clients (`listeningMode = LOCAL`), so even a misconfigured firewall wouldn't make it an open resolver.

The admin UI is HTTPS only, and only from your workstation. Port 80 is closed, so the admin password never crosses the network unencrypted. The certificate is self-signed, so your browser warns you the first time.

## Installing Pi-hole unattended

Pi-hole's installer has an `--unattended` flag, but reading the installer script shows a catch: the flag only skips the setup dialogs when Pi-hole is **already configured**, that is, when `/etc/pihole/pihole.toml` exists. On a fresh machine the installer shows its dialogs anyway, and under Ansible, with no terminal to answer them, the run would hang.

So the playbook writes a minimal `pihole.toml` before running the installer. It only sets what's needed to start:

```toml
[dns]
upstreams = ["9.9.9.9", "149.112.112.112"]
listeningMode = "LOCAL"

[webserver]
port = "443s,[::]:443os"
```

`pihole-FTL` fills in every other default and owns the file from then on. The playbook never overwrites it.

That workaround has a side effect. The installer only generates its random admin password on a fresh install, and a pre-seeded install doesn't count as fresh. Left alone, the admin UI would have **no password at all**. The playbook sets one itself: 24 random characters, saved only to `~/homelab-pihole-password.txt` on your workstation (readable only by you), with every task that touches it running under `no_log`.

Before installing, the playbook also checks that nothing else is listening on port 53, and stops with an error if something is.

## Keeping settings in sync

The playbook manages three settings: the upstream DNS servers, the listening mode and the web server ports. It writes the values it wants to a small file on the box. When that file changes, because you changed `inventory.ini`, it applies them with `pihole-FTL --config`.

Everything else, like blocklists and local DNS records, is yours to manage in the web UI. If you change one of the three managed settings in the UI, that change lasts until the next time you change it in the inventory. Set those three in `inventory.ini`.

## Running it

Install Debian 13 on the box the same way as the cluster nodes in [Part 1](/blog/back-to-on-prem-part-1): tick **SSH server** and **standard system utilities**, and leave the root password blank. Give it a DHCP reservation, copy your SSH key to it, and add it under `[dns]` in `inventory.ini`. Then run the playbook against the new box only:

```bash
ansible-playbook site.yml -K --limit pihole
```

That runs the preflight checks, base setup, hardening and the Pi-hole install on the DNS box, and leaves the cluster alone. Open `https://<dns-box-ip>/admin` and log in with the password from `~/homelab-pihole-password.txt`. You can change it any time with `sudo pihole setpassword` on the box.

When it's working, point your router's DHCP DNS setting at the box, so every device starts using Pi-hole.

## Updating Pi-hole

Pi-hole isn't a Debian package, so unattended upgrades never update it. Updates are on demand. Read the [release notes](https://github.com/pi-hole/pi-hole/releases) first, then:

```bash
ansible-playbook site.yml -K --tags pihole_update
```

The update is in its own play on purpose. As a task inside the install play, it would have inherited the play's `pihole` tag, and `--tags pihole` would have updated Pi-hole on every run.

## Good to know

- **A reboot is a DNS outage.** With one Pi-hole, rebooting the box takes DNS down for everyone. `--tags base` reboots it if an update needs one, so add `--limit k3s_cluster` when you only mean the cluster.
- **Don't point the box at itself.** Leave its own `/etc/resolv.conf` pointing at the router, so it can still resolve names while Pi-hole is down or restarting.
- **Reserve your workstation's IP.** The admin UI rule is tied to one address. If your laptop's DHCP lease changes, the UI stops loading until you update `pihole_admin_cidr`.
- **Think about fallback DNS.** If the router hands out a public resolver as a second DNS server, the internet keeps working when Pi-hole is down, but some devices will use it anyway and skip the blocking.
- **The audit covers it too.** `--tags audit` from [Vulnerability Scanning a k8s Homelab](/blog/k8s-vulnerability-scanning) now runs Lynis and debsecan on the DNS box as well.

## What's next

Pi-hole is running on its own hardened box, from the same playbook and inventory as the cluster. Next for this box: DNSSEC validation, and possibly [Unbound](https://nlnetlabs.nl/projects/unbound/) as a local recursive resolver, so DNS queries no longer go through a third party at all.
