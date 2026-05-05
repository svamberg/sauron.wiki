# Installation and Setup

This page describes a practical installation flow for Sauron on Linux,
using PostgreSQL and CGI.

## Requirements

Minimum practical stack:

- PostgreSQL (15.x recommended)
- Perl 5 with required modules
- DBI + DBD::Pg (recommended and default backend)
- BIND 9 (if you generate DNS configs)
- ISC DHCP (if you generate DHCP configs)
- Web server with CGI support (for `sauron.cgi`)

Useful Perl modules used in this tree include:

- CGI
- DBI, DBD::Pg
- Net::DNS
- Net::IP
- Net::Netmask / NetAddr::IP
- Digest::MD5, Digest::HMAC, Digest::SHA1, MIME::Base64
- Crypt::Cipher::RC5
- Text::Table

## 1. Build and install

From the project root:

```bash
./configure
make
make docs      # optional
make install
```

Default paths are typically:

- Program directory: `/usr/local/sauron`
- Config directory: `/usr/local/etc/sauron`

Use `--prefix` and `--sysconfdir` in `configure` if needed.

## 2. Prepare PostgreSQL

Example setup:

```bash
sudo -u postgres createdb sauron
sudo -u postgres psql -d postgres -c "CREATE USER sauron WITH PASSWORD 'change_me';"
sudo -u postgres psql -d postgres -c "ALTER DATABASE sauron OWNER TO sauron;"
```

## 3. Configure Sauron

Edit the main config file (`config`) and browser config (`config-browser`) in your config directory.

At minimum, set:

```perl
$PROG_DIR = "/usr/local/sauron/";
$LOG_DIR = "$PROG_DIR/logs/";
$SERVER_ID = "your-server-id";

$DB_DSN = "dbi:Pg:dbname=sauron;host=localhost;port=5432";
$DB_USER = "sauron";
$DB_PASSWORD = "change_me";
```

Notes:

- DBI/DBD::Pg is the default and recommended backend.
- Legacy Pg backend is deprecated.

## 4. Initialize database schema

From the installed program directory:

```bash
cd /usr/local/sauron
./createtables
./status
./status --versions
```

## 5. Initialize global data tables

Load OUI and root hints data:

```bash
./import-ethers contrib/Ethernet.txt
./import-ethers --force contrib/additional-ether-codes.txt
./import-roots default contrib/named.root
```

## 6. Configure web server (CGI)

Expose these CGI scripts:

- `cgi/sauron.cgi`
- `cgi/browser.cgi` (optional read-only browser)

Also expose icons under a web path such as `/sauron/icons`.

Common setup is symlinking CGI scripts into your `cgi-bin` and icon files into your web root.

## 7. Basic validation checklist

- `./status` returns database OK
- `./status --config` prints expected runtime config
- web login page is reachable over HTTPS
- icons load correctly in the web UI

## Upgrade and migration notes

Always back up first.

1. Backup database.
2. Apply needed DB conversion scripts from `sql/` (`dbconvert_*`).
3. Run `VACUUM ANALYZE`.
4. Verify with `./status`.

Backend migration (legacy Pg to DBI):

- Preferred: rebuild with DBI (`./configure --with-DBI`, then `make install`)
- Existing install: ensure `Sauron/DB.pm` points to `DB-DBI.pm`

## Security baseline

- Serve `sauron.cgi` over HTTPS only.
- Restrict CGI access by firewall or web server ACLs.
- Protect config files (especially DB credentials).
- Restrict direct database access to trusted hosts/users.
