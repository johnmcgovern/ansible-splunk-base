# Changelog

All notable changes to this project are documented here.

This project had no releases before 2.0.0. Everything prior to it is referred
to as 1.x for convenience.

## [Unreleased]

## [2.2.0] - 2026-12-17

### Upgrading from 2.1.x

- **Nothing breaks.** Every 2.1.x setting keeps working; the old certificate
  inputs only add a deprecation warning to each run.
- **Move off the `certs/` directory before 3.0.** If you rely on
  `certs/cert.pem` and `certs/privkey.pem`, point `splunk_web_cert` /
  `splunk_web_key` at those files (or anywhere else on the controller), or
  use `splunk_web_host_cert` / `splunk_web_host_key` for a certificate
  already on the host, such as one managed by certbot.
- **Rename the 2.1.0 nginx certificate variables before 3.0:**
  `splunk_web_frontend_host_cert` / `_host_key` become `splunk_web_host_cert`
  / `splunk_web_host_key`, and `splunk_web_frontend_cert` / `_key` become
  `splunk_web_cert` / `splunk_web_key`. The new names also apply to
  tls-config, which the old ones never did.
- **tls-config with no certificate configured now fails up front** with a
  message naming the variables, instead of failing on a missing
  `certs/cert.pem`.
- tls-config and the loopback-only setting may now pause for up to a minute
  when Splunk has just started (see Fixed).

### Added

- Shared certificate variables for Splunk Web, read by both the nginx frontend
  and tls-config: `splunk_web_host_cert` / `splunk_web_host_key` for a
  certificate already on the host (such as certbot's
  `/etc/letsencrypt/live/<name>/`), and `splunk_web_cert` / `splunk_web_key`
  for files on the controller. nginx uses a host certificate where it is;
  tls-config copies it into `$SPLUNK_HOME/etc/auth/mycerts`, since splunkd
  cannot read certbot's root-only directory. A certificate set without its key
  (or the reverse) now fails instead of falling back silently.
- `splunk_web_certbot_hook`: installs a certbot deploy hook that reloads nginx,
  or re-copies the certificate and restarts Splunk, when certbot renews the
  certificate in `splunk_web_host_cert`. The project still never requests or
  renews certificates itself.

### Changed

- tls-config fails with a clear message when no certificate is configured,
  instead of failing on a missing `certs/cert.pem`.

### Fixed

- tls-config could lose `privKeyPath` (and on some hosts `enableSplunkWebSSL`)
  when run soon after Splunk started, most easily right after a fresh install.
  Splunk 10.x rewrites `web.conf` from memory for several seconds after every
  start while it registers its `[expose:...]` stanzas, overwriting edits made
  on disk in that window; Splunk Web then came up without its key, or on plain
  http. tls-config and the loopback-only setting now wait until splunkd has
  been up a minute and `web.conf` has stopped changing before editing it
  (immediate on a settled instance).

### Deprecated

- The `certs/` directory (`certs/cert.pem` + `certs/privkey.pem`). Still read
  when present and no certificate variables are set, with a warning on every
  run; removed in 3.0.
- `splunk_web_frontend_cert`, `splunk_web_frontend_key`,
  `splunk_web_frontend_host_cert` and `splunk_web_frontend_host_key` (added in
  2.1.0), in favour of the shared `splunk_web_*` names above. Still honoured
  for nginx, with a warning; removed in 3.0.

## [2.1.0] - 2026-12-17

### Upgrading from 2.0.x

- **Upgrades now remove stale files by default.** `splunk_remove_stale_files`
  is `true`, so core-upgrade deletes the files the previous Splunk release
  shipped and the new one does not (see Changed). Set it to `false` in
  group_vars/all to keep the 2.0.x behaviour, or run upgrade.yml with
  `--check` first to see what would go.
- **Nothing changes in front of Splunk Web unless you opt in.**
  `splunk_web_frontend` defaults to `iptables`, the same 443-to-8000 redirect
  as 2.0.x; nginx and the loopback-only mode are opt-in.
- The example download URLs now point at 10.6.0.5. A group_vars/all that sets
  its own URLs is unaffected.

### Added

