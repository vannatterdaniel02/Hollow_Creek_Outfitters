# Hollow Creek Outfitters — IT 186 final engagement

Restored an inherited Linux server, contained security risks, and migrated business services to a clean Debian 13 VM. Post-shutdown testing confirmed HTTP 200 and authenticated office access from the desk.

## Infrastructure
| VM | Role | Address | State |
|---|---|---|---|
| 480 | OPNsense | 10.186.4.1 | Running |
| 481 | Desk | 10.186.4.5 | Running |
| 482 | shop01 | 10.186.4.10 | Stopped, retained |
| 483 | new01 | 10.186.4.20 | Running |

Inventory: `http://inventory.hollowcreek.lan`; office: `//office.hollowcreek.lan/office`. Both DNS overrides point to new01. Nginx proxies to Gunicorn/Flask; MariaDB stores inventory. Samba provides office and isolated scanner drop. Cron runs backups on dedicated storage; systemd timer collects scans.

## Findings and outcomes
- Wrong backup UUID filled root filesystem and prevented database startup; repaired mount and backups.
- Corrected office group typo and isolated guest scanner access.
- Contained suspicious SUID executable, contractor account and reverse tunnel; hardened old SSH/firewall.
- Migrated to clean server, reset Samba passwords, configured least-privilege application database access.
- Corrected stale SQL import and DNS cache during cutover; retained old VM for rollback.

See [RUNBOOK.md](RUNBOOK.md) for administration and open verification items. Do not publish credentials, keys, business data or raw logs. Operational cutover verified December 6, 2026 EST. Final data comparison, restore drill and new-host hardening remain unconfirmed.
