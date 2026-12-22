# VPS recovery configuration — Ubuntu Server 24.04 LTS

**Status: configuration snapshot and operator runbook; clean-server recovery is not yet verified.**

This directory records the configuration of one existing public VPS so its required services can be recreated on a clean **Ubuntu Server 24.04 LTS, amd64** host. The observed source host was Ubuntu 22.04.5 LTS on 2026-12-22. This is a separate VPS recovery concern; it does not update or replace the AI Lab VMware/desktop bootstrap.

The goal is deliberately narrow: preserve the observed Xray, SSH and UFW behavior in reviewable files and document the manual recovery sequence. This is not a generic server-management framework or an unattended installer.

## Observed source configuration

| Area | Observed value |
| --- | --- |
| OS | Ubuntu 22.04.5 LTS (Jammy), amd64 |
| SSH | OpenSSH, TCP/22; root login and password authentication enabled; public-key authentication enabled; TCP forwarding enabled |
| Firewall | UFW active; incoming deny, outgoing allow, routed deny; IPv6 enabled; logging low |
| Allowed inbound ports | TCP/22 and TCP/443, IPv4 and IPv6 |
| Xray | 26.2.6, static amd64 binary at `/usr/local/bin/xray` |
| Xray inbound | VLESS + TCP + REALITY on `0.0.0.0:443`, flow `xtls-rprx-vision` (IPv4 listener) |
| REALITY target | `microsoft.com:443`; server names `www.microsoft.com`, `microsoft.com` |
| Xray outbound | `freedom` (direct) |
| Xray service | systemd, user `nobody:nogroup` |
| Xray logs | `/var/log/xray/access.log`, `error.log`; log level `warning` |

These are operator-supplied observations, not an independent audit of the host. The source system remains unchanged. Although UFW permits TCP/443 for both address families, the observed Xray inbound listens on `0.0.0.0` (IPv4); IPv6 client connectivity is not established by this snapshot.

## Files

- `config/xray/config.example.json` — JSON template with placeholders; it contains no usable client IDs or REALITY private key.
- `systemd/xray.service` — canonical service unit derived from the observed unit.
- `ssh/sshd_config.d/00-vps-compat.conf.example` — observed effective SSH settings, including the current permissive authentication policy.
- `ufw/README.md` — observed host firewall defaults and allow rules, including Docker-published-port limitations.

The source host also had a systemd drop-in named `10-donot_touch_single_conf.conf` that clears and re-adds the same `ExecStart` already present in the main unit. The recovery unit consolidates this duplicate into one canonical `ExecStart`; it does not reproduce the redundant drop-in.

## Secrets and machine-specific data

Never commit any of the following:

- actual Xray `config.json`, client UUIDs, REALITY private key or short IDs;
- SSH private keys, host private keys, or `authorized_keys`;
- provider-specific addresses, credentials or other machine secrets.

Copy the example to `/usr/local/etc/xray/config.json` on the target and enter the real values locally. The repository ignores that target filename under `vps/config/xray/` and the `vps/private/` directory.

## Recovery sequence

Perform these steps from the provider's out-of-band console or while retaining a working SSH session. Do not close the existing session until the new SSH and firewall configuration has been tested.

1. Provision a clean Ubuntu Server 24.04 LTS amd64 instance and apply security updates.
2. Install/verify OpenSSH Server and UFW. Confirm provider-side firewall/security-group rules also permit TCP/22 and TCP/443.
3. Review `ssh/sshd_config.d/00-vps-compat.conf.example`. It reproduces the observed settings, including `PermitRootLogin yes` and `PasswordAuthentication yes`; these are recorded for compatibility, **not recommended security defaults**. Decide deliberately whether to preserve or harden them. The early `00-` filename is intentional: OpenSSH processes included drop-ins in lexical order and generally uses the first value obtained for a directive, so a later cloud-init fragment should not override these compatibility values. This does not override an earlier file or a `Match` block. From the repository root, install the selected fragment as `/etc/ssh/sshd_config.d/00-vps-compat.conf`, run `sudo sshd -t`, inspect effective settings with `sudo sshd -T`, and confirm the output matches the intended policy before reloading SSH. Example install command (after reviewing/editing the fragment):

