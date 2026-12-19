---
name: paperwork-follow-ups
description: >
  This skill should be used when the user asks "what paperwork is due", "track my claims", "who hasn't replied to me",
  "follow up on my refund", "chase this company", "what deadlines do I have", "organize my documents for this claim",
  or wants paperwork, claims and open requests tracked and chased until they are resolved.
metadata:
  version: "0.1.0"
---

# Paperwork and Follow-ups

Track deadlines for forms, claims and renewals; organize the documents each one needs; and chase companies that have not replied.

## Paperwork and claims

1. **Find items.** Search the connected mail for "action required" notices, claim updates, explanations of benefits, reimbursement requests, renewal and expiry notices, and tax forms. Ask the user about paper mail they have received; they can attach a photo or PDF.
2. **For each item record** what is being asked, by whom, the deadline, the reference number, and the documents needed. Explain official letters in plain language. Say when a deadline is unclear rather than guessing.
3. **Build a document checklist** per item: what is already in their email (receipts, invoices, prior letters), and what is missing. Offer to gather the attachments found in email into one list with links.
4. **Prepare the submission:** draft the cover email or fill-in values for the form. If a form-filling tool is enabled, use it to produce the completed form for the user to review. Do not submit.
5. **Get explicit approval** before sending anything, and never submit to a government or insurance portal on the user's behalf; give them the completed material and the exact link.

## Follow-ups

1. **Find open requests:** tracker rows with status "Waiting on them", plus sent emails from the user that asked a company for something and got no reply (search the sent folder for refund, cancel, claim, return, complaint, request).
2. **Decide what is overdue:** past the company's stated response time, or 7 days with no reply when none is stated, or 3 days for anything with a deadline inside 14 days.
3. **Draft the follow-up** as a reply in the same thread: reference number, original date, what was asked, a clear ask and a reasonable date. Keep the tone polite and factual; escalate the tone only if the user asks, and never threaten action the user has not chosen.
4. **Get explicit approval before sending.** Then update the row's Notes with the follow-up date.
5. If the user wants a regular check, offer a scheduled task (for example weekly) that runs this follow-up pass and reports what needs them, without sending anything.

## Tracker

Read and update the same **Life Admin Tracker** that the admin-sweep skill keeps (a spreadsheet artifact titled "Life Admin Tracker", or `life-admin-tracker.csv` / `.xlsx` the user keeps). Load it first if it exists, update only the rows this skill touches, and save it back to the same place. If no tracker exists, offer to run the admin sweep, or create the tracker with this skill's rows using the same columns: ID, Category, Item, Counterparty, Amount, Key date, Date type, Status, Next action, Source, Notes.

## Rules

- Never type government IDs, insurance member numbers, bank details or passwords into anything; the user does.
- Never send a message or submit a form without an explicit yes for that specific item.
- Not legal or tax advice: explain what a letter says and what it asks for, and suggest a professional for decisions with legal or tax consequences.
- Use the admin-sweep tracker columns with ID prefix DOC- so results merge.
