# Contributing to Aelys Devs

These rules apply to every member, founder included.

## Workflow

Issue → branch → pull request → review → squash merge.

- Tasks live in GitHub Issues.
- Board: `Backlog`, `Ready`, `In progress`, `In review`, `Done`.
- One milestone per project week. Release `v1.0.0` when a project ships.

## Branches

- Branch from `main`: `feat/…`, `fix/…` or `docs/…`.
- Never push directly to `main`.

## Commits

[Conventional Commits](https://www.conventionalcommits.org/): `type(scope): summary`,
for example `feat(auth): add token refresh (#12)`.

## Review

- **One approval is required before merging into `main`.**
- Merge with "Squash and merge".
- Critique the work, not the person.

### Private repositories

Project repositories stay private until their release. Until then, `main` is not technically
protected: never push to it directly, and merge only after one approval.

## Code

- Everything in a repository is written in English: code, comments, commits, issues, docs.
- Never put secrets in code. Use environment variables and keep `.env.example` up to date.
  Revoke a leaked secret the same day.

## Labels

`type:feature`, `type:bug`, `type:docs`, `prio:P0`, `prio:P1`, `prio:P2`, `comms`.

## Definition of done

Merged, CI green, README says how to run it, demo recorded.

## Open source

> Draft, to be agreed Jan 4 to 10.

Team projects are public under the MIT license. They stay private for client work or when
hackathon rules require it. Check the whole history for secrets before going public.
