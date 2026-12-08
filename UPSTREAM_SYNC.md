# Upstream Sync Guide

Lash is a fork of [anomalyco/opencode](https://github.com/anomalyco/opencode). This document describes how to merge upstream changes into the `lash` branch.

## Overview

- **Upstream remote**: `upstream` → `https://github.com/anomalyco/opencode.git`
- **Target branch**: `lash` — **`lash` is the GitHub default and the working branch. Sync PRs, fixes, and releases target `lash`, never `dev`.** (`release-lash.ts` only force-releases on `lash`.) 2026-09-04: syncs through PR #43 had drifted onto `dev`; `dev` was merged back into `lash` at `aa19cdfb11` and `dev` is no longer a working branch.
- **Merge source**: `upstream/v1`. **NOT `upstream/dev`.** See "Upstream split its lines" below before you merge anything.

## Upstream split its lines (2026-10-10). READ THIS FIRST

On 2026-10-10 upstream merged `5caf1f9f6f chore: promote v2 to dev`. `upstream/dev` is now OpenCode 2, and that merge **deleted `packages/opencode`** (commit `44b6938b2a`, 700 files, 328k deletions). Every lash customization lives in `packages/opencode`, so merging `upstream/dev` is no longer a weekly sync. It is re-porting the fork onto a new architecture.

| | `upstream/dev` (OpenCode 2) | `upstream/v1` (maintenance) |
|---|---|---|
| commits since the 2026-10-05 merge base | 4735 | 53 |
| conflicted files | 181 | 24 |
| has `packages/opencode` | no | yes |

Both branch from `907b3bc518`, the upstream commit the 2026-10-05 sync landed on. **Weekly syncs merge `upstream/v1`** until the fork-direction decision lands. Upstream treats v1 as terminal (they shipped `upgrade --major` for moving to OpenCode 2, and pinned v1 updates to 1.x via npm discovery), so this is a holding pattern, not the end state.

Decision owner: **LAC-4864** (stay on v1 / port lash to OpenCode 2 / hard-fork). Do not let a weekly run attempt the v2 port by accident.

## Quick Sync (recurring)

```bash
# 1. Fetch upstream
git fetch upstream

# 2. Merge (no fast-forward, no auto-commit so conflicts can be resolved)
#    Source is upstream/v1, not upstream/dev. See "Upstream split its lines" above.
git merge upstream/v1 --no-commit --no-ff

# 3. Resolve conflicts (see "Conflict Playbook" below)
# ... fix files ...

# 4. Regenerate lockfile
bun install

# 5. Stage and commit
git add -A
git commit -m "merge: bring upstream v1 into lash"
```

## Conflict Playbook

Every upstream merge tends to produce the same categories of conflicts. This section documents how to resolve each.

---

### 1. Package version conflicts (`packages/*/package.json`, `sdks/vscode/package.json`)

**Pattern**: `version` field differs between lash (`1.7.x`) and upstream (`1.x.x`).

**Resolution**: Keep **lash's version** (`1.7.x`). All packages are versioned together.

```bash
# Automated fix — keep lash version:
for f in packages/*/package.json sdks/vscode/package.json; do
  python3 -c "
import re, sys
content = open('$f').read()
content = re.sub(
  r'<<<<<<< HEAD\n  \"version\": \"(1\.7\.[^\"]+)\",\n.*?>>>>>>> upstream/\w+\n',
  r'  \"version\": \"\1\",\n',
  content, flags=re.DOTALL
)
open('$f', 'w').write(content)
"
done
```

---

### 2. Root `package.json` — patchedDependencies

**Pattern**: Upstream replaces the `patchedDependencies` entries; lash adds a `funding` block.

**Resolution**: Take **upstream's patches** + keep lash's **`funding` block**.

---

### 3. `packages/extensions/zed/extension.toml`

**Pattern**: Version + archive URLs differ.

**Resolution**: Keep **lash's version** (the archive URLs point to anomalyco/opencode — update them to `lacymorrow/lash` when publishing to Zed marketplace).

---

### 4. `packages/sdk/js/src/v2/gen/types.gen.ts`

**Pattern**: Upstream reorganizes generated types; lash adds `EventCwdUpdated`.

**Resolution**:
1. Take the upstream's large block that reorganizes types (keep nothing from our HEAD section except `EventCwdUpdated`)
2. Add `EventCwdUpdated` to the `Event` union type after `EventPermissionReplied`

```typescript
// Keep this type definition:
export type EventCwdUpdated = {
  type: "cwd.updated"
  properties: {
    cwd: string
  }
}

// In the Event union, add:
  | EventCwdUpdated
```

---

### 5. `packages/opencode/src/server/server.ts`

**Pattern**: Upstream reorganizes imports.

**Resolution**: Take **upstream's empty section** (upstream moved imports to other files). Our old `getCwd, CwdEvent` import here was stale and unused.

---

### 6. `packages/opencode/src/tool/bash.ts`

**Pattern**: The `cwd` variable in `execute()`.

**Resolution**: Combine both — use `getCwd()` and `resolvePath()` together:

```typescript
// WRONG (upstream only):
const cwd = params.workdir ? await resolvePath(params.workdir, Instance.directory, shell) : Instance.directory

// WRONG (lash only):
const cwd = params.workdir || getCwd()

// CORRECT (combined):
const cwd = params.workdir ? await resolvePath(params.workdir, getCwd(), shell) : getCwd()
```

---

### 7. `packages/opencode/src/session/prompt.ts` (MAJOR)

Upstream completely rewrites this file using Effect patterns (1907 lines vs the old ~2500 line async/await version).

**Resolution**: Take **upstream's entire version** (`git checkout --theirs`), then apply lash changes:

```bash
git checkout --theirs packages/opencode/src/session/prompt.ts
```

Then manually add:

**a) Import (after `import { Shell } from "@/shell/shell"`):**
```typescript
import { getCwd, setCwd, detectNaturalLanguage } from "@shell-mode"
```

