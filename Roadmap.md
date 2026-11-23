Live version: [docs/roadmap.md](https://github.com/ahmershahdev/baithak/blob/main/docs/roadmap.md)
and [docs/status.md](https://github.com/ahmershahdev/baithak/blob/main/docs/status.md).

| Milestone | State | Release |
|---|---|---|
| M1. Platform skeleton | Done | `v0.1.0` |
| M2. Channels and live messages | Done | `v0.2.0` |
| M3. Threads, direct messages and presence | Done | `v0.3.0` |
| M4. Files, search and notifications | Done | `v0.4.0` |
| M5. Issue tracker | Done | `v0.5.0` |
| M6. Integrations | Done | `v0.6.0` |
| M7. Docs and launch | In progress | `v1.0.0` at launch |

## Done in M7

Seed data, README with screenshots, privacy page, self-serve account deletion, contributor docs,
guests limited to direct and group messages, Discord-style formatting.

## Left before launch

1. Frontend redesign and architecture review.
2. Security hardening pass.
3. End-to-end tests with Playwright for the main flows, including two browsers in one channel.
4. Deploy at `baithak.ahmershah.dev` and tag `v1.0.0`. Hosting is not confirmed yet.

## Open questions

- A theme picker (light, dark, system) stored per person.
- Spacing, radius and type scale tokens.
- Whether HolidayOps working days feed quiet hours and issue due dates.
