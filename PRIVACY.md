# Privacy

Life Admin is a set of instructions (skills) for Claude. It has no server, database or account of its own, and its author receives no data from it.

## What it reads

- Email and calendar items, through mail and calendar connectors you have already connected (for example Gmail or Outlook). It reads them only inside your Claude session to build your tracker.
- Optional: data from other plugins or connectors you choose to enable, such as a read-only bank plugin or a form-filling plugin.

## What it writes

- One tracker, "Life Admin Tracker", saved where you keep it: a spreadsheet in your own Claude workspace, or a file in a folder you choose.
- Email drafts in your own mailbox, and calendar events, only after you approve each one.

## Where data goes besides your connectors

- **Web searches:** to look up a company's return, cancellation or warranty policy, Claude may search the web using the company's name. Your personal details are not included.
- **Company websites:** when you ask, Claude may open a retailer's or provider's own website in a browser to show you the cancellation or return steps. Anything you submit there is entered or approved by you.

## Retention

The plugin keeps no data of its own. Your tracker stays in your workspace or folder until you delete it. What Claude keeps from your conversations is governed by your Claude account settings and Anthropic's privacy policy, and what your mail and calendar providers keep is governed by theirs.

## Contact

Open an issue at https://github.com/ashokkari/life-admin/issues.
