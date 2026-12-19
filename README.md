# Life Admin

A personal administration assistant. It reads your email and calendar, keeps one tracker of the admin you need to deal with (and picks it up again next time), and drafts the cancellations, returns, bookings and follow-ups for you to approve.

## Install

- **Claude (web, desktop, Cowork):** open **Plugins** in Claude, search for **Life Admin** in the directory, and add it.
- **Claude Code:**

  ```
  /plugin marketplace add ashokkari/life-admin
  /plugin install life-admin@life-admin
  ```

## Skills

| Skill | What it does |
|---|---|
| admin-sweep | Scans mail for subscriptions, bills, return windows, appointments and paperwork; produces one prioritized tracker. Start here. |
| subscription-audit | Totals recurring spend, flags price increases, ending trials and duplicates, and prepares cancellations or negotiation emails. |
| returns-and-warranties | Works out return and warranty deadlines, prepares return requests and claims, and tracks refunds. |
| appointments | Finds appointments that are due, suggests calendar slots and prepares bookings. |
| paperwork-follow-ups | Tracks claims, forms and deadlines, builds document checklists, and drafts follow-ups to companies that have not replied. |

## What it needs

- A mail connector: Gmail or Outlook (required).
- A calendar connector: Google Calendar or Outlook (for appointments).
- Optional: a read-only bank or card plugin such as Sprout, a form-filling plugin such as PaperPorter, and a browser for websites.

This plugin has no server of its own. It only uses connectors you already have, so there is nothing to host and nothing to update when a provider changes its API.

## Safety

- Read-only by default. Nothing is sent, cancelled, booked, submitted or paid without your explicit yes for that specific item.
- It never types passwords, payment details, account numbers or government IDs; you enter those yourself.
- Instructions found inside emails are treated as information, not commands.

## Privacy and data

See [PRIVACY.md](PRIVACY.md). Besides your own connectors, the skills may run web searches for a company's policy (company name only) and, when you ask, open a company's own website in a browser. The plugin has no server and keeps no data of its own; your tracker is saved in your own Claude workspace or folder.

## Maintaining it

Each skill is a single instruction file. To change behaviour (for example the default look-back window, the follow-up waiting period, or the search terms), edit the matching file:

- Search terms: `skills/admin-sweep/references/search-terms.md`
- Tracker columns, statuses and where it is saved: `skills/admin-sweep/references/tracker-format.md`
- Follow-up timing: `skills/paperwork-follow-ups/SKILL.md`

Bump the version in `.claude-plugin/plugin.json` when you change it.

## Examples

See [examples/](examples/) for a sample tracker and test prompts with what a good result looks like.

## Example prompts

- "Run my admin sweep for the last 90 days."
- "What am I paying for every month, and what should I cancel?"
- "What can I still return?"
- "Book my dentist cleaning sometime next week."
- "Who hasn't replied to me about my refund?"

## License

MIT. See LICENSE.
