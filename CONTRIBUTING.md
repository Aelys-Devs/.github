# Contributing to Aelys Devs

These are the default rules for every Aelys Devs repository. **A project's own
`CONTRIBUTING.md` or specific rules override them.**

## Workflow

Issue → branch → pull request into `develop` → review → squash merge.

- Tasks live in GitHub Issues. Use the issue templates.
- Board: `Backlog`, `Ready`, `In progress`, `In review`, `Done`, `Cancelled`.
- One milestone per project week.

## Branches

- `develop` is the base branch: every work branch starts from it and merges back into it.
- `main` is the release branch: it only receives pull requests from `develop`.
- Name a branch after its issue: `<issue-number>-<short-title>`, for example `12-add-token-refresh`.
- Never push directly to `develop` or `main`.

The `.github` repository is the exception: it has no `develop`, pull requests target `main`.

## Releases

Open a pull request from `develop` to `main` and merge it with a merge commit, so the two
branches do not diverge. Tag the release (`v1.0.0` when the project first ships).

## Commits

[Conventional Commits](https://www.conventionalcommits.org/): `type(scope): summary`,
for example `feat(auth): add token refresh (#12)`.

## Review

- **One approval is required before merging into `develop` or `main`.**
- Work branches are merged with "Squash and merge".
- Critique the work, not the person.

### Private repositories

Project repositories stay private until their release. Until then, `develop` and `main`
are not technically protected: never push to them directly, and merge only after one approval.

## Code

- Everything in a repository is written in English: code, comments, commits, issues, docs.
- Never put secrets in code. Use environment variables and keep `.env.example` up to date.
  Revoke a leaked secret the same day.

## Labels

**Type:** `type:feature`, `type:bug`, `type:docs`, `type:refactor`, `type:perf`, `type:security`,
`type:test`, `type:ci`, `type:chore`, `type:research`, `type:design`, `type:epic`,
`type:release`, `comms`.

**Priority (MoSCoW):**

| Label | Meaning |
|---|---|
| `prio:must` | The release cannot ship without it |
| `prio:should` | Important, but the release can ship without it |
| `prio:could` | Nice to have if time allows |
| `prio:wont` | Not this time |

## README

Every main `README.md` of an Aelys Devs project carries the team's mark at the bottom:

```markdown
<p align="center">Made by <a href="https://github.com/Aelys-Devs">Aelys Devs</a></p>
```

## Definition of done

Merged, CI green, README says how to run it, demo recorded.

## Open source

> Draft, to be agreed Jan 4 to 10.

Team projects become public under the MIT license at release. They stay private for client work or when
hackathon rules require it. Check the whole history for secrets before going public.