- `splunk_web_frontend`, choosing what sits in front of Splunk Web:
  `iptables` (the existing 443-to-8000 redirect, still the default), `nginx`
  or `none`. With `nginx`, os-config installs nginx on any supported
  distribution: tcp/80 redirects to `https://`, and tcp/443 terminates TLS and
  proxies to Splunk Web on `127.0.0.1:8000`, over http or https to match
  `web.conf`, on IPv6 as well as IPv4 where the kernel has it. The
  certificate is either one already on the host (e.g. from
  certbot, via `splunk_web_frontend_host_cert` / `_host_key`), `certs/cert.pem`
  from the controller, or a self-signed one generated once. firewalld gets
  http/https, SELinux gets `httpd_can_network_connect`, and tls-config keeps
  nginx in step when it changes the certificate. Moving off `iptables` removes
  the redirect unit and NAT rule, and moving off `nginx` removes its site.
  A second Molecule scenario covers it on all four CI distros. Verified live
  on Ubuntu 24.04 (iptables to nginx and back) and RHEL 9.9 (fresh install,
  SELinux enforcing, firewalld), including logging in through the proxy.
- `splunk_web_loopback_only` for a "443 only" host: with the nginx frontend,
  Splunk Web is bound to `127.0.0.1` (`server.socket_host`) and is no longer
  reachable on tcp/8000 from other hosts. Applied by core-install and by
  os-config on an installed host; setting it back to `false` removes it.
  tcp/8089 is deliberately unchanged.
- Verified against Splunk 10.6.0.5: a fresh install and an in-place upgrade
  from 10.4.2 on Ubuntu 26.04, and fresh installs on RHEL 9.9 and Ubuntu
  24.04. The README notes the one-time KV Store data migration that the
  upgrade to 10.6 triggers.

### Changed

- `splunk_remove_stale_files` now defaults to `true`. After an in-place
  upgrade, core-upgrade removes the files the previous release shipped and the
  new one does not, so Splunk's file integrity check no longer warns about
  them in the UI. The deletion list still comes only from the previous
  release's manifest, and the play still fails if `splunk validate files`
  reports a problem afterwards. Set it to `false` to keep the old behaviour,
  and run upgrade.yml with `--check` to see what would be removed.
- The example download URLs in group_vars/all.sample and the README now point
  at Splunk Enterprise and Universal Forwarder 10.6.0.5 (previously 10.4.2).

### Fixed

- On Ubuntu 22.04+, the unit-file fix that converts cgroup v1 paths to v2
  also rewrote paths that were already v2 (as Splunk 10.4 and later generate
  them), turning `/sys/fs/cgroup/system.slice/%n` into
  `/sys/fs/cgroup.slice/%n`.
  The `ExecStartPost` chown then failed on every start - silently, as it is
  `-` prefixed - and Splunk ran without owning its cgroup. The fix now only
  strips a v1 controller directory, and units left mangled by the earlier
  version are repaired on the next install, upgrade or UF run. Takes effect
  at the next Splunk restart.

## [2.0.1] - 2026-08-18

### Added

- Molecule + Docker CI that converges `os-config` in a container, asserts
  idempotence, and verifies the files it installs are present and that polkit
  is installed on both OS families. It runs on every push and pull request
  across a four-distro matrix - Ubuntu 22.04 and 24.04 (both polkit branches),
  Rocky Linux 9 and Amazon Linux 2023 - and is green on all four.
- meta/argument_specs.yml for the four roles that still lacked one -
  tls-config, uf-upgrade, backup-etc and backup-full - so every role except
  prereqs now validates its arguments before it runs. prereqs is the exception
  by necessity: it bootstraps python3 (with the raw module) before argument
  validation, itself a Python module, could run.

### Fixed

- The 443-to-8000 redirect for Splunk Web (Ubuntu and Amazon Linux) did not
  survive a reboot: it was a bare iptables rule added at play time with nothing
  to restore it, so after a reboot `https://host/` stopped working and the UI
  was reachable only at `https://host:8000/`. os-config now installs it as a
  boot-time oneshot unit (`splunk-web-redirect.service`), the same way it
  handles the THP tweak, so the redirect persists. Found when a rebooted lab
  host lost the rule.
