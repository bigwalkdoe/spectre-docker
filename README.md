# spectre-docker

[![License: Proprietary](https://img.shields.io/badge/License-Proprietary-yellow.svg)](LICENSE)
[![Shell](https://img.shields.io/badge/Made_with-Bash-4EAA25?logo=gnubash&logoColor=white)](#development-checks)
[![Platform](https://img.shields.io/badge/Platform-Ubuntu%20%7C%20Debian-E95420?logo=ubuntu&logoColor=white)](#supported-systems)

Opinionated, config-driven bootstrap for fresh Ubuntu and Debian servers. It installs and hardens Docker Engine (with the Compose plugin) and applies a secure host baseline so you can deploy and run your own applications on a prepared machine.

## Contents

- [Features](#features)
- [Supported systems](#supported-systems)
- [Quick start](#quick-start)
- [Configuration](#configuration)
- [What the bootstrap does](#what-the-bootstrap-does)
- [Security notes](#security-notes)
- [Backups and restore](#backups-and-restore)
- [Operations and troubleshooting](#operations-and-troubleshooting)
- [Development checks](#development-checks)
- [Contributing](#contributing)
- [License](#license)

## Features

- **Config-driven:** edit one file, run one command.
- **Idempotent:** safe to re-run; modules converge state.
- **Auditable:** modular Bash scripts, no heavy control-plane dependencies.
- **Host bootstrap, not an app runner:** prepares the host; deploying workloads is up to you.

## Supported systems

- Ubuntu and Debian (currently supported LTS/stable releases, e.g. Ubuntu 22.04/24.04+, Debian 12+)
- `systemd`-based systems with `apt`
- Root (or sudo) access and outbound network access for package installation

The setup detects unsupported systems and exits with a clear error.

## Quick start

```bash
git clone git@github.com:bigwalkdoe/spectre-docker.git
cd spectre-docker

cp config/spectre-docker.conf.example config/spectre-docker.conf
# edit config/spectre-docker.conf (set ADMIN_SSH_PUBLIC_KEYS, review defaults)

# optional: validate config and preview planned modules without making changes
./setup.sh --dry-run

sudo ./setup.sh
```

After completion, verify you can log in as the configured admin user over SSH (in a separate session) before closing your current session. If the admin user was added to the `docker` group, log out/in for group membership to take effect.

## Configuration

Real configuration lives in `config/spectre-docker.conf` (gitignored). Copy from `config/spectre-docker.conf.example`.

| Key | Default | Description |
| --- | --- | --- |
| `ADMIN_USER` | `deploy` | Non-root admin/deploy user to create/ensure (added to `sudo` and `docker`) |
| `ADMIN_SSH_PUBLIC_KEYS` | *(empty)* | Path to a file of public key(s), or inline public key material, for `ADMIN_USER` |
| `SSH_PORT` | `22` | SSH port |
| `SSH_PASSWORD_AUTH` | `no` | Allow password auth (`yes`/`no`, explicit opt-in to enable) |
| `SSH_PERMIT_ROOT_LOGIN` | `no` | `PermitRootLogin` value (`no`, `yes`, `prohibit-password`, `forced-commands-only`) |
| `SSH_PUBKEY_AUTH` | `yes` | Enable public key auth |
| `ALLOW_LOCKOUT_RISK` | `no` | Must be `yes` to override lockout safety when password auth is disabled without a viable admin key |
| `UFW_ALLOWED_TCP_PORTS` | *(empty)* | Extra inbound TCP ports to allow (space-separated), e.g. `"80 443"` (SSH is allowed automatically) |
| `BACKUP_ENABLED` | `yes` | Enable scheduled backups (`yes`/`no`) |
| `BACKUP_TARGET_DIR` | `/var/backups/spectre-docker` | Directory for backup archives (can be a mounted path) |
| `BACKUP_PATHS` | `/etc /etc/spectre-docker` | Space-separated paths to back up (explicit; app data not guessed) |
| `BACKUP_RETENTION_COUNT` | `7` | Number of archives to retain |
| `BACKUP_SCHEDULE` | `daily` | `daily`, `hourly`, or a 5-field cron expression |

## What the bootstrap does

Modules run in order and converge system state:

1. **Preflight** (`modules/00-preflight.sh`): verifies root, supported Ubuntu/Debian, `apt`, and `systemd`.
2. **Users** (`modules/10-users.sh`): ensures `ADMIN_USER` exists, grants sudo membership, secures `~/.ssh`, installs authorized keys idempotently.
3. **SSH hardening** (`modules/20-ssh.sh`): installs a managed drop-in at `/etc/ssh/sshd_config.d/99-spectre-docker.conf` (port, root login, password/pubkey auth, sane limits), enforces lockout safety, validates with `sshd -t` before reload, and reloads the SSH service.
4. **Fail2ban** (`modules/30-fail2ban.sh`): installs and configures fail2ban to protect SSH on the configured port.
5. **Firewall** (`modules/40-firewall.sh`): configures UFW (default deny incoming / allow outgoing), rate-limits SSH, allows configured extra ports, and applies conservative Docker forwarding restrictions.
6. **Updates & time** (`modules/50-updates.sh`): enables unattended security upgrades and ensures time synchronization.
7. **Docker** (`modules/60-docker.sh`): installs Docker Engine, CLI, containerd, Buildx, and Compose plugin from Docker's official apt repository; enables services; adds `ADMIN_USER` to the `docker` group; manages `/etc/docker/daemon.json` (log rotation).
8. **Backups** (`modules/70-backups.sh`): installs `/usr/local/sbin/spectre-docker-backup` and a cron schedule; creates timestamped `tar.gz` archives of configured paths and prunes by retention.

A copy of the applied config is stored at `/etc/spectre-docker/spectre-docker.conf` for managed state/backup tooling.

## Security notes

- **SSH lockout safety:** with `SSH_PASSWORD_AUTH=no` (default), setup fails if no admin public key is configured/found and no existing authorized keys are present, unless `ALLOW_LOCKOUT_RISK=yes` is explicitly set. Always keep a working out-of-band/console access path when changing SSH settings.
- **UFW and Docker:** Docker can manipulate firewall rules in ways that bypass naive UFW expectations for published container ports. `spectre-docker` applies conservative forwarding restrictions (`DOCKER-USER` chain / forward policy hardening) via `/usr/local/sbin/spectre-docker-apply-docker-fw` and a `docker.service` drop-in to reapply after Docker starts. This reduces unintended exposure but is best-effort: behavior can vary by distro, firewall backend (iptables/nftables), network topology, and Docker changes. **Explicitly review and control any ports you publish** (`-p`/Compose `ports`) and validate exposure from outside the host. If you need a published port reachable externally, adjust firewall/`DOCKER-USER` rules intentionally for your environment.
- **Docker group:** membership in the `docker` group grants root-equivalent access on the host; add only trusted users.

## Backups and restore

- Backups are **explicit**: only paths listed in `BACKUP_PATHS` (plus defaults like `/etc` and `/etc/spectre-docker`) are archived. Application data is not discovered automatically.
- Archives are written to `BACKUP_TARGET_DIR` as `spectre-docker-<host>-<timestamp>.tar.gz` and pruned to `BACKUP_RETENTION_COUNT`.
- A root-run script is installed at `/usr/local/sbin/spectre-docker-backup` (with `--help`, `--list`, `--config` support) and scheduled via cron (`/etc/cron.d/spectre-docker-backup`) when enabled. Output is logged to `/var/log/spectre-docker-backup.log`.
- To run a backup manually: `sudo /usr/local/sbin/spectre-docker-backup`
- To list archives: `sudo /usr/local/sbin/spectre-docker-backup --list` (or `ls -lt /var/backups/spectre-docker`)
- **Restore (example):** extract needed files from an archive after reviewing contents:
  ```bash
  sudo tar -tzf /var/backups/spectre-docker/spectre-docker-<host>-<timestamp>.tar.gz
  sudo tar -xzpf /var/backups/spectre-docker/spectre-docker-<host>-<timestamp>.tar.gz -C / <path/to/restore>
  ```
  Restore carefully (especially `/etc` contents and service configs) and reload/restart affected services as appropriate. Test restores in a safe environment. For disaster recovery, keep backups on a separate/mounted volume or copy archives off-host as part of your operational process.

## Operations and troubleshooting

- **Config validation:** run `./setup.sh --dry-run --config /path/to/config` to validate settings and preview planned modules without system changes.
- **Re-runs:** `sudo ./setup.sh` is idempotent; review output for modules that changed state or restarted services.
- **SSH safety:** always keep an existing session open and verify new SSH access (port, key, user) in a separate session before disconnecting. If lockout safety blocks setup, provide `ADMIN_SSH_PUBLIC_KEYS` or intentionally set `ALLOW_LOCKOUT_RISK=yes`.
- **Firewall and Docker ports:** UFW defaults to deny incoming (SSH rate-limited + configured ports allowed). Docker-published ports are additionally guarded by conservative `DOCKER-USER`/forward restrictions; validate external reachability for any `-p`/Compose `ports` you publish and adjust rules intentionally if exposure is required.
- **Service checks:** `sudo systemctl status ssh|sshd ufw fail2ban docker`, `sudo ufw status verbose`, `sudo fail2ban-client status sshd`, `docker info`.
- **Logs:** setup output is printed to stdout/stderr; backups log to `/var/log/spectre-docker-backup.log`; system service logs via `journalctl -u <service>`.
- **Validation:** see [`docs/validation.md`](docs/validation.md) for a host-level checklist.

## Development checks

```bash
find . -name "*.sh" -type f -print0 | xargs -0 -n1 bash -n
# if available:
shellcheck -S style setup.sh lib/*.sh modules/*.sh templates/backup/spectre-docker-backup.sh templates/firewall/spectre-docker-apply-docker-fw.sh
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make focused changes
4. Run `bash -n` and `shellcheck` on changed scripts
5. Open a pull request

## License

Proprietary. Copyright (c) 2026 bigwalkdoe. All rights reserved.
No use, copy, modify, distribute, or sublicense rights are granted except
under a commercial license agreement. Commercial licenses:
https://arcvanti-devtools.fly.dev/catalog/

## Commercial License

Evaluate locally. For supported/production use, get a commercial license at [Arcvanti Devtools](https://arcvanti-devtools.fly.dev/catalog/) — or get the [Bundle](https://arcvanti-devtools.fly.dev/catalog/) for all tools.

### Activate a license

```bash
export DEVTOOLS_LICENSE_KEY="your-license-key"
export DEVTOOLS_ENFORCE=1
sudo -E ./setup.sh
```

License validation is opt-in. When `DEVTOOLS_ENFORCE=1`, `setup.sh` validates the key once at startup against the Arcvanti license server (`LICENSE_SERVER` overrides the default). When unset, no license check runs.

