# os-config

Base OS configuration for a Splunk host: hostname, the Splunk user, ulimits,
transparent hugepages, the web port, what sits in front of Splunk Web, and
optionally OS patching.

Used by `os-config.yml` and `combo.yml`.

## Variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `os_update_packages` | `false` | Update every OS package (apt dist-upgrade / dnf update) |
| `splunk_web_frontend` | `iptables` | What sits in front of Splunk Web: `iptables`, `nginx` or `none` |
| `splunk_web_host_cert` / `_host_key` | `""` | Certificate already on the host (e.g. certbot), used by nginx as is |
| `splunk_web_cert` / `_key` | `""` | Certificate on the controller, uploaded for nginx |
| `splunk_web_certbot_hook` | `false` | Install a certbot deploy hook that reloads nginx on renewal |
| `splunk_web_loopback_only` | `false` | Bind Splunk Web to 127.0.0.1 so it is reachable only through nginx (requires `nginx`) |

These are defined in `splunk-common`, because `tls-config` reads the frontend
and certificate settings too. The 2.1.0 names `splunk_web_frontend_cert` /
`_key` / `_host_cert` / `_host_key` still work for nginx, with a deprecation
warning, until 3.0.

Plus the shared variables from `splunk-common`.

## Notes

- **OS patching is opt-in.** Releases before this one always ran a full
  dist-upgrade, which could pull in a new kernel as a side effect of a config
  run. Set `os_update_packages: true` to restore that.
- **ulimits install as a drop-in** at `/etc/security/limits.d/99-splunk.conf`
  rather than by replacing `/etc/security/limits.conf`. A host configured by an
  earlier release has the old entries removed from `limits.conf` on the next
  run, so the values are defined in one place.
  Under systemd, splunkd takes its limits from the `Splunkd.service` unit
  (`LimitNOFILE` and friends); these PAM limits apply to initd startup and to
  interactive sessions as the Splunk user.
- Transparent hugepages are disabled by a boot-time oneshot unit, and the
  script is run immediately only when THP is not already `never`.
- tcp/8000 is opened through firewalld where firewalld is present.

## Splunk Web frontend

`splunk_web_frontend` chooses how users reach Splunk Web without typing
`:8000`:

- **`iptables`** (default): on Ubuntu and Amazon Linux, tcp/443 is redirected
  to 8000 by a boot-time oneshot unit (`splunk-web-redirect.service`), so the
  UI is reachable at `https://host/` across reboots. Splunk Web has to serve
  TLS itself (run `tls-config`), plain `http://` on tcp/80 is not handled, and
  the RedHat family gets no redirect.
- **`nginx`**: nginx is installed on any supported distribution. tcp/80
  answers with a 301 to `https://`, and tcp/443 terminates TLS and proxies to
  Splunk Web on `127.0.0.1:8000`. nginx reads `enableSplunkWebSSL` in
  `web.conf` and talks to Splunk Web over http or https to match, and
  `tls-config` re-runs these tasks so nginx follows when TLS is turned on.
  Where firewalld is present, http and https are opened; under SELinux,
  `httpd_can_network_connect` is turned on so nginx may reach tcp/8000.
- **`none`**: nothing in front; browse to `:8000`.

Moving from `iptables` to anything else removes the redirect unit, its
script and the NAT rule, so nginx can bind tcp/443. Moving from `nginx` to
anything else removes the Splunk Web site from nginx (nginx itself stays
installed, in case something else on the host uses it).

nginx's certificate comes from, in order:

1. `splunk_web_host_cert` / `_host_key`: files already on the host, used where
   they are. Nothing is uploaded. This is the natural fit for certbot - set
   `splunk_web_certbot_hook: true` and a deploy hook reloads nginx after each
   renewal (only for that certificate's lineage).
2. `splunk_web_cert` / `_key`: files on the controller, uploaded to
   `/etc/nginx/ssl`.
3. Otherwise a self-signed certificate generated on the host, once.

Setting a certificate without its key, or the reverse, fails the play rather
than falling through to the next source. The project never requests or renews
certificates itself.

```yaml
splunk_web_frontend: nginx
# Optional, for a certbot-managed certificate:
splunk_web_host_cert: /etc/letsencrypt/live/example.com/fullchain.pem
splunk_web_host_key: /etc/letsencrypt/live/example.com/privkey.pem
splunk_web_certbot_hook: true
```

**Deprecated:** `certs/cert.pem` and `certs/privkey.pem` in the project are
still used when nothing above is set and they exist, with a warning, until 3.0.

### 443 only

By default Splunk Web keeps listening on tcp/8000 on every interface, so it
stays reachable there directly. Set `splunk_web_loopback_only: true` (with
`splunk_web_frontend: nginx`) to bind it to `127.0.0.1` instead
(`server.socket_host` in `web.conf`): users then reach it only through nginx
on tcp/443. The play refuses the flag with any other frontend, since nothing
outside the host could reach Splunk Web.

It is applied by core-install, and by os-config once Splunk is installed, so
it can be turned on for an existing host with `os-config.yml`. Setting it back
to `false` removes the line (only the exact `127.0.0.1` value this project
writes).

splunkd's management port, tcp/8089, is not changed: forwarders use it to
reach a deployment server, and splunkd has no per-port bind address -
`SPLUNK_BINDIP` would move tcp/9997 receiving as well. Restrict 8089 with a
firewall if you need to.
