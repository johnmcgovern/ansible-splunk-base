# tls-config

Installs a third-party TLS key pair for Splunk Web (default tcp/8000).

Used by `tls-config.yml`.

## Where the certificate comes from

Set one pair of the shared variables (defined in `splunk-common`, and read by
the nginx frontend too):

| Variables | Where the files are | What happens |
| --- | --- | --- |
| `splunk_web_host_cert` / `splunk_web_host_key` | On the host, e.g. certbot's `/etc/letsencrypt/live/<name>/fullchain.pem` and `privkey.pem` | Copied into `$SPLUNK_HOME/etc/auth/mycerts/` - splunkd cannot read certbot's root-only directory |
| `splunk_web_cert` / `splunk_web_key` | On the controller | Uploaded into `$SPLUNK_HOME/etc/auth/mycerts/` |

The certificate file should carry any intermediate chain after the leaf
(certbot's `fullchain.pem` does). The key is installed at mode `0600`, and the
role sets `serverCert`, `privKeyPath` and `enableSplunkWebSSL` in
`$SPLUNK_HOME/etc/system/local/web.conf`. With neither pair set the role
fails - there is no self-signed fallback for Splunk Web.

**Deprecated:** if neither pair is set but `certs/cert.pem` and
`certs/privkey.pem` exist in the project, they are still used, with a
deprecation warning. Support for the `certs/` directory is removed in 3.0.

### certbot renewals

certbot renews about every 60 days, and a copied certificate does not follow
on its own. Set `splunk_web_certbot_hook: true` to install a deploy hook
(`/etc/letsencrypt/renewal-hooks/deploy/50-ansible-splunk-splunk.sh`) that
re-copies the renewed files and restarts Splunk - only for the certificate in
`splunk_web_host_cert`. This project never requests or renews certificates;
certbot (and its DNS plugin, for a wildcard) stays in charge of that.

```yaml
splunk_web_host_cert: /etc/letsencrypt/live/example.com/fullchain.pem
splunk_web_host_key: /etc/letsencrypt/live/example.com/privkey.pem
splunk_web_certbot_hook: true
```

With the nginx frontend in front, Splunk Web can stay on plain http behind it
and this role is not needed at all: nginx reads certbot's files directly and
its renewal only needs an nginx reload.

## Notes

- Only those three keys are managed; the rest of `web.conf` is left alone.
  This matters because Splunk writes its own content there - an encrypted
  `sslPassword` once TLS is enabled, and a large block of `[expose:...]`
  stanzas in Splunk 10.
- `web.conf` is managed at mode `0600`, matching what Splunk sets once it
  stores `sslPassword`.
- The role can run standalone: `web.conf` is created if it does not exist.
- Splunk is restarted through the `restart splunk` handler, so nothing is
  restarted when the certificate and settings are already in place.
