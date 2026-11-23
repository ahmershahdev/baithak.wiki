Start with [CONTRIBUTING.md](https://github.com/ahmershahdev/baithak/blob/main/CONTRIBUTING.md)
and [AGENTS.md](https://github.com/ahmershahdev/baithak/blob/main/AGENTS.md).

## Hard rules, in short

- `apps/core` is plain Python with no Django imports and 100% branch coverage.
- Hidden things are `404`, never `403`; new endpoints and events join the access test.
- Messages are saved before they are broadcast; clients catch up by sequence.
- No database queries per receiver inside a consumer; fan-out goes through the Redis layer.
- Edits and deletes keep the row.
- API changes regenerate `backend/openapi.yaml` and `frontend/src/api/schema.d.ts` in the same
  pull request.
- No new dependency without a reason; versions pinned exactly.
- Never SQLite, even in tests.
- No emojis in code, UI text or docs. Comments only where a reader would otherwise get it wrong.

## Branches and pull requests

- Branches: `feat/...`, `fix/...`, `docs/...`, `chore/...`.
- `main` takes pull requests only, squash-merged. Required checks: `backend`, `frontend`,
  CodeQL and SonarCloud.
- Commit messages: short, imperative, no prefixes.
- Each pull request belongs to a milestone and closes its issue when there is one.
- A changed decision updates `docs/` in the same pull request.

## Releases

`v0.x` pre-releases until launch, `v1.0.0` at launch. Tag the merge commit, then:

```sh
gh release create vX.Y.Z --verify-tag --generate-notes --prerelease
```

Drop `--prerelease` for `v1.0.0`.
