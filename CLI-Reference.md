# CLI Reference

This page summarizes commonly used Sauron command-line tools.

For full options, run each command with `--help`.

## General behavior

- Many bulk-modification tools are safe by default and require `--commit`.
- Most commands are intended for administrators and bypass web UI access control.
- Run commands from the Sauron program directory so relative paths and config are resolved correctly.

## Core system and setup

- `status [options]`
  - Health, config, versions, pending changes, CGI enable/disable.
- `createtables`
  - Creates all required schema objects (interactive confirmation).
- `runsql [--separate] <file> [file ...]`
  - Executes SQL files against Sauron DB.
- `dbcheck --check[=group] [--commit] [--yes]`
  - Checks and optionally fixes consistency issues.

## Users and groups

- `adduser [--user=...] [--passwd=...] [--superuser] ...`
- `moduser <username> [options]`
- `deluser [--user=<username>]`
- `addgroup [--group=name] [--name="..."]`
- `modgroup <groupname> [options]`
- `delgroup [--group=<groupname>] [--newgroup=<groupname>]`
- `last [-num] [username]`

## Zone and host import

- `import [options] <servername> <named.conf file>`
  - Imports full BIND configuration.
- `import-dhcp [options] <servername> <dhcpd.conf file>`
  - Imports DHCP topology and host MAC data.
- `import-zone [options] <servername> <zone> [zone file]`
  - Imports a single zone from file or AXFR source.
- `import-zone-comments [options] <servername> <zone> [zone file]`
  - Imports comments from zone file into existing records.
- `import-catalog-zone [options] <servername> <catalog-zone> [zone file]`
  - Imports external RFC 9432 catalog zone as shadow catalog.
- `import-roots [--update] <servername|default> <named.root>`
- `import-ethers [--force] [--verbose] <Ethernet.txt>`
- `import-nets [OPTIONS] <servername> <inputfile>`

## Zone and host creation / bulk update

- `addzone <server> <zone> [--reverse] [--type=M|F|H|S]`
- `addhosts <server> <zone> <file> [options]`
- `generatehosts <server> <zone> <hostname> <starting-IP> <count> [options]`
- `modhosts <server> <zone> [options]`
- `update-hosts [OPTIONS] <servername> <zonename> <inputfile>`
- `remove-hosts [OPTIONS] <servername> <inputfile>`
- `addipv6 [options] <server> <zone> <selection-cidr>`
  - Complex tool, see `--help`/`--man`.
- `expire-hosts [OPTIONS] <servername> [zonename ...]`

## Generation and export

- `sauron [--bind|--dhcp|--dhcp6|--all] [--updateserial] [--check] <servername> [target dir]`
  - Generates DNS/DHCP configs from DB.
- `export-networks [OPTIONS] <servername>`
- `export-hosts [OPTIONS] <servername> [zonename ...]`
- `export-ip-list [OPTIONS] <servername> [networknamemask ...]`
- `export-by-group [--any] [--csv] <servername> <domain-regex> <group-regex>`
- `export-vmps [OPTIONS] <servername> <vmpsdomain> <filename>`

## Monitoring and automation helpers

- `status --pending`
- `status --pending=<servername>`
  - Exit code `2` means pending modifications exist.
- `check-pending [OPTIONS] <servername> <emailaddress>`
  - Cron helper that mails pending summary and can run post-command.
- `update-dhcp-info [--commit] [--year=YYYY] <servername> <logfile>`
  - Parses DHCP logs and updates host lease timestamps.
- `send-approval-reminders [--hours N] [--dry-run]`
  - Sends reminder emails for older pending approval requests.
  - If not executable in your environment, run as `perl ./send-approval-reminders ...`.

## Security and key utilities

- `keygen <server> [OPTIONS]`
  - TSIG/DNSSEC key management and Sauron master key operations.

## Utility / diagnostics

- `compare-zones --zone1 <file> --zone2 <file> [OPTIONS]`
  - Compares zone files with optional canonicalization and ignore filters.

## Safety checklist before running write operations

1. Verify target server/zone names.
2. Run without `--commit` where supported.
3. Check `status --pending=<server>` before and after.
4. Generate with `sauron --check` before deployment.
