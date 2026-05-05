# Quick Start

This page gives a practical first run path for Sauron.

## Path A: Start from scratch

### 1) Create an administrator account

```bash
cd /usr/local/sauron
./adduser --superuser
```

### 2) Login to web UI

Open `sauron.cgi` in your browser and sign in as the admin user.

### 3) Create your first server

In the web UI:

1. Open Servers -> Add.
2. Fill DNS/DHCP server settings.
3. Save.

### 4) Add networks and VLANs

In Nets menu:

1. Add net for delegated networks.
2. Add subnet for internal topology.
3. Add VLANs if you use L2 segmentation.

### 5) Add baseline zones

In Zones menu:

1. Run Add Default Zones.
2. Add your real forward/reverse zones.
3. Edit zone NS/MX/SOA related settings as needed.

### 6) Add hosts

In Hosts menu:

1. Add host records.
2. Add aliases, MX/SRV/TXT/TLSA/NAPTR/CAA where needed.
3. Use groups/templates to reduce repetitive edits.

### 7) Generate configuration files

```bash
./sauron --bind --dhcp --updateserial --check <servername> /path/to/output/
```

Then deploy/reload BIND and DHCP with your normal service process.

## Path B: Import existing DNS/DHCP configuration

Import existing BIND setup:

```bash
./import <servername> /etc/named.conf
```

Import DHCP data into the same server:

```bash
./import-dhcp --global <servername> /etc/dhcpd.conf
```

Optional: import additional zones individually:

```bash
./import-zone <servername> example.org /tmp/example.org.zone
```

Optional: update comments from zone file:

```bash
./import-zone-comments <servername> example.org /tmp/example.org.zone
```

### Check pending and generate

```bash
./status --pending=<servername>
./sauron --all --updateserial --check <servername> /path/to/output/
```

Exit code reminder:

- `status --pending=<server>` returns `2` when pending changes exist.

### Useful first automation jobs

- `update-dhcp-info` to refresh lease activity from DHCP logs
- `check-pending` to notify and optionally run update command
- `send-approval-reminders` if approvals are enabled
