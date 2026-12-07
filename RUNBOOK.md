# Hollow Creek Outfitters — Administrator runbook

## Daily checks (new01)
```sh
systemctl is-active nginx mariadb inventory smbd cron scanner-collect.timer
systemctl --failed
findmnt /srv/bak
df -h / /srv/bak
sudo mariadb -e 'SELECT COUNT(*) FROM inventory.items;'
```
From desk: `curl -I http://inventory.hollowcreek.lan` and `smbclient //office.hollowcreek.lan/office -U carla -c ls`. Expect HTTP 200 and authorized directory listing. Never put passwords on command lines.

## Service locations
- `/opt/inventory/app.py`, `/etc/inventory.env` (root-only), inventory systemd unit, Nginx inventory site; Gunicorn localhost:8000.
- `/etc/samba/smb.conf`, `/srv/office`, `/srv/scanner-drop`, `/srv/scanner-staging` (root-only).
- `/usr/local/sbin/scanner-collect`, `scanner-collect.service`, `scanner-collect.timer`.
- `/usr/local/sbin/shop-backup`, `/etc/cron.d/shop-backup`, `/srv/bak` (dedicated ext4 disk).

## Backups
Nightly 01:30 local time. Run `sudo /usr/local/sbin/shop-backup`; inspect `sudo ls -lh /srv/bak` and `sudo tail /var/log/shop-backup.log`. Verify mount UUID 3bf4e082-3091-4aa0-9295-72b76f144951. Check selected SQL archive with `sudo gzip -t /srv/bak/<filename>` and office archive with `sudo tar -tzf /srv/bak/<filename>`. Replace placeholders with actual names. Do not delete backups without retention approval. First manual backup verified; scheduled run and restore not verified.

## Restore drill (proposed, not executed)
Choose matching dated SQL and office archives; verify integrity. Restore SQL into an isolated test database on an authorized test environment, not production; inspect dump for database-selection statements first. Extract office archive into a private empty test directory, compare contents and permissions. Verify counts and representative files. For production restore, obtain approval, stop writers, take a current backup, restore selected data, validate, then restart and test from desk. Record results.

## Add an office user
With owner approval, replace USER with the authorized login: `sudo useradd -M -s /usr/sbin/nologin -G office USER`; `sudo smbpasswd -a USER`; `id USER`; `sudo pdbedit -L`. Test authenticated share from desk. Deliver password securely. Do not add scanner to office group or grant guest office access.

## Troubleshooting
- HTTP 502: check DNS, `systemctl status inventory mariadb nginx`, `journalctl -u inventory -n 50`, disk usage, local backend response.
- SMB: use full `//office.hollowcreek.lan/office` path, check `testparm -s`, account/group and permissions.
- DNS: `nslookup inventory.hollowcreek.lan 10.186.4.1`; compare normal lookup; `sudo resolvectl flush-caches` on desk. Do not edit managed resolv.conf.
- Scanner: check timer and `journalctl -u scanner-collect`; test harmless upload and collection without exposing existing scans.

## Rollback
Stop new writes, preserve new changes, power on retained shop01 only with authorization. Reconcile post-cutover data before reverting. Start old inventory, smbd and scanner timer; restore inventory and office DNS overrides to 10.186.4.10, apply Unbound and flush desk cache. Test both services. Old server is not trusted for long-term use; never delete it or allow simultaneous writable production copies.

## Open issues
Verify final SQL count and exact file set, Front authentication, guest denial, scanner end-to-end collection, scheduled backup and isolated restore, new01 SSH/firewall and reboot persistence. Arrange retention/off-host copies, TLS, secure password handoff and cleanup of temporary migration files/keys. No actual portfolio URL supplied.
