# AGENTS.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

A browser-based GUI for managing Windows DNS Server policies. The frontend is a Next.js + TypeScript + shadcn/ui app (`dns-manager/`). The backend is a PowerShell HTTP bridge (`server/bridge.ps1`) that wraps DNS Server cmdlets as REST endpoints, bound to `127.0.0.1:8650`.

**Port note**: Default bridge port is 8650. Default frontend dev port is 10010. Windows Hyper-V/Docker dynamically reserves port ranges via `netsh int ipv4 show excludedportrange` that often include 8545-8644. If the bridge fails to bind, check excluded ranges and use `-Port` to specify an open one.

## Running the Application

```powershell
# Launch bridge + frontend + open browser (recommended)
powershell -ExecutionPolicy Bypass -File Start-DNSPolicyManager.ps1

# Or manually:
# Terminal 1: bridge
powershell -ExecutionPolicy Bypass -File server/bridge.ps1
# Terminal 2: frontend
cd dns-manager && npm run dev
```

The app works in two modes: **offline** (frontend only — generates PowerShell commands) or **live** (bridge running — can execute commands on DNS servers).

## Architecture

### Frontend (`dns-manager/`)

Next.js App Router with TypeScript, Tailwind CSS v4, and shadcn/ui components.

- **Routing**: File-based via `src/app/{tab}/page.tsx`. 12 tab routes: server, objects, zones, policies, create, blocklists, wizards, dnssec, doh, resolvers, backup, powershell.
- **State**: Zustand store (`src/lib/store.ts`) with `persist` middleware for server registry in localStorage. All state is typed.
- **API client**: `src/lib/api.ts` — single typed fetch wrapper with shared query-string builder. Calls go to the app's own `/api/*`, served by the route handler `src/app/api/[...path]/route.ts`. That handler checks Host/Origin/`Sec-Fetch-Site` (`src/lib/bridge-proxy.ts`), adds the bridge bearer token server-side, and forwards to the bridge. The browser never talks to the bridge or sees the token.
- **Types**: `src/lib/types.ts` — shared interfaces for Server, Zone, DnsRecord, Policy, WizardState, etc.
- **Wizards**: `src/wizards/scenarios.ts` (definitions) + `src/wizards/command-generator.ts` (PowerShell generation) + `src/app/wizards/page.tsx` (React UI). 8 scenarios covering all 10 Microsoft DNS Policy use cases.
- **Components**: shadcn/ui primitives in `src/components/ui/`. App shell components (header, tabs, bridge status) in `src/components/`.
- **Design**: "Operations Console" aesthetic — Oxanium display font, Manrope body, navy-charcoal palette, engineering dot grid background, beacon status indicators.

### PowerShell Bridge (`server/bridge.ps1`)

`System.Net.HttpListener` with regex-based routing in `Route-Request`. Each endpoint gets a dedicated `Handle-*` function. New routes go in the `switch -Regex` block — **order matters** because more specific patterns (e.g., `/api/policies/{name}/state`) must appear before catch-all patterns (e.g., `/api/policies/(.+)`).

All DNS cmdlet calls use **splatted parameters** (`@splatParams`) to prevent command injection. Credentials are resolved through `Resolve-ServerCredential` which supports three modes: `currentUser` (Kerberos/NTLM), `savedCredential` (DPAPI-encrypted files), and `session` (in-memory).

## Key Conventions

- **React components**: Each page is a `"use client"` component. Use shadcn/ui primitives. Use `import { toast } from "sonner"` for notifications.
- **Store access**: `import { useStore } from "@/lib/store"` with selectors. For non-React contexts: `useStore.getState()`.
- **API calls**: `import { api } from "@/lib/api"`. All methods return `Promise<ApiResponse>` with `{ success, error?, bridgeDown?, ...data }`.
- **Server params helper**: Most API calls need `server`, `serverId`, `credentialMode` from the active server. Use `useStore.getState().getActiveServer()`.
- **Bridge handlers**: Follow the pattern of resolving credentials via `Resolve-ServerCredential`, building `$splatParams`, calling the DNS cmdlet, and returning JSON via `Send-Response`.
- **Bridge auth**: every bridge route except `/api/health` requires `Authorization: Bearer <token>`. The token comes from `-Token`, `DNS_BRIDGE_TOKEN`, or is generated per start, and is written to `%LOCALAPPDATA%\DNSPolicyManager\bridge.token`. The bridge sends no CORS headers, and non-loopback binds need `-AllowRemote`.
- **Credentials**: saved and session credentials are bound to the hostname they were stored for (`Resolve-StoredCredential`); store calls must send `hostname`.
- **Runspace function injection**: request handlers run in a runspace pool that only receives functions whose names match the prefix regex near the end of `bridge.ps1` (`Route-|Handle-|Send-|Read-|Resolve-|ConvertTo-|Write-|Test-|Assert-|Format-|...`). Name new helpers to match, or add them to the list.

