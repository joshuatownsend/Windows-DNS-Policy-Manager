# TODO archive

Finished and obsolete items moved out of TODO.md.

- [x] ~~**Drop the `sharp` override**~~ — done 2026-10-17: `next` 16.3.8 declares `sharp ^0.35.4`
  itself, so the override was removed. (It had also gone stale: the `>=0.35.0` floor left the
  lockfile on vulnerable 0.35.3.)
- [x] ~~**Close or ignore Dependabot PRs #87 and #86**~~ — done 2026-10-17: both closed, and
  `.github/dependabot.yml` ignores `typescript` and `eslint` majors for `/dns-manager`.
  **Remove those two ignore rules** when the TS 7 / ESLint 10 blockers above clear, or the
  upgrades will never be proposed.
- [x] ~~**Group Dependabot security updates**~~ — done 2026-10-17: each npm directory has a
  `security` group with `applies-to: security-updates`, so fixes arrive as one PR per directory.
- [x] ~~**Align `@types/node`**~~ (archived 2026-12-22: already done) — both workspaces are on `^24` (Active LTS line), pinned
  alongside CI, Dockerfile, `.nvmrc`, and `engines`. Dependabot now ignores `@types/node` majors.
- [x] The Dockerfile is never exercised by PR CI (2026-10-24: done)
  Done 2026-10-24 (#140/#144 hardening): `build.yml` has a `docker` job that builds the image and
  smoke-tests it on every PR, and the runner user is now in the `nodejs` group.
