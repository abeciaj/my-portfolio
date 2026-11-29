---
title: Back to On-Prem, Part 2: Ansible Automation
date: 2026-10-24
summary: One Ansible playbook that updates and hardens three Debian 13 nodes and brings up a 3-node k3s cluster from a single command.
tags: [homelab, ansible, kubernetes, k3s]
---

This is Part 2 of **Back to On-Prem**. [Part 1](/blog/back-to-on-prem-part-1) left off with three Dell OptiPlex 7070 Micro nodes running bare Debian 13, each reachable over SSH — but still three separate machines, each needing the same setup repeated by hand.

This post replaces that repetition with [Ansible](https://github.com/abeciaj/ansible-homelab): one playbook that updates all 3 nodes, locks down SSH and the firewall, installs k3s, and brings up a working 3-node Kubernetes cluster from a single command run on your workstation.

By the end, `kubectl get nodes` run from node1 shows all 3 nodes Ready, and the whole setup is re-runnable any time you need to change something, upgrade k3s or add a 4th node later.

## Why Ansible

The manual path for 3 nodes looks like this: SSH into node1, run a dozen commands, repeat on node2, repeat on node3, then manually copy a join token between machines for k3s. Every step done by hand is a step that can be done slightly differently on one node without you noticing — until something breaks in a way that only affects one of the three.

Ansible flips that: describe the desired end state once, in a playbook, and run it against all 3 nodes at once over SSH. It's **agentless** (nothing to install on the nodes themselves beyond Python) and **idempotent** — running the same playbook twice doesn't redo work that's already done, it just confirms the state matches. That means the playbook doubles as both the install process and the documentation of exactly what's on each node, and it's safe to re-run any time you want to push a change to all 3 machines at once.

## Requirements

**On your workstation (the Ansible control node)** — Ansible runs here, not on the servers:

- Linux or macOS (Windows needs WSL2 — Ansible doesn't run natively on Windows)
- `ansible-core` ≥ 2.14
- The `community.general` collection (for the `ufw` module), pinned in the repo's `requirements.yml`
- SSH client (already present on Linux/macOS)

Install Ansible with `brew install ansible` on macOS, or `sudo apt install -y ansible` on a Debian/Ubuntu workstation. Then confirm it installed:

```bash
ansible --version
```

The collection is installed from inside the repo, once you've cloned it (see Setup).

**On each of the 3 target nodes:**

Ansible can't install the things it uses to connect, so these have to be in place by hand first. Most of them come from the Debian installer in Part 1 (ticking **SSH server** and **standard system utilities**, and leaving the root password blank so your user gets sudo).

- Debian 13, already installed from Part 1
- Python 3 — Ansible needs this to run its modules on the remote end. Debian's standard install normally includes it, but worth confirming:

  ```bash
  python3 --version
  ```
- SSH server running and reachable (set up in Part 1)
- A user account with **passwordless sudo**, or run the playbook with `-K` to be prompted for the sudo password
- **A static IP.** The playbook doesn't assign IPs, so give each node a DHCP reservation on your router (matched to its MAC address) before you start. If a node's address changes later, the inventory and `/etc/hosts` go stale without any error.
- **Key-based SSH access** from your workstation (no password prompts) — covered in the setup steps below.

## The repo

The full playbook is on GitHub: [abeciaj/ansible-homelab](https://github.com/abeciaj/ansible-homelab).

```
ansible-homelab/
├── ansible.cfg                       # Points Ansible at inventory.ini
├── inventory.example.ini             # Template for inventory.ini: nodes and every setting
├── requirements.yml                  # Ansible collections (community.general)
├── site.yml                          # The playbook: everything runs from here
├── templates/
│   ├── hosts.j2                      # Builds /etc/hosts from the inventory
│   ├── jail.local.j2                 # fail2ban sshd jail
│   ├── k3s_agent_config.yaml.j2      # k3s agent config
│   ├── k3s_audit_policy.yaml.j2      # k3s API audit policy
│   ├── k3s_pod_security.yaml.j2      # Cluster-wide Pod Security defaults
│   ├── k3s_server_config.yaml.j2     # k3s server config: etcd, Secrets encryption
│   ├── modprobe_hardening.conf.j2    # Blocks unused protocols and USB storage
│   ├── pihole_seed.toml.j2           # Starting config for the Pi-hole box
│   ├── sshd_hardening.conf.j2        # Key-only SSH, no root login
│   └── sysctl_hardening.conf.j2      # Kernel hardening
├── .ansible-lint                     # Lint settings, shared by CI and local runs
└── .github/workflows/lint.yml        # Syntax check + ansible-lint on every push
```

Every setting lives in one file, `inventory.ini`: node IPs, SSH user, LAN subnet, k3s version and fail2ban thresholds. It's git-ignored, so your real IPs and username never end up in the repo.

The nodes are in a `k3s_cluster` group, under a parent group called `homelab`. The parent group is there for machines outside the cluster: the inventory also has a `dns` group for a separate Pi-hole box. Leave it empty if you don't have one, and everything in this post works the same. The logic in `site.yml` doesn't need touching for a standard 3-node setup.

## Setup

**1. Clone the repo onto your workstation** (not the servers) and install the collection:

```bash
git clone https://github.com/abeciaj/ansible-homelab.git
cd ansible-homelab
ansible-galaxy collection install -r requirements.yml
```

**2. Set up passwordless SSH key access to all 3 nodes.** Skip `ssh-keygen` if you already have a key:

```bash
ssh-keygen -t ed25519
ssh-copy-id youruser@<node1-ip>
ssh-copy-id youruser@<node2-ip>
ssh-copy-id youruser@<node3-ip>
```

**3. Create your inventory:**

```bash
cp inventory.example.ini inventory.ini
```

Then edit `inventory.ini`:

- Replace the example IPs (`192.168.1.101` to `103`) with your nodes' real static IPs.
- Set `ansible_user` to the username you SSH in as. It becomes the only user allowed to log in over SSH.
- Set `lan_subnet` to the subnet the nodes are on (for example `192.168.1.0/24`). SSH, the k3s ports and HTTP(S) are only opened to this range.
- If you manage the nodes from somewhere else (a VPN, for example), uncomment `ssh_allowed_cidr` and set it to that range.

The node names in the inventory (`node1`, `node2`, `node3`) matter: the playbook sets each node's hostname from them, and k3s registers nodes by hostname.

**4. Test connectivity before running anything:**

```bash
ansible homelab -m ping
```

All 3 nodes should return `SUCCESS`. If any fail, fix SSH/inventory first — don't move on until this passes clean.

This has to pass using your SSH **key**, not a password. The playbook turns off password logins, so if you're still getting in with a password, you'll be locked out after the first run.

## What the playbook does

`site.yml` runs six plays for the cluster, in order. A security audit only runs when you ask for it; it's covered in [Vulnerability Scanning a k8s Homelab](/blog/k8s-vulnerability-scanning). Two more plays set up Pi-hole, and only run on hosts in the `dns` group.

**Preflight checks.** Before touching anything, the playbook stops if `inventory.ini` still has placeholders, or if the machine running Ansible is outside the SSH allow range. The firewall would otherwise lock you out halfway through the run.

**Base system setup, one node at a time.** Updates the apt cache and checks for pending upgrades. If there are any and the node is already in the cluster, it drains the node first, upgrades, reboots if needed, waits for the node to come back Ready and uncordons it. Then it installs common tools (curl, git, htop, vim, ufw, fail2ban, unattended-upgrades), sets the hostname from the inventory, disables swap (required by Kubernetes) and writes `/etc/hosts` from the inventory so nodes can resolve each other by name. Running with `serial: 1` means OS updates never take down more than one node at once.

**Security hardening.** Turns on daily unattended security updates, hardens SSH (key-only logins, no root, only your `ansible_user`, no forwarding), configures fail2ban for SSH and enables `ufw` with a default-deny policy (see the firewall section below). The SSH config is checked with `sshd -t` before it's written, so a typo can't leave a node with a broken SSH daemon. It also applies kernel hardening settings, and blocks unused network protocols and USB storage. Those came out of a later scan, covered in [Vulnerability Scanning a k8s Homelab](/blog/k8s-vulnerability-scanning).

**k3s server, node1 only.** Writes `/etc/rancher/k3s/config.yaml` *before* k3s first starts, so the cluster comes up with:

- **embedded etcd** instead of the default SQLite (`cluster-init`), which is what lets more servers join later
- **Secrets encrypted at rest** (`secrets-encryption`)

Both are set before the first install on purpose: turning either on later means a datastore migration or a key rotation. The same file also turns on API audit logging, cluster-wide Pod Security defaults and `protect-kernel-defaults`, which can safely be added later. It then installs k3s in server mode at the version pinned in `k3s_version` and reads the auto-generated join token straight off disk for the agents to use — no manual copy-pasting between terminals.

**k3s agents, node2 & node3, one at a time.** Installs k3s in agent mode at the same version, joining each one to node1 with the token the server play captured. The install command carries the token, so the task runs with `no_log` to keep it out of the output. On an upgrade, each agent is drained first, then upgraded, checked for Ready on the new version and uncordoned.

**Verify cluster.** Polls `kubectl get nodes` on node1 until all 3 nodes report Ready (up to 5 minutes, since agents take a moment to register), then prints the node list. If a node never becomes Ready, the play fails instead of quietly printing a half-joined cluster. Finally, it saves the cluster's kubeconfig to your workstation, so `kubectl` works from there right away (see Running it).

## The firewall

On the cluster nodes, ufw denies all incoming traffic except:

| Port | From | Used for |
| --- | --- | --- |
| 22/tcp | `lan_subnet` or `ssh_allowed_cidr` | SSH |
| 6443/tcp | `lan_subnet` | Kubernetes API server (agents → server) |
| 8472/udp | `lan_subnet` | Flannel VXLAN overlay network (all nodes → all nodes) |
| 10250/tcp | `lan_subnet` | Kubelet (server ↔ agents) |
| 80, 443/tcp | `lan_subnet` | HTTP(S) to Traefik, k3s's built-in ingress |
| Any | `10.42.0.0/16`, `10.43.0.0/16` | k3s pod and service networks |
| 9100/tcp | The 3 nodes' own IPs | node-exporter metrics, scraped by Prometheus (Part 3) |

The k3s rules are easy to miss. Without 6443, 8472 and 10250 open between the nodes, the agent install script still finishes without an error, but node2 and node3 never join and pod networking breaks.

The 9100 rule is for Part 3's monitoring stack. It's opened before monitoring is installed so a fresh setup works first time. node-exporter listens on each node's own IP, and when Prometheus scrapes a node it isn't running on, the request arrives from the other node's LAN address. Flannel rewrites pod-to-node traffic that way, so the pod network rule doesn't cover it. The rule allows only the nodes themselves, not the whole LAN. node-exporter has no login, so this keeps host metrics hidden from everything else on the network. If you ran the playbook before this rule was added, apply it with `ansible-playbook site.yml --tags security`.

HTTP(S) needs two rules per port. k3s's built-in load balancer (ServiceLB) forwards ports 80 and 443 on each node to the Traefik pod, so the traffic is *routed* through the node rather than delivered to it, and ufw needs a `route` rule as well as the normal one.

The playbook adds every allow rule before it turns ufw on. If you later expose another service directly on a node, add a rule for it in `site.yml`.

## Running it

```bash
ansible-playbook site.yml
```

Add `-K` if your user needs a password for sudo. This takes a few minutes — the apt upgrade and k3s downloads are the slow parts. Watch for `failed=0` on every play's recap at the end. The last play prints the cluster's node list directly in the Ansible output, so success looks like 3 nodes listed with `STATUS Ready`.

Once the nodes have been through one full run, each part can also be run on its own with tags, for example `ansible-playbook site.yml --tags security`:

| Tag | What it runs |
| --- | --- |
| `base` | OS updates, packages, hostnames, swap, `/etc/hosts` |
| `security` | SSH hardening, fail2ban, ufw, auto-updates |
| `k3s` | Install or upgrade k3s, then verify |
| `verify` | Check all nodes are Ready |
| `kubeconfig` | Re-fetch the kubeconfig only |

To use `kubectl` from your workstation, you need the cluster's kubeconfig. k3s writes it on node1 at `/etc/rancher/k3s/k3s.yaml`. The file is only readable by root, and it points at `127.0.0.1`, which only works on node1 itself. The last play handles both: it reads the file with sudo, points it at node1's IP and saves it on your workstation as `~/.kube/homelab.yaml`. It goes in its own file, so an existing `~/.kube/config` isn't overwritten, and it's only readable by you.

```bash
export KUBECONFIG=~/.kube/homelab.yaml
kubectl get nodes
```

The playbook does this, instead of an `ssh ... sudo cat` one-liner, because the one-liner breaks when your sudo needs a password. sudo has no terminal to prompt on, so it fails, and the shell has already emptied the output file by then. The playbook asks for the sudo password once with `-K`, and that's all it needs.

Treat `~/.kube/homelab.yaml` like a password. It holds a cluster-admin certificate, so anyone with the file has full control of the cluster. Never commit it.

**Re-running is safe.** The playbook is idempotent — running it again won't reinstall k3s or redo finished steps, it just confirms everything's still in the desired state. That makes it the right way to push any future config change (edit `inventory.ini`, re-run, done on all 3 nodes at once).

## Upgrading k3s

k3s is pinned by `k3s_version` in `inventory.ini` (`v1.36.5+k3s1` at the time of writing), so every node, including any you add later, runs the same release. To upgrade, set a newer version from the [k3s releases](https://github.com/k3s-io/k3s/releases) and run:

```bash
ansible-playbook site.yml --tags k3s
```

node1 is upgraded first. With a single control-plane there's nowhere to move its workloads to, so it isn't drained: running pods keep running, and the API is unavailable for a moment. Then each agent is drained, upgraded and uncordoned in turn. Upgrade one minor version at a time: 1.36 to 1.37, not 1.36 to 1.38.

## Good to know

- **Reboots are rolling.** Security updates install automatically every day but never reboot a node. To apply updates that need a reboot, run `--tags base`: it drains, reboots and uncordons one node at a time.
- **Draining needs spare room.** The other nodes have to fit a drained node's pods. If a drain doesn't finish within 5 minutes, the run stops and leaves the node cordoned; run `sudo k3s kubectl uncordon <node>` on node1 to put it back.
- **No backups yet.** Scheduled etcd snapshots are turned off until there's storage that isn't on node1 itself. Until then, take one by hand with `sudo k3s etcd-snapshot save`.
- **Host key checking is on.** If you reinstall a node, Ansible refuses to connect until you remove the old key with `ssh-keygen -R <node-ip>` and SSH in once to accept the new one.
- **No Docker.** k3s bundles containerd, so the cluster doesn't need a separate container runtime.
- **DNS is just `/etc/hosts`.** It's the simplest thing that works for 3 nodes. A proper DNS server can replace it later.
- **Linted on every push.** GitHub Actions runs `ansible-playbook --syntax-check` and `ansible-lint` (production profile) on the repo. Run `ansible-lint` locally to get the same checks.

## What's next

Running `ansible-playbook site.yml` once takes three bare Debian boxes to a working, hardened 3-node k3s cluster, repeatably, from one command. Upgrades and reboots go through the same playbook, one node at a time.

**Part 3** moves on to the question that actually matters once something is running unattended: how do you know it's healthy? That's where Prometheus, Grafana, and the rest of the monitoring stack come in — installed via Helm onto the cluster this post just stood up.
