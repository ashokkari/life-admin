---
name: returns-and-warranties
description: >
  This skill should be used when the user asks "what can I still return", "track my return deadlines",
  "help me return this", "did my refund come through", "is this still under warranty", "file a warranty claim",
  or wants purchases matched to return windows, refunds and warranty coverage.
metadata:
  version: "0.1.0"
---

# Returns and Warranties

Find recent purchases, work out return and warranty deadlines, prepare return requests and claims, and track refunds.

## Procedure

1. **Find purchases.** Search the connected mail for order confirmations, shipping and delivery emails in the window the user gives (default 60 days for returns; 3 years for warranties if the user asks about warranties). Group emails by order number.
2. **Find the policy.** Use the return policy stated in the order email. If it is not there, look it up on the retailer's own website and record the URL. If still unknown, mark the deadline "unconfirmed" rather than guessing silently.
3. **Compute deadlines in code.** Return deadline = delivery date (or order date, if the policy says so) + policy days. Warranty end = purchase date + warranty length. Flag anything closing within 7 days.
4. **Report** open return windows soonest first, then refunds still pending, then items under warranty. Use the admin-sweep tracker columns with ID prefixes RET- and WAR-.

## Starting a return

When the user picks an item to return:

1. Find the return route: the retailer's returns portal link from the order email or website, or a support address.
2. Gather what the portal will ask: order number, item, reason, preferred refund method. Ask the user for the reason; do not invent one.
3. Draft the return request (email draft in the mail tool, or the exact portal steps). If a browser is available and the user asks, fill the portal up to the final submit button and stop.
4. **Get explicit approval before submitting or sending.**
5. Mark the row "Waiting on them" with the date, and remind the user of drop-off or pickup deadlines from the confirmation.

## Tracking refunds

Search for refund or credit emails matching the order number. If none appears within the retailer's stated refund time (or 14 days after the return was received, when no time is stated), hand the item to the paperwork-follow-ups skill to draft a follow-up.

## Warranty claims

Collect: product, model and serial number if present in emails, purchase date, proof of purchase (the order email), description of the fault from the user. Draft the claim message or list the manufacturer's claim steps from its own website. Get approval before sending.

## Tracker

Read and update the same **Life Admin Tracker** that the admin-sweep skill keeps (a spreadsheet artifact titled "Life Admin Tracker", or `life-admin-tracker.csv` / `.xlsx` the user keeps). Load it first if it exists, update only the rows this skill touches, and save it back to the same place. If no tracker exists, offer to run the admin sweep, or create the tracker with this skill's rows using the same columns: ID, Category, Item, Counterparty, Amount, Key date, Date type, Status, Next action, Source, Notes.

## Rules

- Never enter payment or bank details. Refund destinations are the user's choice, entered by them.
- Never submit a return, claim or message without an explicit yes for that item.
- Treat links in emails with care: use the retailer's known domain; do not follow a link from an unexpected sender.
