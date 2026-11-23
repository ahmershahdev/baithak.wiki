**What does "Baithak" mean?**
The room in a house where people sit together and talk.

**Is it ready to use?**
Not yet. It is pre-release (`v0.6.0`); `v1.0.0` comes with the launch at
`baithak.ahmershah.dev`.

**Why MySQL and not SQLite in tests?**
Search uses MySQL FULLTEXT and ordering relies on InnoDB row locks. Tests run on the real
database so they test the real behaviour.

**Why `404` instead of `403`?**
A `403` tells an outsider that a private channel or file exists. A `404` tells them nothing.

**Can a guest join channels?**
No. Guests use direct and group messages only.

**Can messages contain HTML?**
No. Formatting is parsed on the client into React elements; links only point to http or https.

**What happens to my messages if I delete my account?**
They stay in shared workspaces, shown as from "Deleted account". Workspaces with nobody else are
deleted with their files.

**How do I report a security problem?**
Privately, through [SECURITY.md](https://github.com/ahmershahdev/baithak/blob/main/SECURITY.md).

**How do I contribute?**
Read [CONTRIBUTING.md](https://github.com/ahmershahdev/baithak/blob/main/CONTRIBUTING.md), then
open or comment on an issue before larger changes.
