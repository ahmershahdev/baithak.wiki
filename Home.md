Baithak (the room where people sit together and talk) is real-time team chat with a small issue
tracker built in. A workspace has channels, threads and direct messages that update live, and
every issue can start from a message and keep its discussion in a thread. GitHub pull request and
issue events arrive in the channel that follows the repository.

**Status:** pre-release `v0.6.0`. Milestones M1 to M6 are done; M7 (docs and launch) is in
progress. Launch target: `baithak.ahmershah.dev`.

## Pages

| Page | What is in it |
|---|---|
| [[Getting Started]] | Run the stack locally, seed demo data, run the checks |
| [[Features]] | What a workspace can do today |
| [[Architecture]] | The parts, the apps and how a message travels |
| [[Real-Time Design]] | Ordering, catch-up after a reconnect, presence and typing |
| [[Security and Privacy]] | Access rules, uploads, webhooks, accounts, reporting a problem |
| [[Development Workflow]] | Hard rules, branches, pull requests, releases |
| [[Roadmap]] | Milestones and what is left before `v1.0.0` |
| [[FAQ]] | Short answers to common questions |

## Source of truth

The wiki is a guide. The repository docs decide, and change in the same pull request as the code:

- [docs/architecture.md](https://github.com/ahmershahdev/baithak/blob/main/docs/architecture.md): every design decision
- [docs/design.md](https://github.com/ahmershahdev/baithak/blob/main/docs/design.md): colors, themes, type
- [docs/roadmap.md](https://github.com/ahmershahdev/baithak/blob/main/docs/roadmap.md) and [docs/status.md](https://github.com/ahmershahdev/baithak/blob/main/docs/status.md)
- [AGENTS.md](https://github.com/ahmershahdev/baithak/blob/main/AGENTS.md): code rules

Made by [Syed Ahmer Shah](https://ahmershah.dev). [MIT license](https://github.com/ahmershahdev/baithak/blob/main/LICENSE).
