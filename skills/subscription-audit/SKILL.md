---
name: subscription-audit
description: >
  This skill should be used when the user asks to "find my subscriptions", "what am I paying for every month",
  "audit my subscriptions", "find price increases", "cancel a subscription", "which trials are ending",
  "negotiate my bill", or wants recurring charges reviewed and unwanted ones cancelled.
metadata:
  version: "0.1.0"
---

# Subscription Audit

Find recurring charges, show what they cost per month and per year, flag waste, and prepare cancellations or negotiation requests for the user to approve.

## Procedure

1. **Collect.** Search the connected mail (Gmail or Outlook) for receipts, renewal notices, trial notices and price-change notices over the last 13 months (one year plus a month catches annual plans). If a read-only bank or card connector or plugin is enabled, cross-check charges there; if the user attaches a statement, read it.
2. **Normalize.** For each service record: name, plan, amount, billing period, last charge date, next renewal, payment method (last 4 digits at most), source email. Convert every amount to a monthly and an annual figure in code.
3. **Flag**, with the reason:
   - Price increase (compare the latest charge with earlier ones, or a price-change email).
   - Trial converting to paid within 14 days.
   - Duplicate or overlapping services (two music services, two cloud storage plans, a bundle that already includes a separately paid service).
   - Not used: only when there is evidence (for example no login or usage emails) and say it is a guess otherwise.
   - Annual renewal within 30 days.
4. **Report.** Total monthly and annual spend, then the flagged items with potential annual savings, then the rest. Save the rows to the tracker (see Tracker below) and show the summary in the reply.
5. **Ask** which items to keep, cancel, downgrade or negotiate.

## Cancelling

For each item the user chooses to cancel:

1. Find the cancellation route: the account settings page named in the provider's emails, a cancellation email address, or the provider's help page (search the web for "<provider> cancel subscription" and use the provider's own domain).
2. Note the terms: notice period, refund or pro-rating, what is lost (stored data, grandfathered price), last day of access.
3. Prepare the action:
   - Email route: draft the cancellation email (as a draft in the mail tool, not sent). Include account email, plan, request for written confirmation and the effective date.
   - Website route: give the exact steps and the direct link. If a browser is available and the user asks, open the page and go up to the final confirm button, then stop and ask.
4. **Get explicit approval before sending any email or pressing any cancel or confirm button.** Name the service and what will happen.
5. After the user confirms it is done, mark the tracker row "Waiting on them" until a confirmation email appears, then "Done".

## Negotiating

For bills that are commonly negotiable (internet, mobile, insurance, some streaming retention offers), draft a short, polite request: current price, tenure, competitor price if the user supplies one, and the ask. Never invent a competitor offer or a fact about the user.

## Tracker

Read and update the same **Life Admin Tracker** that the admin-sweep skill keeps (a spreadsheet artifact titled "Life Admin Tracker", or `life-admin-tracker.csv` / `.xlsx` the user keeps). Load it first if it exists, update only the rows this skill touches, and save it back to the same place. If no tracker exists, offer to run the admin sweep, or create the tracker with this skill's rows using the same columns: ID, Category, Item, Counterparty, Amount, Key date, Date type, Status, Next action, Source, Notes.

## Rules

- Never enter payment details, passwords or account numbers. The user signs in themselves.
- Never cancel, downgrade or send anything without an explicit yes for that specific item.
- Do not give financial advice about which plan to choose beyond cost comparison; note you are not a financial advisor if asked.
- Use the tracker columns from the admin-sweep skill (ID prefix SUB-) so results merge.