- The installer could not be extracted on a host without `tar`. Ansible's
  `unarchive` shells out to `tar` to unpack the `.tgz`, and minimal RHEL-family
  images do not ship it, so install and upgrade failed at extraction with
  "Failed to find handler". `tar` is now installed before extraction, guarded
  behind a package-facts check so it is added only when missing (no dnf
  metadata refresh on a host that already has it). Found during live Rocky
  Linux 9.8 testing.
- RedHat-family tasks were gated on `ansible_distribution == 'Red Hat
  Enterprise Linux'`, but that fact reports `RedHat`, so the OS package update
  and the polkit installation never ran on RHEL, CentOS, or Amazon Linux - and
  would not have run on Rocky or Alma either. They are now gated on
  `ansible_os_family == 'RedHat'`, which covers all of them. (Latent since long
  before 2.0.0; found during live RHEL 9.7 testing.)
- The polkit install is now skipped when polkit is already present. It ships by
  default on the RedHat family, and `package: state=present` still refreshes
  dnf metadata, which failed on a host with no repo access even though nothing
  needed installing.

### Verified

- Splunk Universal Forwarder on Ubuntu 22.04 with systemd process management -
  the forwarder path the notes previously flagged as unexercised. uf-install,
  uf-config and uf-upgrade (10.4.1 to 10.4.2); the forwarder connects to a
  10.4.2 indexer on the receiving (9997) and deployment-server (8089) ports
  (splunkd logs "Connected to idx"), and uf-upgrade re-runs at `changed=0`.
- Splunk Enterprise on Rocky Linux 9.8 (a minimal image, no `tar`) with
  firewalld active: os-config, a full install of 10.4.1, and an in-place
  upgrade to 10.4.2, all through systemd boot-start with polkit rules. The
  upgrade re-runs at `changed=0`, and Splunk Web answers on tcp/8000.
- Splunk Enterprise on RHEL 9.7 with SELinux enforcing and firewalld active:
  os-config opens tcp/8000 through firewalld, and install runs with no SELinux
  denials. Both converge to `changed=0` on a repeat run.

## [2.0.0] - 2026-08-10

A modernization release. Splunk version selection no longer depends on a list
maintained by hand, the playbooks are safe to re-run, and the project works on
current Ansible and current Ubuntu. Several defaults changed - read
"Breaking changes" before upgrading.

Verified against Splunk 10.4.2 on Ubuntu 26.04 (Splunk Enterprise) and Ubuntu
22.04 (Universal Forwarder).

### Breaking changes

- **Playbooks target inventory groups instead of `all`.** Splunk Enterprise
  playbooks target `splunkhosts` and Universal Forwarder playbooks target
  `ufhosts`, so a UF playbook can no longer install a forwarder onto an indexer
  or search head. Define both groups (see `hosts.sample`), or pass
  `-e splunk_hosts=all` / `-e splunk_uf_hosts=all` for the old behaviour. These
  two must be given with `-e`; setting them in `group_vars` has no effect,
  because Ansible resolves a play's host pattern before loading those hosts'
  variables.

- **`os-config` no longer patches the OS.** 1.x always ran a full
  `apt dist-upgrade` / `yum update`, which could pull in a new kernel as a side
  effect of a configuration run. Set `os_update_packages: true` to restore it.

- **Splunk credentials are now required.** `splunk_user`, `splunk_pass`,
  `splunk_uf_user` and `splunk_uf_pass` have no defaults, and a run without them
  fails immediately at role entry rather than seeding a password nobody chose.

- **ulimits moved to a drop-in.** They install as
  `/etc/security/limits.d/99-splunk.conf` instead of replacing
  `/etc/security/limits.conf` wholesale. Entries written by 1.x are removed from
  `limits.conf` on the next `os-config` run, so the values stay defined in one
  place. Effective limits are unchanged.

- **`uf_install_method` controls forwarder process management**, separate from
  `install_method`, and defaults to `systemd`. This documents what 1.x actually
  did: it ran `enable boot-start` with no `-systemd-managed` flag, which modern
  Splunk defaults to systemd, so tasks labelled "initd" were creating
  `SplunkForwarder.service`. Selecting `initd` now passes `-systemd-managed 0`
  and produces a real init script.

- **Two collections are required** on a minimal `ansible-core` install:
  `ansible.posix` and `community.general`. Run
  `ansible-galaxy collection install -r requirements.yml`. The full `ansible`
  package already bundles them. In 1.x the `archive` and `firewalld` tasks could
  not resolve at all without them.

