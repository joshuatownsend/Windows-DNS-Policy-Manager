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
- [x] **Move `shadcn` to devDependencies (cuts a recurring class of CVE alerts)** (2026-12-22: done in #94, which removed `shadcn` from `package.json`)
  `dns-manager/package.json` lists `shadcn` under `dependencies`, so the scaffolding CLI's
  entire subtree lands in the **production** dependency graph: `express`, `hono`, `fast-uri`,
  `body-parser`, `@modelcontextprotocol/sdk`, `jose`, `cors`, `@ts-morph/common`.
  - Those packages are why `hono`/`fast-uri`/`body-parser` advisories keep appearing against a
    Next.js frontend that never serves HTTP itself — they are not runtime dependencies of the app.
  - `npm run build` (`next build`) does not invoke `shadcn`; it is only run ad hoc to add components.
  - Moving it to `devDependencies` should shrink the `output: "standalone"` bundle and stop most
    future transitive alerts at the source. Verify `next build` and `shadcn add` still work after.
