# Operations and Troubleshooting

This page summarizes day-2 operations for running Sauron in production.

## Daily / routine checks

### Health and versions

```bash
./status
./status --versions
```

### Pending changes overview

```bash
./status --pending
./status --pending=<servername>
```

Notes:

- `status --pending=<server>` exits with code `2` when pending changes exist.

### Generate and validate output

```bash
./sauron --all --updateserial --check <servername> /path/to/output/
```

Use `--check` in automation to avoid deploying invalid config.

## Common cron jobs

Example snippets:

```cron
# Parse DHCP logs and update host dhcp_date
10 * * * * cd /usr/local/sauron && ./update-dhcp-info --commit ns1 /var/log/dhcpd.log

# Notify if pending changes exist (and optionally run a command)
15 * * * * cd /usr/local/sauron && ./check-pending ns1 dns-admins@example.org

# Approval reminders
5 * * * * cd /usr/local/sauron && perl ./send-approval-reminders --hours 24

# Optional external catalog sync
30 * * * * cd /usr/local/sauron && ./import-catalog-zone --sync --nameserver=ns1.example.net ns1 catalog.example.net
```

## Backup and restore

### Backup

```bash
sudo -u postgres pg_dump -Fc sauron > /var/backups/sauron-$(date +%F).dump
```

### Restore

```bash
sudo -u postgres createdb sauron_restore
sudo -u postgres pg_restore -d sauron_restore /var/backups/sauron-YYYY-MM-DD.dump
```

## Upgrade runbook

1. Backup DB.
2. Deploy new code.
3. Apply needed `sql/dbconvert_*` scripts.
4. Run `VACUUM ANALYZE`.
5. Validate with `./status` and generator dry run.

## Troubleshooting quick table

### `status` shows DB connection error

- Verify `DB_DSN`, `DB_USER`, `DB_PASSWORD` in config.
- Verify PostgreSQL service and pg_hba access.

### `sauron --check` fails

- Ensure checker binaries are configured and executable:
  - `SAURON_NAMED_CHK_PROG`
  - `SAURON_ZONE_CHK_PROG`
  - `SAURON_DHCP_CHK_PROG` (and DHCPv6 if used)

### CGI unavailable or disabled

- `./status --config` to inspect active config values.
- Re-enable CGI if disabled:
  - `./status --cgi-enable`

### Approval emails not sent

- Verify `SAURON_MAILER`, `SAURON_MAILER_ARGS`, `SAURON_MAIL_FROM`.
- Check local MTA/sendmail behavior.

### `send-approval-reminders` permission issue

- Run with Perl explicitly:
  - `perl ./send-approval-reminders --hours 24`

### Useful maintenance utilities

- `expire-hosts` for stale DHCP host cleanup workflows
- `dbcheck` for consistency validation/fixes
- `compare-zones` to compare generated vs expected zone files