### Added

- **URL-first version selection.** Paste the `.tgz` URL from splunk.com into
  `splunk_download_url` / `splunk_uf_download_url`; the version, filename and
  sha512 checksum are derived from it, the checksum coming from the file Splunk
  publishes beside the tarball. Any past or future release works with no change
  to this project. The 1.x three-variable form still works.
- `splunk_email_allowed_domains`, which sets `allowedDomainList` in
  `alert_actions.conf` and clears the security warning Splunk shows when alert
  email may go to any domain.
- `splunk_remove_stale_files`, which removes files a previous Splunk release
  shipped that the current one does not. The list is derived from the previous
  release's manifest, never from the filesystem, so unmanifested files - indexes,
  `var/`, the KV store, `etc/*/local` - can never be selected. Run with
  `--check` first to see what would go.
- Role defaults and `meta/argument_specs.yml` for every role that takes input,
  validated before the role runs. A typo in `install_method` used to skip every
  boot-start and start task silently, leaving an installed but never-started
  Splunk behind a successful play.
- A README for each role, an `ansible.cfg`, a `requirements.yml`, and an
  ansible-vault walkthrough for the credentials.
- CI running `ansible-lint`, `yamllint` and a syntax check of every playbook.

### Changed

- **Playbooks are idempotent.** Re-running reports no changes when nothing
  needs doing. Restarts are handlers, so Splunk restarts only when configuration
  actually changed.
- **`install` is non-destructive**: an existing installation is never extracted
  over, and `user-seed.conf` is written only on a fresh install, so a re-run
  cannot reset the admin password of a running instance.
- **`upgrade` is version-guarded**: it does nothing when the installed version
  already matches the target, and it ensures the service is running even when
  the upgrade itself is skipped.
- **`uf-config` writes `deploymentclient.conf` directly** instead of running
  `splunk set deploy-poll`, which passed admin credentials on the command line
  where they were visible in the process list and in Ansible output.
- All actions use fully qualified module names, and facts are read from
  `ansible_facts` rather than the injected top-level variables that
  ansible-core 2.24 stops providing.
- Duplicated logic - the installer fetch, the boot-start ladder, the unit-file
  fixes, the backup archiving - now lives in one place.

### Fixed

- The cloud-init disable task never ran: it compared a registered result object
  to `True`, so the hostname was not preserved across reboots on cloud images.
- `[settings]` in several `lineinfile` patterns was an unescaped character
  class, matching any line starting with `s`, `e`, `t`, `i`, `n` or `g`.
- Splunk 7.2.0 and 7.2.1 matched two overlapping initd conditions and ran both
  `enable boot-start` variants.
- `policykit-1` does not exist on Ubuntu 24.04 and later; `polkitd` is installed
  there instead.
- The 443-to-8000 redirect appended a duplicate iptables rule on every run.
- The `yum` module was removed from ansible-core, so the RedHat-family tasks
  could not even parse on a current controller. They use `package` now.
- `tls-config` failed when run standalone, and could not enable
  `enableSplunkWebSSL` when the line was absent. It also forced `web.conf` to a
  mode Splunk immediately changed back, restarting splunkd on every run.
- The installer fetch computed an md5 of the multi-gigabyte tarball on every
  run to answer a question it never asked.
- Universal Forwarder: `uf-install` guarded boot-start on an init script that is
  never created, so a re-run failed; `uf-upgrade` did not clear the previous
  boot-start configuration and died after extraction; and a failed upgrade left
  the forwarder stopped while the version guard made every later run a no-op.

### Upgrading from 1.x

1. Install the collections: `ansible-galaxy collection install -r requirements.yml`
2. Add a `ufhosts` group to your inventory if you manage forwarders, and check
   your Splunk hosts are in `splunkhosts` - otherwise pass
   `-e splunk_hosts=<your group>`.
3. If you relied on `os-config` patching the OS, set `os_update_packages: true`.
4. Confirm the credential variables are set in your `group_vars`.
5. Optionally switch to URL-first version selection by replacing
   `splunk_version` / `splunk_tgz` / `splunk_tgz_checksum` with
   `splunk_download_url`.

Run any playbook with `--check` first. The first `os-config` run after
upgrading will move the ulimits into the drop-in file.