**b) Replace `ctx.directory` with `getCwd()` in all path objects:**
```python
python3 -c "
content = open('packages/opencode/src/session/prompt.ts').read()
content = content.replace('path: { cwd: ctx.directory, root: ctx.worktree }', 'path: { cwd: getCwd(), root: ctx.worktree }')
open('packages/opencode/src/session/prompt.ts', 'w').write(content)
"
```

**c) In the bash execution function, change `const cwd = ctx.directory` to `const cwd = getCwd()`**

**d) Replace the simple bash invocations with sentinel-wrapped versions** that output the new cwd after each command, then parse and call `setCwd(newCwd)` in the `finish` Effect.

**e) Add `detectNaturalLanguage()` call in the finish Effect** after parsing the sentinel.

See commit `e95356aec` for the full diff of these changes.

---

### 8. `packages/opencode/src/cli/cmd/tui/app.tsx`

**Pattern**: Upstream adds `createCliRenderer`, `TuiPluginRuntime`, plugin system.

**Resolution**:
1. Take **both** imports (lash's `ExecutionModeProvider, WorkingDirProvider` AND upstream's `createTuiApi, TuiPluginRuntime`)
2. Take **upstream's render tree** but add our providers around `<App />`:

```tsx
<PromptRefProvider>
  <ExecutionModeProvider>    {/* lash addition */}
    <WorkingDirProvider>     {/* lash addition */}
      <App onSnapshot={input.onSnapshot} />
    </WorkingDirProvider>
  </ExecutionModeProvider>
</PromptRefProvider>
```

---

### 9. `packages/opencode/src/cli/cmd/tui/routes/home.tsx`

**Pattern**: Upstream adds `TuiPluginRuntime.Slot` wrappers for extensibility.

**Resolution**: Take **upstream's structure** (with plugin slots and `placeholders` prop) and add `showWorkingDirectory={false}` to the Prompt in the `home_prompt` slot.

---

### 10. `packages/opencode/src/cli/cmd/tui/component/prompt/index.tsx` (MAJOR)

**Resolution**: Take **upstream's version** (`git checkout --theirs`), then add:

