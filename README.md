# WireGuard VPN Gateway

![lint](https://github.com/gorakhd2609/wireguard-vpn-gateway/actions/workflows/lint.yml/badge.svg)

An automated setup (built with Ansible) that turns a fresh Ubuntu/Debian VM into a **WireGuard VPN server**, protected by a **ufw firewall** and **fail2ban**. One command sets up secure remote access for your phone or laptop.

```
 Phone / Laptop ──(WireGuard, UDP 51820)──► VPN server ──► Internet
   10.8.0.2                                  10.8.0.1
                      ufw: deny all in, allow 22/tcp (rate-limited) + 51820/udp
                      fail2ban: bans IPs that brute-force SSH
```

## What it does
- Installs WireGuard, ufw and fail2ban
- Generates the server private key on the server (it never leaves it and is never stored in Git)
- Enables IPv4 forwarding and NAT so clients can reach the internet through the VPN
- Firewall: default-deny incoming, SSH allowed with rate limiting, only the WireGuard UDP port opened
- fail2ban jail for SSH (configurable retries and ban time)
- Idempotent: safe to run again; services restart only when config changes

## Requirements
- A Debian/Ubuntu VM with a public IP (cloud free tier works)
- Cloud firewall / Security Group allowing **TCP 22** (your IP only) and **UDP 51820**
- Ansible 2.14+ on your control machine

## Quick start
```bash
git clone https://github.com/gorakhd2609/wireguard-vpn-gateway.git
cd wireguard-vpn-gateway
ansible-galaxy collection install -r requirements.yml

# 1. Put your VM's IP and SSH user in inventory/hosts.ini
# 2. Run the playbook (dry run first)
ansible-playbook site.yml --check --diff
ansible-playbook site.yml
```
The run prints the **server public key**. You need it for the client.

## Add a client (phone example)
1. In the WireGuard app tap **+ → Create from scratch**. It generates a key pair.
2. Add the phone's **public key** to `inventory/group_vars/vpn.yml`:
   ```yaml
   wireguard_peers:
     - name: phone
       public_key: "PASTE_PHONE_PUBLIC_KEY_HERE"
       allowed_ip: 10.8.0.2/32
   ```
3. Re-run `ansible-playbook site.yml`.
4. In the app set: Address `10.8.0.2/32`, DNS `1.1.1.1`; Peer public key = server public key, Endpoint `<server-ip>:51820`, AllowedIPs `0.0.0.0/0`.

## Variables (`roles/wireguard/defaults/main.yml`)
| Variable | Default | Meaning |
|---|---|---|
| `wireguard_port` | `51820` | WireGuard UDP port |
| `wireguard_address` | `10.8.0.1/24` | Server address inside the VPN |
| `wireguard_subnet` | `10.8.0.0/24` | VPN subnet used for NAT |
| `wireguard_peers` | `[]` | List of clients (name, public_key, allowed_ip) |
| `wireguard_ssh_port` | `22` | SSH port to allow and protect |
| `wireguard_f2b_maxretry` / `wireguard_f2b_bantime` | `5` / `1h` | fail2ban thresholds |

## Verify it works
```bash
sudo wg show                          # look for a recent "latest handshake"
sudo ufw status verbose
sudo fail2ban-client status sshd
```
On the client, open a "what is my IP" site: it should show the server's IP.

## Safety notes
- Allow SSH in the firewall **before** enabling ufw (the role does this) to avoid locking yourself out.
- Restrict SSH in your cloud Security Group to your own IP.
- Private keys are never committed. `.gitignore` blocks `*.key`.

## Project status
- [x] Role written and linted in CI (ansible-lint + syntax check)
- [ ] Tested end-to-end on a live VM (update this after your first real run)

## Related project
[ansible-server-hardening](https://github.com/gorakhd2609/ansible-server-hardening): run it first to harden the base OS, then apply this role.

## License
MIT
