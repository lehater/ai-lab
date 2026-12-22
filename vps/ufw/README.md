# UFW — observed VPS firewall configuration

Observed on the source VPS (Ubuntu 22.04.5 LTS, 2026-12-22):

- UFW active; logging enabled at `low`.
- Default incoming policy: `deny`.
- Default outgoing policy: `allow`.
- Default routed/forward policy: `deny`.
- IPv6 support: `IPV6=yes`.
- Explicit inbound allow rules: TCP/22 and TCP/443, for IPv4 and IPv6.
- No additional UFW user-input rules were observed.

## Configure a clean target

First confirm the provider firewall/security group permits TCP/22 and TCP/443. Keep the provider console or an existing SSH session available.

Set `IPV6=yes` in `/etc/default/ufw` (for example, edit it with `sudoedit /etc/default/ufw`), then configure UFW:

~~~sh
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw default deny routed
sudo ufw allow 22/tcp
sudo ufw allow 443/tcp
sudo ufw logging low
sudo ufw status verbose
~~~

Only after checking both allow rules, enable UFW if it is not already active:

~~~sh
sudo ufw enable
sudo ufw status numbered
~~~

UFW creates the corresponding IPv4 and IPv6 rules when IPv6 support is enabled. Verify the resulting status rather than assuming it.

## Docker interaction

The source host had Docker-managed `DOCKER`, `DOCKER-FORWARD` and NAT chains alongside UFW chains. Those chains are dynamic runtime state, not portable configuration. Do not save and replay the source host's complete iptables/nftables ruleset. Install Docker separately if required; let Docker manage its own chains and review published container ports individually.

This snapshot does not add custom `DOCKER-USER` policy. The observed `DOCKER-USER` chain returned traffic to Docker's own processing.
