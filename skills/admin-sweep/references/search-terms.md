# Mail search terms by category

Run one search per line group, restricted to the look-back window. Adapt syntax to the mail tool (Gmail operators such as `newer_than:90d`, or the Outlook search tool's date filters).

## Subscriptions and bills
- receipt, "your subscription", renewal, "will renew", "auto-renew", membership
- "price change", "price increase", "new price", "rate change"
- "free trial", "trial ends", "trial ending"
- invoice, "amount due", "payment due", statement, "bill is ready", autopay

## Purchases, returns and warranties
- "order confirmation", "your order", shipped, delivered, "has been delivered"
- "return", "return window", "return by", refund, "refund issued"
- warranty, "protection plan", "product registration"

## Appointments
- appointment, "time to schedule", "due for", reminder, "annual", checkup, cleaning, renewal
- "book now", "schedule your", recall, service due, inspection

## Paperwork and claims
- claim, "explanation of benefits", EOB, reimbursement, "action required", "response required"
- "documents needed", "please submit", deadline, "expires", "expiration", renewal notice
- tax form, 1099, W-2, "property tax", registration, license, passport

Skip promotional mail (sales, newsletters) unless it states a price change for something the user already pays for.