~~~sh
sudo install -o root -g root -m 0644 \
  vps/ssh/sshd_config.d/00-vps-compat.conf.example \
  /etc/ssh/sshd_config.d/00-vps-compat.conf
sudo sshd -t
sudo sshd -T | grep -E '^(port|permitrootlogin|pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|allowtcpforwarding|maxauthtries|clientaliveinterval) '
~~~

Only after validating the effective values, reload SSH with `sudo systemctl reload ssh` while keeping the existing session open, then test a second SSH connection. If `sshd -T` does not show the intended values, inspect the main config, all included fragments and applicable `Match` blocks; do not assume that a successful syntax check means the desired policy is active.

4. Configure UFW following `ufw/README.md`. Add both allow rules before enabling UFW. Confirm IPv4 and IPv6 behavior and test a second SSH connection. If Docker is installed, separately inspect published container ports and apply an explicit policy; UFW's default incoming deny does not by itself protect Docker-published ports.
5. Install the Xray 26.2.6 amd64 binary from a trusted upstream release source. Verify the downloaded artifact using upstream-published integrity information where available. The original installation method and checksum were not captured, so this repository does not invent an installer or checksum.
6. Create `/usr/local/etc/xray/config.json` from `config/xray/config.example.json`, enter secrets locally (for example with `sudoedit`), set ownership/permissions, and validate it with `xray run -test -config /usr/local/etc/xray/config.json`. From the repository root:

~~~sh
sudo install -d -o root -g nogroup -m 0750 /usr/local/etc/xray
sudo install -d -o nobody -g nogroup -m 0750 /var/log/xray
sudo install -o root -g nogroup -m 0640 \
  vps/config/xray/config.example.json \
  /usr/local/etc/xray/config.json
sudoedit /usr/local/etc/xray/config.json
sudo /usr/local/bin/xray run -test -config /usr/local/etc/xray/config.json
~~~

7. Install `systemd/xray.service` as `/etc/systemd/system/xray.service`, reload systemd, enable and start Xray. Verify service status, TCP/443 listener, and log writes:

~~~sh
sudo install -o root -g root -m 0644 \
  vps/systemd/xray.service \
  /etc/systemd/system/xray.service
sudo systemctl daemon-reload
sudo systemctl enable --now xray
~~~

8. Verify externally that the intended client can connect. A local configuration test alone does not prove end-to-end connectivity. The captured inbound is IPv4-only; do not claim IPv6 Xray service without configuring and testing an IPv6 listener.

### Filesystem permissions

The service runs as `nobody:nogroup`. The target log directory is created as `nobody:nogroup 0750` so Xray can create its own log files. The source host's log directory was `root:root 0755`, while existing log files were `nobody:nogroup 0600`; the target directory ownership is an intentional operational adjustment, not a claim about the source permissions. The Xray configuration is owned by `root:nogroup` with mode `0640`, allowing the service to read it without exposing its secrets to all local users.

Log rotation policy was not captured during inventory. Review and configure it separately before relying on long-term file logging.

## Validation and limitations

- Xray's source configuration passed `xray run -test` on the existing host.
- The example in this repository is a placeholder template and is not expected to pass Xray validation until all required secret fields are replaced.
- SSH and UFW values are snapshots of the observed host, not a security certification.
- Docker's iptables/nftables chains are runtime-managed. Do **not** restore a full `iptables-save`/nftables dump from the source host; install Docker separately and let it create its own chains. UFW does not by itself filter Docker-published ports.
- No clean Ubuntu 24.04 recovery has yet been performed. Do not label this configuration VERIFIED until the target deployment and the checks above have actually passed.
