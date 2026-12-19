# Tracker format

One row per item. Use these columns, in this order, in every skill of the plugin so trackers can be merged.

| Column | Meaning | Example |
|---|---|---|
| ID | Short stable key: category prefix + number | SUB-03, RET-01, APT-02, DOC-05 |
| Category | Subscription, Bill, Return, Warranty, Appointment, Paperwork | Return |
| Item | What it is, in a few words | Running shoes from Acme Sports |
| Counterparty | Company, office or provider | Acme Sports |
| Amount | Money at stake, with currency | $89.00 |
| Key date | The date that matters | 2027-01-04 |
| Date type | What the key date is | Return window closes |
| Status | Open, Waiting on them, Waiting on me, Done, Dismissed | Open |
| Next action | One verb-first step | Print return label |
| Source | Sender, date and subject of the email it came from | orders@acme.example, 2026-12-05, "Your order shipped" |
| Notes | Assumptions, policy details, reference numbers | Policy assumed 30 days; not stated in email |

## Status rules

- **Open**: found, nothing done yet.
- **Waiting on me**: the user must decide or act.
- **Waiting on them**: a request was sent; record the date sent in Notes so paperwork-follow-ups can chase it.
- **Done**: confirmation, refund or completed appointment seen.
- **Dismissed**: the user said to ignore it.

## Priority order

Overdue, then due within 7 days, then highest amount, then the rest by key date.
