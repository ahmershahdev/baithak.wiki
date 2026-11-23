## Workspaces and members

- Roles: owner, admin, member and guest. Guests use direct and group messages only.
- Invitations by email, valid 7 days and single use.
- An audit log of every change to workspace data, members and roles.

## Channels and messages

- Public and private channels with topics, archive, join, leave and add. `#general` in every
  workspace.
- Live messages over WebSockets; edit and delete (the row stays, the text of a deleted message
  is removed).
- Threads one level deep with reply counts and "also send to channel".
- Direct messages (two people) and group conversations (three to nine).
- Mentions (`@handle`, `@channel`) with autocomplete, reactions, typing and online status.
- Unread counts and a "New" line that agree on every device.
- Discord-style formatting: bold, italic, underline, strike, spoilers, code, quotes, lists,
  headings and links, rendered as React elements so no user text becomes HTML.

## Files and search

- Uploads up to 25 MB, checked by content, with WebP previews for images.
- Full-text search over messages, file names and issues, filtered by channel, person and day,
  never showing what the person can't open.

## Issues

- Projects with keys, labels, assignees, priority and due dates; issue numbers without gaps.
- A board per project: drag a card, or use its status menu, to change status.
- Open an issue from any message; the message's thread becomes the issue's discussion, and
  changes are posted there as activity lines.

## Integrations

- GitHub webhooks per repository and channel, verified by signature, posting pull request and
  issue events.
- Incoming webhooks with a secret URL, 30 calls a minute each.
- A delivery log with retries in Celery.

## Notifications

- In-app notifications for mentions, direct messages and assigned issues.
- Email for mentions and direct messages still unread after 10 minutes, skipping quiet hours in
  your own time zone and people who are online.

## Accounts and privacy

- Email verification, password reset by 6-digit code, a lockout ladder for wrong passwords.
- A privacy page at `/privacy`.
- Self-serve account deletion; posts in shared workspaces stay as from "Deleted account".
- Light and dark themes following the system setting.
