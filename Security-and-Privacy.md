To report a vulnerability, follow [SECURITY.md](https://github.com/ahmershahdev/baithak/blob/main/SECURITY.md):
the repository's Security tab, or support@ahmershah.dev with "Security" in the subject. Never a
public issue.

## Access

- Every workspace-owned row has a `workspace` and is queried through a workspace-scoped manager.
- One permission check in `apps/core` decides who can read a channel. The REST API, WebSocket
  consumers, search and notifications all use it.
- A channel, message, file or issue the person can't see answers `404`, never `403`.
- An access test calls every workspace endpoint as an outsider.

## Accounts

- Argon2id passwords, session auth with CSRF, reCAPTCHA v3 with a v2 fallback, a honeypot.
- A lockout ladder for wrong passwords: 1 hour, 4 hours, a week, then a ban.
- Password reset by 6-digit code; handles checked against a blocklist with look-alike folding.
- CSP on the app and `no-store` on API responses.

## Files

- Type judged from the file's first bytes, not its name: PNG, JPEG, GIF, WebP, PDF, zip and UTF-8
  text, up to 25 MB. SVG is refused.
- Stored outside the web root, served only through signed links that last 12 hours and still
  check channel access.

## Webhooks

- GitHub deliveries are checked against `X-Hub-Signature-256` in constant time before anything
  is parsed. Each connection has its own secret.
- Incoming webhook URLs are secret; only their SHA-256 is stored. Rate limited.

## Audit

Every create, update and delete on workspace data, members and roles writes an audit log row.

## Privacy

- `/privacy` explains what is kept, cookies, reCAPTCHA (Google) and Resend, and retention.
- Account deletion is self-serve and confirmed with the password. Posts in shared workspaces stay
  with no author.
- Secrets come only from environment variables. Seed and test data are invented.
