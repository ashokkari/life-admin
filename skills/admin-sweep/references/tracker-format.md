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
| Source | Sender, date and subject of the email it came from | Acme Sports order email, 2026-12-05, "Your order shipped" |
| Notes | Assumptions, policy details, reference numbers | Policy assumed 30 days; not stated in email |

## Where the tracker lives

Keep exactly one tracker, named **Life Admin Tracker**, and reuse it every session. Look for it before creating anything, in this order, and use the first that works:

1. **A spreadsheet artifact** (when the session can make artifacts): list the user's artifacts and open the one titled "Life Admin Tracker"; create it from the spreadsheet (Sheets) type only if none exists.
2. **A file in a connected folder** on the user's computer: `life-admin-tracker.csv` in the folder the user chooses; remember the path by mentioning it in the summary.
3. **A file the user keeps**: deliver `life-admin-tracker.xlsx` and ask the user to attach it next time.

When loading, match items by ID first, then by Counterparty plus Item. Never create a second tracker; if two are found, ask which one to keep.

## Status rules

- **Open**: found, nothing done yet.
- **Waiting on me**: the user must decide or act.
- **Waiting on them**: a request was sent; record the date sent in Notes so paperwork-follow-ups can chase it.
- **Done**: confirmation, refund or completed appointment seen.
- **Dismissed**: the user said to ignore it.

## Priority order

Overdue, then due within 7 days, then highest amount, then the rest by key date.
