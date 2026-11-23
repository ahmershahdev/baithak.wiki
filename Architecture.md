A summary. The full design, with the reason for each decision, is in
[docs/architecture.md](https://github.com/ahmershahdev/baithak/blob/main/docs/architecture.md).

## Parts

```
React web app  --REST-->  Django + DRF (ASGI)  -->  MySQL 8.4 (all workspaces, one schema)
      |                         |              -->  Redis (channel layer, presence, cache)
      +--WebSocket-->  Channels consumers  --group send-->  every open tab in the channel
                                |
                                v
                          Celery workers  -->  emails, previews, webhook deliveries, digests
```

The web app reads and writes through the REST API. The WebSocket carries live events (new,
edited and deleted messages, reactions, typing, presence); the client sends only pings and
typing notices over it. Long work runs in Celery, never inside a request or a consumer.

## Stack

| Part | Tools |
|---|---|
| API and real time | Python 3.12, Django 5.2, DRF, drf-spectacular, Django Channels |
| Jobs | Celery and Celery beat |
| Data | MySQL 8.4 (InnoDB, FULLTEXT), Redis |
| Web | React 19, TypeScript 6 (strict), Vite, Tailwind CSS 4, TanStack Query, React Router |
| Quality | pytest, pytest-asyncio, factory_boy, Vitest, Playwright, Ruff, mypy, ESLint, Prettier |
| CI | GitHub Actions, CodeQL, SonarCloud, Dependabot |
| Run | Docker Compose |

## Backend apps

| App | Owns |
|---|---|
| `accounts` | users, sign-in, email verification, profile, notification settings |
| `workspaces` | workspaces, members, roles, invitations, audit log |
| `chat` | channels, members, messages, threads, reactions, read markers, consumers |
| `files` | uploads, previews, signed links |
| `search` | FULLTEXT queries, filtered by access |
| `issues` | projects, issues, labels, boards, links to threads |
| `integrations` | GitHub and incoming webhooks, delivery log |
| `notifications` | in-app and email notifications, quiet hours |
| `core` | pure Python: permissions, mentions, unread counting, ordering (100% branch coverage) |

## Layout

```
backend/config/   settings/{base,dev,test,prod}.py, urls, asgi, routing, celery
backend/apps/     the apps above
backend/tests/    mirrors apps/
frontend/         React app
docs/             roadmap, architecture, design, status
```

## Sending a message

1. The REST call checks access through `apps/core`, then in one transaction locks the channel
   row, takes the next `seq` and saves the message and its mentions.
2. After the commit, the message goes to the channel's Channels group and every connected
   member's socket forwards it.
3. A client that sees a gap, or reconnects, asks the API for what it missed. The socket speeds
   things up; the database is the truth.
4. Notifications are made in Celery; email waits to see whether the person reads it first.

See [[Real-Time Design]] for ordering and catch-up.
