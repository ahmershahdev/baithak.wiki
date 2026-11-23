Full detail: [docs/architecture.md](https://github.com/ahmershahdev/baithak/blob/main/docs/architecture.md).

## Ordering

Each channel has two counters, both moved under the channel row lock:

- `seq`: a message's place in the channel. It never changes and drives unread counts.
- `event`: the last change to a message (send, edit, delete, reaction, new reply, preview).

`message (channel_id, seq)` is unique, so every client sees one order.

## Catching up

The web app keeps each open channel as `{messages, lastEvent, hasMore}`. A live event is applied
only if it is `lastEvent + 1`. A skipped number means the socket missed something, so the tab
asks for `?after_event=lastEvent` instead of guessing. After a reconnect (backoff from 1 s to
30 s with jitter) every open channel catches up the same way.

Sends carry a `client_id`; the message shows as "Sending" at once and a retry reuses the id, so
nothing is stored twice.

## The socket

One WebSocket per open workspace tab at `ws/workspaces/<slug>/`, authenticated by the session
cookie with an Origin check. A non-member is closed with 4404, a signed-out visitor with 4401.
The consumer joins one group per channel the person may read, plus their own group. When access
changes, every socket of that person works out its channels again.

Messages are only sent through the REST API, so they are saved before anyone hears them.

## Threads

A reply is a message with a parent, one level deep, numbered inside its thread. A reply kept in
its thread takes no channel `seq`; "also send to channel" gives it one. Every reply still takes
the channel's next `event`, so threads need no catch-up of their own.

## Presence and typing

- Online status is a Redis sorted set per workspace; each socket entry lapses 60 s after its last
  ping (the app pings every 25 s). Joins and leaves are batched per workspace for a second.
- Typing is not stored: at most one notice every 3 s, shown for 5 s.

## Load check

`python manage.py load_check --clients 500` (development only) opens 500 real sockets in one
channel and times delivery. Every message reached every client; numbers are in the
architecture doc.
