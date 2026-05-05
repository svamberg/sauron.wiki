# Sauron User Documentation

Sauron is a DNS and DHCP management system built around a PostgreSQL database,
with both a web interface and command-line tools.

This wiki focuses on practical operator documentation for installing,
configuring, and running Sauron.

## Start Here

- [Installation and Setup](Installation-and-Setup.md)
- [Quick Start](Quick-Start.md)
- [Web Interface Guide](Web-Interface-Guide.md)
- [CLI Reference](CLI-Reference.md)
- [Approval Workflow](Approval-Workflow.md)
- [Catalog Zones](Catalog-Zones.md)
- [Operations and Troubleshooting](Operations-and-Troubleshooting.md)

## Typical Workflow

1. Install Sauron and configure database access.
2. Initialize database schema and global tables.
3. Create users, servers, zones, and hosts.
4. Optionally enable approval policies for DNS changes.
5. Generate DNS/DHCP configurations with `sauron`.
6. Validate and deploy generated configuration files.

## Core Components

- Web UI: `cgi/sauron.cgi`
- Optional DNS browser: `cgi/browser.cgi`
- Generator: `sauron`
- Status and maintenance: `status`, `check-pending`, `update-dhcp-info`
- Database initialization: `createtables`, `runsql`

## Notes

- DBI/DBD::Pg is the recommended and default database backend.
- The legacy Pg backend is deprecated.
- Most CLI tools provide detailed usage via `--help`.
