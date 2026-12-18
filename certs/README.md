# Ansible-Splunk-Base ./certs/ (deprecated)

**This directory is deprecated and will no longer be read in 3.0.**

Earlier releases took the Splunk Web certificate from `certs/cert.pem` and
`certs/privkey.pem` here. That still works - if both files exist and no
certificate variables are set, `tls-config` and the nginx frontend use them -
but every run prints a deprecation warning.

Instead, set one pair of variables in `group_vars/all` (or per host):

```yaml
# A certificate already on the host, e.g. managed by certbot:
splunk_web_host_cert: /etc/letsencrypt/live/example.com/fullchain.pem
splunk_web_host_key: /etc/letsencrypt/live/example.com/privkey.pem
splunk_web_certbot_hook: true    # reload nginx / re-copy for Splunk on renewal

# Or files on the Ansible controller, kept wherever you like:
# splunk_web_cert: /path/to/fullchain.pem
# splunk_web_key: /path/to/privkey.pem
```

See `roles/tls-config/README.md` and the "Splunk Web frontend" section of
`roles/os-config/README.md`.