## Tabs and Features

The UI has 12 tabs: Server, DNS Objects, Zones, Policies, Create Policy, Blocklists, Wizards, DNSSEC, DNS over HTTPS, Resolvers, Backup & Import, PowerShell. The root `/` redirects to `/server`.

### Slide-over Panels

Two slide-over panels are accessible from the header on any tab:
- **DNS Lookup** (Lookup button) — live nslookup/dig queries with tool-specific options, custom nameserver targeting, console output. Component: `src/components/dns-lookup-panel.tsx`. Bridge endpoint: `POST /api/utilities/dns-lookup`.
- **Help** (? button) — context-sensitive help docs. Component: `src/components/help-panel.tsx`.

<!-- planning-rules:v3 start -->
## Planning files: TODO.md and MANUAL_STEPS.md

TODO.md is outstanding work. MANUAL_STEPS.md is only for steps that truly need me.

These are working checklists that you maintain. They are not logs. You have
standing permission to add, check off, reword, merge and archive items without
asking. Git and the archive files keep the history.

### Is it really a manual step?
Before you log a step for me, try to do it yourself with a script, a CLI, an API
or MCP tool, or browser control. "I didn't try" is not a reason to log it.

- Log it only when it needs my sign-in, a secret, a payment, a physical action,
  a decision that is mine, or access you don't have.
- If all you need is my approval, ask me in the session. Log it only if I am not
  there to answer.
- Add a `Why manual:` line under the step saying what you tried or what stopped you.
- Apply the same test to older steps you come across, and do the ones you can.
- This does not widen what you may do. Production changes, spending, deleting
  data and messaging people still need my go-ahead. Never work around a
  permission prompt or a security control.

### While you work
1. When work finishes an item, check it off and archive it in the same session.
   Never leave a box for me to tick for work you did or can verify.
2. When you change an approach, a setting or a dependency, search both files for
   items it affects. Correct the ones that changed. Archive the ones no longer
   needed.
3. Before planning, read the open items. Suggest any that fit the current work.
4. If I give you a TODO, or you find follow-up work worth doing later, add it.
   Update an existing item rather than adding a near duplicate.

### What counts as done
- You did it, I told you it is done, or you can see it in the code, a merged PR,
  command output or a read-only check of the service.
- If you can't verify it, leave it open and list it in your summary so I can
  answer once. Do not guess, and do not skip it silently.

### Archiving
- TODO: move the item to TODO.archive.md as soon as it is done or obsolete, as
  `- [x] item (YYYY-MM-DD: what finished it, or why it is obsolete)`.
- Manual steps: when an entry has no open steps left, move the whole entry to
  MANUAL_STEPS.archive.md with `> archived YYYY-MM-DD: why` under its header.
  If only some steps are obsolete, check them off with a short note.
- Archives never contain an open `- [ ]` box. Never delete an item outright.

### Format
- Every item is `- [ ]` or `- [x]`. Details go on indented lines beneath it.
- TODO.md may group items under headings.
- Each manual steps entry looks like this and ends with `---`:

```
## YYYY-MM-DD HH:MM | feature-slug | Plain title

- [ ] Step, with exact commands, environment names and links
  Why manual: what you tried, or what stopped you

---
```

### Worktrees
In a git worktree on my machine, edit these files (and INSIGHTS.md) in the main
checkout. It is the parent of the folder printed by
`git rev-parse --path-format=absolute --git-common-dir`. In a cloud session or a
separate clone, edit the copy you have and commit it with your work.

After changing these files, tell me in one or two sentences what you added,
checked off, corrected or archived.
<!-- planning-rules:v3 end -->

## Changelog Discipline

Update `CHANGELOG.md` for any change that affects:

- UI behavior
- Application process or logic
- Validation outcomes
- API behavior or schema
- Authentication/session behavior

Use Keep a Changelog categories under `[Unreleased]`.

Pure refactors and test-only changes do not require entries.