1. `RGBA` to opentui/core imports
2. `DialogExecutionMode` import
3. `@tui-integration` imports (`useExecutionMode`, `handleModeToggleKey`, `determineRouting`, shell completion hooks)
4. `ExecutionMode` from `@shell-mode`
5. `showWorkingDirectory?: boolean` prop
6. `completionCycle: CompletionCycleState | null` in store type + init
7. `executionMode = useExecutionMode()` context in function body
8. `shortenedWorkingDir` computed memo
9. `modePrefixColor` computed memo
10. `determineRouting()` in submit function (replaces `store.mode === "shell"` check)
11. `handleModeToggleKey()` in `onKeyDown` handler
12. `DialogExecutionMode` in command registry
13. Working directory display in footer fallback
14. Mode toggle hint in footer hints area

**Double left border** — upstream only has a single border. Add the execution mode inner border using a **row layout** (not nested borders — see below):

```tsx
<box border={["left"]} borderColor={borderHighlight()} customBorderChars={{...SplitBorder.customBorderChars, bottomLeft: "╹"}}>
  <box flexDirection="row">
    <box
      width={1}
      alignSelf="stretch"
      border={["left"]}
      borderColor={modePrefixColor()}
      customBorderChars={{ ...SplitBorder.customBorderChars }}
    />
    <box paddingLeft={2} paddingRight={2} paddingTop={1} flexShrink={0} backgroundColor={theme.backgroundElement} flexGrow={1}>
      {/* textarea + footer */}
    </box>
  </box>
</box>
```

> **Why row layout?** Nesting `border={["left"]}` boxes causes the inner border to appear 1–2 rows shorter than the outer because Yoga sizes each box independently. Using `width={1}` + `alignSelf="stretch"` in a row container guarantees both bars span identical rows.

---

### 12. `packages/opencode/src/config/keybinds.ts`

**Pattern**: Upstream may reassign `agent_cycle` to `tab`. Lash remaps Tab to shell autocomplete.

**Resolution**: Ensure `agent_cycle` is on `shift+tab`, NOT `tab`:

```typescript
agent_cycle: keybind("shift+tab", "Next agent"),
agent_cycle_reverse: keybind("none", "Previous agent"),
```

Tab is handled in `onKeyDown` in `prompt/index.tsx` via `handleShellTabCompletion()`.

---

### 13. `bun.lock`

