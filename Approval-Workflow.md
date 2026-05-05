# Approval Workflow

Sauron supports multi-step approval for DNS changes.

When enabled for a zone policy, add/modify/delete requests can be held as pending until approvers decide.

## Prerequisites

### 1) Configure mail and approval settings in `config`

Typical settings:

```perl
$SAURON_MAILER = '/usr/sbin/sendmail';
$SAURON_MAILER_ARGS = '-t';
$SAURON_MAIL_FROM = 'postmaster@example.org';

$SAURON_BASE_URL = 'https://sauron.example.org/cgi-bin/sauron.cgi';
$SAURON_APPROVAL_REMINDER_HOURS = 24;
$ALEVEL_APPROVAL_ADMIN = 5;
```

### 2) Ensure users have valid email addresses

Approvers receive notification emails.

### 3) Assign privileges

- Superusers can manage approval policies and approve.
- Policy admins need sufficient authorization level (see `ALEVEL_APPROVAL_ADMIN`).
- Zone readers/writers can view requests in their zone scope.

## Configure policy in Web UI

Use menu: Approvals.

Recommended setup order:

1. Create policy.
2. Add rule(s).
3. Add level(s).
4. Add approver(s) to each level.

## Policy fields

- Active
- On add
- On modify
- On delete
- Match mode: OR (any rule) or AND (all rules)

## Rule fields

- Record types (CSV or symbolic names)
- Domain regexp

Common symbolic type names include:

- HOST, A, AAAA
- CNAME / ALIAS
- MX, SRV, TXT, TLSA, NAPTR, CAA
- DHCP, RESERVATION

## Level fields

- Level order (1, 2, 3...)
- Level type:
  - OR: one approver decision can complete level
  - AND: all approvers must approve

## Request lifecycle

1. User submits change.
2. Sauron checks matching policy/rules.
3. If approval required, request is stored as pending.
4. Approvers receive notifications.
5. Approver opens request and submits Approve/Reject (reason is required).
6. Request advances level-by-level until final decision.
7. On final approval, Sauron applies change.

Request status values:

- `P` = Pending
- `A` = Approved/applied
- `R` = Rejected

## Daily operations

- Approvals -> Pending: review open requests
- Approvals -> All Requests: audit and history
- Request detail page shows:
  - Request metadata
  - Current level
  - Prior decisions at level
  - Audit log events

## Reminder automation

Send reminders for stale requests:

```bash
perl ./send-approval-reminders --hours 24
```

Preview only:

```bash
perl ./send-approval-reminders --dry-run --hours 24
```

## Useful cron example

```cron
# Every hour: remind pending approvals older than 24h
5 * * * * cd /usr/local/sauron && perl ./send-approval-reminders --hours 24
```

## Troubleshooting

- No emails sent:
  - Verify `SAURON_MAILER`, `SAURON_MAIL_FROM`, MTA availability.
- User cannot approve:
  - Confirm user is assigned as approver in current level.
- Request not visible:
  - Check zone selection and zone-level permissions.
- Changes remain pending:
  - Verify policy levels/approver assignments and level type logic.
