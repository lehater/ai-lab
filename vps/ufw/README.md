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

Docker-published ports are **not reliably filtered by ordinary UFW INPUT rules**. Docker installs its own forwarding/NAT rules for published container ports, and this traffic can bypass the UFW `INPUT` policy. Therefore, `ufw default deny incoming` must not be treated as a guarantee that published container ports are closed.

The source host had Docker-managed `DOCKER`, `DOCKER-FORWARD` and NAT chains alongside UFW chains. Those chains are dynamic runtime state, not portable configuration. Do not save and replay the source host's complete iptables/nftables ruleset. Install Docker separately and let it manage its own chains.

Before exposing a service, inspect every published port:

~~~sh
docker ps --format 'table {{.Names}}\\t{{.Ports}}'
~~~

For services intended to be reachable only locally, bind published ports explicitly to loopback (for example, `127.0.0.1:8080:80`) rather than `0.0.0.0` or an unspecified host address. For externally reachable containers, define and verify a separate ingress policy for the actual Docker firewall backend in use. The iptables `DOCKER-USER` chain is relevant only when Docker uses its iptables backend; do not assume it exists or controls traffic under the nftables backend.

The source inventory found a `DOCKER-USER` chain that returned traffic to Docker's own processing; it did not provide an additional container-ingress restriction. This recovery snapshot intentionally does not invent or restore a custom Docker firewall policy.
