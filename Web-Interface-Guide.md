# Web Interface Guide

Sauron web UI is implemented as CGI (`sauron.cgi`) and is designed for low-dependency browser usage.

## Access and session model

- Authentication is done through Sauron user accounts (or optional external auth).
- Sessions use cookies.
- HTTPS-only access is strongly recommended.

Important config flags:

- `SAURON_SECURE_COOKIES`
- `SAURON_AUTH_MODE`
- `SAURON_AUTH_PROG`
- `SAURON_USER_TIMEOUT`

## Menu overview

### Hosts

- Search and browse hosts in selected zone.
- Add/edit/delete hosts and record variants (A/AAAA, CNAME, MX, SRV, TXT, TLSA, NAPTR, CAA, DHCP-only, reservation).

### Zones

- Select, add, copy, delete, edit zones.
- View pending changes.
- Add default zones.
- Catalog-related administration is available via Catalog Groups (admin).

### Approvals

- Manage approval policies/rules/levels/approvers (policy admins).
- Review pending and historical requests.
- Approvers can approve/reject requests with mandatory reason.

### Nets

- Manage nets/subnets and VLANs.
- Supports topology data used for DHCP generation.

### Templates

- Manage MX, WKS, and HINFO templates.

### Groups

- Manage host groups used for shared attributes and DHCP behavior.

### ACLs

- Manage ACL and key objects (typically higher-privilege users only).

### Servers

- Select and manage server definitions.

### Login

- User info, session info, password change, defaults, and admin diagnostics.

## Permission model (high level)

Sauron uses user/group privileges with server and zone scope, plus optional restrictions:

- Server/Zone access mode (`R`, `RW`, `RWX`)
- Net/IP restrictions
- Hostname/IP mask restrictions
- Authorization levels for selected UI functions

CLI account utilities:

- `adduser`, `moduser`, `deluser`
- `addgroup`, `modgroup`, `delgroup`

## Typical operator flow in UI

1. Select server and zone.
2. Search/edit hosts.
3. Check pending changes in Zones.
4. If approvals are enabled, monitor Approvals -> Pending.
5. Run generator (`sauron`) from CLI to publish changes.

## Browser CGI (optional)

`browser.cgi` provides a read-only DNS browser view controlled by `config-browser` mapping.