**Resolution**: Do NOT run `bun install` while the lockfile still contains conflict markers — bun silently re-resolves every `^`-ranged dependency, floating packages far past what either side pinned. (2026-07-20: this floated `storybook-solidjs-vite` 10.1.1 → 10.6.0, whose new Solid-version detection broke the storybook CI build and OOM'd local builds.)

Instead, restore a clean base lockfile first, then install:
```bash
git checkout upstream/v1 -- bun.lock   # upstream base (or HEAD -- bun.lock if ours is closer)
bun install                            # only resolves the actual package.json deltas
git add bun.lock
```

Then verify nothing unexpected floated. Diff against the base you restored from, and drop the filters. A clean result is version lines only, with zero third-party package entries:
```bash
git diff upstream/v1 -- bun.lock | grep -E '^[+-]' | grep -vE '^(\+\+\+|---)' | sort | uniq -c | sort -rn
```

---

## Post-Merge QA Checklist

Run through this visually after every merge commit, before closing the sync issue.

### Prompt border
- [ ] Two left border bars visible: outer bar = agent color, inner bar = execution mode color
- [ ] Both bars are the **same height** — no gap at top or bottom of the inner bar
- [ ] Outer bar shows a `╹` connector at the bottom join

### Keybinds
- [ ] **Tab** → triggers shell autocomplete (shows completions or cycles them)
- [ ] **Shift+Tab** → cycles agents (Build → Plan → …)
- [ ] **Ctrl+Space** → cycles execution modes (agent → shell → auto)
- [ ] **Enter** → submits prompt; **Shift+Enter** → inserts newline

### Execution mode indicator
- [ ] Footer shows mode name in execution mode color (e.g. `ctrl+space agent`)
- [ ] Switching modes updates both the inner border color and the footer label

### Shell mode
- [ ] Typing `!` at start of prompt switches to shell mode (blue border)
- [ ] Pressing Escape from shell mode returns to normal mode
- [ ] Running a command in shell mode updates the working directory in the footer

### Working directory
- [ ] Footer left side shows shortened cwd (e.g. `~/repo/lash`)
- [ ] Running `cd <dir>` in shell mode updates the displayed cwd

### Typecheck
```bash
cd packages/opencode && bun run typecheck
```
Zero errors required before closing the sync issue.

---

## What Lash Preserves (invariants)

These features must always be preserved through upstream merges:

| Feature | Files | Purpose |
|---------|-------|---------|
| `getCwd()` / `setCwd()` | `plugin/shell-mode/cwd.ts` | Shell cwd tracking |
| `detectNaturalLanguage()` | `plugin/shell-mode/natural-language.ts` | NL detection |
| `ExecutionMode` (shell/agent/auto) | `plugin/shell-mode/mode.ts` | Mode switching |
| `ExecutionModeProvider` | `plugin/tui-integration/execution-mode-provider.tsx` | TUI context |
| `WorkingDirProvider` | `plugin/tui-integration/working-dir-provider.tsx` | TUI cwd display |
| `handleModeToggleKey()` | `plugin/tui-integration/hooks.ts` | ctrl+space handler |
| `determineRouting()` | `plugin/tui-integration/hooks.ts` | Shell vs agent routing |
| `cwd sentinel` in bash | `src/session/prompt.ts` | Cwd tracking after cd |
| ctrl+space mode toggle | `packages/tui/src/component/prompt/index.tsx` (`prompt.mode.toggle` binding) | replaced `mode_toggle` keybind after 2026-07-07 TUI move |
| `agent_cycle` keybind | `packages/tui/src/config/keybind.ts` | shift+tab (NOT tab) |
| Double left border | `packages/tui/src/component/prompt/index.tsx` | Row layout, not nested |
| `EventCwdUpdated` | `sdk/js/src/v2/gen/types.gen.ts` | SDK type for cwd event |
| cwd in `path.*` field | `src/session/prompt.ts` | Shows cwd in messages |

## Automating the Sync (future)

To automate weekly syncs, add a GitHub Action:

```yaml
# .github/workflows/upstream-sync.yml
name: Upstream Sync
on:
  schedule:
    - cron: '0 6 * * 1'  # Every Monday 6am UTC
  workflow_dispatch:

jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
          fetch-depth: 0
      - run: git remote add upstream https://github.com/anomalyco/opencode.git
      - run: git fetch upstream
      - run: git config user.email "lacy@example.com"
      - run: git config user.name "Lacy Bot"
      - run: |
          git merge upstream/dev --no-commit --no-ff || true
          # Check if there are conflicts
          if git diff --name-only --diff-filter=U | grep -q .; then
            echo "CONFLICTS=true" >> $GITHUB_ENV
          fi
      - name: Open PR if merge succeeds
        if: env.CONFLICTS != 'true'
        run: |
          git commit -m "chore: merge upstream dev"
          git push origin HEAD:upstream-sync-$(date +%Y%m%d)
          gh pr create --title "Upstream sync $(date +%Y-%m-%d)" ...
```

For conflict-free or simple merges, this can be fully automated. Conflicted merges (like `prompt.ts` refactors) require manual resolution — create a PR instead and resolve manually.

## Sync History

| Date | Upstream commits merged | Conflicts | Notes |
|------|------------------------|-----------|-------|
| 2026-04-02 | 673 (cf7ca9b2f → 92e820fdc) | 28 files | Major Effect rewrite of prompt.ts |
| 2026-04-28 | (QA only — no new merge) | — | LAC-163: found 3 regressions post-merge: missing double border, wrong Tab keybind, border height mismatch. Fixed in commits bde00fa30, 85faf49fc, 9d7ac27c1. Added this QA checklist. |
| 2026-06-26 | 629 (catch-up) | — | PR #31 merged. |
| 2026-06-30 | 68 | escalated → LAC-2496 | PR #32 opened; later superseded by PR #39. |
| 2026-07-07 | 195 (→ v1.17.15) | prompt/index.tsx re-architecture | LAC-2556: merge completed on-branch; run died in API outage before PR. mode_toggle/handleModeToggleKey replaced by direct ctrl+space `prompt.mode.toggle` binding; TUI moved to `packages/tui/`. |
| 2026-07-13 | 90 (→ v1.17.18) | 15 version bumps, TEAM_MEMBERS, 1 hunk in prompt/index.tsx | LAC-2739: consolidated PR #39 (06-30 + 07-07 + 07-13). Kept lash `shortenedWorkingDir` footer over upstream's session-directory display. Typecheck 30/30. |
| 2026-07-20 | 153 (→ v1.18.3) | 15 version bumps, bun.lock | LAC-2865: merged into PR #39 branch (dev still awaiting PR #39 merge). Also merged origin/dev (PR #40 Windows deflake). No complex conflicts; invariants verified. |
| 2026-07-27 | 167 (→ v1.18.7) | 15 version bumps, bun.lock | LAC-3102: built on LAC-2739 branch (PR #39 still open). Version conflicts auto-resolved (kept lash 1.7.x). Typecheck gate: 0 errors. No changes to prompt.ts/keybinds.ts/types.gen.ts. agent_cycle=shift+tab verified. |
| 2026-08-04 | 132 (→ v1.18.13) | 15 version bumps, bun.lock | LAC-3206: continued on LAC-3102 branch (PR #42), which fully contains PR #39 → #39 superseded/closable. All conflicts standard (kept lash 1.7.13; bun.lock regenerated). Flagged complex files (prompt.ts/app.tsx/prompt/index.tsx/types.gen.ts/keybinds.ts) auto-merged clean — no escalation. agent_cycle=shift+tab verified. **Backlog risk: sync PRs (#39→#42) have not landed on dev since 07-13; escalate merge decision.** |
| 2026-08-10 | 59 (→ v1.18.16) | 15 version bumps, bun.lock | LAC-3264: continued on LAC-3102 branch (PR #42, still open). Standard conflicts only (kept lash 1.7.13; bun.lock regenerated from clean base — delta was internal versions + upstream's new @ai-sdk/openai-compatible@2.0.41 patch entry). Complex files: prompt.ts got 1 upstream fix hunk (orphan detection via parentID), prompt/index.tsx got cursor-style config (#32295); keybind.ts/app.tsx/types.gen.ts untouched. All invariants verified; agent_cycle=shift+tab. Typecheck 30/30. **Backlog risk persists: PR #42 unmerged since 07-13 lineage.** |
| 2026-09-04 | (audit — no new upstream merge) | — | Merged PR #41 + PR #43 into `dev`, then `dev` → `lash` (`aa19cdfb11`, clean). Added `lash` to test/typecheck/nix-eval workflow branch filters. Routine repointed to target `lash`. Open: LAC-3268 visual QA, LAC-2396 release 1.7.14, LAC-3732 cwd-footer defect. |
| 2026-08-17 | 62 (→ v1.18.18) | version bumps, bun.lock, beta.yml | LAC-3333: fresh branch from dev (PR #42 merged 2026-08-10). Standard conflicts only (kept lash 1.7.13; bun.lock regenerated from upstream base). Complex files: all 5 (prompt.ts/app.tsx/prompt/index.tsx/types.gen.ts/keybinds.ts) auto-merged clean — no escalation. EventCwdUpdated in types.gen.ts ✓, agent_cycle=shift+tab ✓, getCwd() in prompt.ts ✓. Typecheck 30/30. PR #43. |
| 2026-08-24 | 113 (→ v1.18.21) | 15 version bumps, bun.lock | LAC-3413: continued on LAC-3333 branch (PR #43 still open). Standard conflicts only (kept lash 1.7.13; bun.lock regenerated from upstream base). **Gotcha caught: `git checkout --ours` on packages/opencode/package.json dropped upstream's @ai-sdk/amazon-bedrock 4.0.158 + google-vertex 4.0.181 pin bumps — re-applied manually. When verifying version-only conflicts, diff merge-base→upstream per file; files reverted to ours vanish from `git diff --cached`.** Complex files: prompt.ts got 1 fix hunk (continue unknown finish responses #43892), types.gen.ts 2 lines (upgrade endpoint #44686) — both auto-merged clean, no escalation. agent_cycle=shift+tab ✓, EventCwdUpdated ✓, getCwd() ✓. Typecheck 30/30. |
| 2026-09-21 | 47 (→ v1.18.31) | 18 version bumps, bun.lock | LAC-3962: continued on LAC-3879 branch (PR #46 still open). Merged origin/lash first (v1.7.14 release + install fix). Standard conflicts only — version-line hunks resolved in-place keeping lash 1.7.14 (no `checkout --ours`). bun.lock regenerated from upstream base; float check clean. @ai-sdk/togetherai 2.0.41→2.0.68 auto-merged, verified kept. Complex files (prompt.ts/app.tsx/prompt/index.tsx/types.gen.ts/keybind.ts) untouched by upstream. agent_cycle=shift+tab ✓, EventCwdUpdated ✓, getCwd(ctx.directory) ✓, detectNaturalLanguage ✓. Typecheck 30/30. |
| 2026-09-28 | 38 (→ v1.18.33) | 18 version bumps, bun.lock | LAC-4045: continued on LAC-3879 branch (PR #46 still open). Run was cancelled mid-merge 2026-09-28 and resumed 2026-10-04 from the on-disk merge state — nothing lost. Standard conflicts only; version-line hunks resolved in place keeping lash 1.7.14 (console/* 1.7.13), no `checkout --ours`. bun.lock regenerated from upstream base; float check clean (only our 19 internal workspace version lines differ from upstream's lockfile, zero third-party drift). Upstream dep changes verified present per LAC-3413: core gitlab-ai-provider 6.15.0→6.18.0 + open 11.0.4 added, opencode gitlab-ai-provider 6.15.0→6.18.0 + open 10.1.2 removed. Complex files (prompt.ts/app.tsx/prompt/index.tsx/types.gen.ts/keybind.ts/bash.ts) untouched by upstream this window. agent_cycle=shift+tab ✓, EventCwdUpdated ✓, getCwd(ctx.directory) ✓, setCwd + cwd sentinel ✓, detectNaturalLanguage ✓, prompt.mode.toggle ✓. Typecheck 30/30. **Backlog note: PR #46 now carries 3 weeks (09-14/09-21/09-28) awaiting merge by Lacy.** |
| 2026-10-05 | 39 (→ v1.18.34) | 18 version bumps, bun.lock, run-process.test.ts | LAC-4139: continued on LAC-3879 branch (PR #46 still open). Mostly stats/console/docs plus macOS code-signing + namespaced session-identity headers. Version-line hunks resolved in place keeping lash 1.7.14 (console/* 1.7.13), no `checkout --ours`. Per LAC-3413, verified upstream's S3-lake retirement landed: `./athena` export + `@aws-sdk/client-athena`/`-firehose` removed, `packages/stats/server` main renamed to `src/stat-sync.ts`. bun.lock regenerated from upstream base; float check clean (only our 19 internal workspace version lines, zero third-party drift). **New conflict class — `packages/opencode/test/cli/run/run-process.test.ts`**: both sides were independently fixing the same wall-clock flake in the #27371 regression test. Lash (LAC-2386) had widened the comment around the 30s budget and kept `cliIt.concurrent`; upstream switched it to `cliIt.live`, which serializes the test and removes the competing-spawn pressure at the root. Took upstream's `cliIt.live` and kept lash's observed `>15s` cold-start note as a warning against tightening the 30s budget. 13/13 tests in that file pass post-resolution. Complex files (prompt.ts/app.tsx/prompt/index.tsx/types.gen.ts/keybind.ts/bash.ts) untouched by upstream this window — no escalation. agent_cycle=shift+tab ✓, EventCwdUpdated ✓, getCwd(ctx.directory) ✓, setCwd + cwd sentinel ✓, detectNaturalLanguage ✓, prompt.mode.toggle ✓. Typecheck 30/30. **Backlog note: PR #46 now carries 4 weeks (09-14/09-21/09-28/10-05) awaiting merge by Lacy.** |
| 2026-10-19 | 53 from **`upstream/v1`** (to v1.19.3) | 18 version bumps, bun.lock, 3 workflow branch filters, `install`, `app.tsx` | LAC-4851: continued on LAC-3879 branch (PR #46 still open), covering the 10-12 and 10-19 windows (the 10-12 run, LAC-4267, died on a token limit before doing any work). **Merge source changed to `upstream/v1`**: upstream promoted v2 to `dev` on 2026-10-10 (`5caf1f9f6f`), deleting `packages/opencode` where every lash customization lives. Merging `dev` would be a fork re-port (4735 commits, 181 conflicts) not a sync, so the direction decision is escalated to **LAC-4864** and this week took the v1 maintenance line (53 commits, 24 conflicts) instead. Version lines resolved in place keeping lash 1.7.14 (console/\* 1.7.13), no `checkout --ours`. Per LAC-3413, verified upstream's dep bumps landed: `@ai-sdk/xai` 3.0.102→3.0.139 (plus the patch file rename) and `gitlab-ai-provider` 6.18.0→6.19.0 in both core and opencode. bun.lock regenerated from the `upstream/v1` base; float check clean (version lines only, zero third-party drift). Workflow branch filters kept `[dev, lash]` over upstream's retarget to `[v1]`. `app.tsx`: upstream's `UpdateNotificationProvider` (#54409) wrapped around lash's `ExecutionModeProvider`/`WorkingDirProvider` per playbook §8. **`install` needed real care**: upstream rewrote release discovery to gate OpenCode 1 vs 2, and the *non-conflicted* part of that hunk auto-merged a hard-coded `anomalyco/opencode` download URL into the lash installer, re-breaking what PR #48 had just fixed. Rejected upstream's 1-vs-2 gating (lash has no v2), kept lash's release source, and took upstream's asset-existence preflight (`curl -sIL "$url"` instead of checking the tag page) since lash has the same still-publishing race. Other complex files: `prompt.ts`/`prompt/index.tsx`/`keybind.ts`/`bash.ts` untouched by upstream; `types.gen.ts` + `home.tsx` auto-merged clean. agent_cycle=shift+tab ✓, EventCwdUpdated ✓, getCwd(ctx.directory) ✓, setCwd + cwd sentinel ✓, detectNaturalLanguage ✓, prompt.mode.toggle ✓, showWorkingDirectory ✓, double-border row layout ✓. Typecheck 30/30. **Backlog note: PR #46 now carries 5 weeks awaiting merge by Lacy, and the v1/v2 split makes that drift more expensive.** |
| 2026-08-31 | 62 (→ v1.18.25) | 15 version bumps, bun.lock | LAC-3587: continued on LAC-3333 branch (PR #43 still open). Standard conflicts only — each package.json had a single version-line hunk (resolved in-place keeping lash 1.7.13, upstream dep changes auto-merged outside the hunk; no `checkout --ours`, so no pin-drop gotcha). bun.lock regenerated from upstream base; float check clean (only upstream's own 1.18.25 bumps + number-flow add / d3-geo removals). Complex files (prompt.ts/app.tsx/prompt/index.tsx/types.gen.ts/keybind.ts) untouched by upstream this week. agent_cycle=shift+tab ✓, EventCwdUpdated ✓, getCwd(ctx.directory) ✓, detectNaturalLanguage ✓. Typecheck 30/30. **Backlog note: PR #43 now carries 3 weeks (08-17/08-24/08-31) awaiting merge by Lacy.** |
| 2026-12-07 | 23 from `upstream/v1` (v1.19.3 → v1.19.6) | 17 version bumps, bun.lock, 3 workflows (`containers`, `publish-github-action`, `publish`), 12 modify/delete workflows, `skill/discovery.ts` imports | LAC-10001: first merge since PR #46. Kept lash 1.7.14 versions; kept lash-deleted workflows deleted; `containers`/`publish-github-action` kept lash's `ubuntu-24.04` (upstream's new `refs/heads/v1` gate would disable them here); `publish.yml` took upstream hunks with GitHub-hosted runner (job is gated to `anomalyco/opencode`, inert on lash). `discovery.ts`: upstream dropped unused `FetchHttpClient`, lash keeps `Schedule` for its rename retry. New upstream `typecheck.yml` `generated` job dropped: it replaces the generate bot lash already deletes, and fails on pre-existing lash formatting drift unrelated to the sync. `agent_cycle=shift+tab` intact. Lockfile regenerated with bun 1.4.4 (the version upstream now pins; pre-push hook refuses older). |
