# Binclusive Accessibility Skills

Reusable Agent Skills for mapping, auditing, and fixing accessibility issues in React, Next.js, Angular, React Native, Expo, ASP.NET, ASPX/Web Forms, WordPress themes/plugins and Shopify themes, SwiftUI, UIKit, native Android (Kotlin/Java, Jetpack Compose, Android Views/XML), and Flutter (Dart, Material/Cupertino) projects.

This repository keeps one canonical skill source and uses small adapters for Codex, Claude Code, GitHub Copilot, and Cursor.


## About Binclusive

Binclusive develops technologies that help organizations make their applications and content accessible. This skill package was created from Binclusive's 3 years of sector experience and 15 years of accessibility domain expertise to help engineering teams identify accessibility issues accurately in a codebase and develop correct, maintainable fixes.

Codebase auditing is only one part of a complete accessibility process. Accessibility should also be validated with end-user testing after implementation. Binclusive provides disabled-user testing services and production-environment accessibility testing for organizations that need deeper validation. Learn more at https://binclusive.io.

## Skills
<!-- generated:skills:begin -->
- `accessibility-runtime-journey-creator`: Drive a live web app in Google Chrome or an Android/iOS app on a physical device or emulator/simulator, as the hands of the WCAG-EM journey flow in accessibility-test-journey-creator.
- `accessibility-test-journey-creator`: Decide what a Binclusive project's accessibility audit tests, the way WCAG-EM 2.0 runs an evaluation.
- `aftertestvalidation`: Validate a reported accessibility fix in a live web, Android or iOS app from Excel, PDF, text or a Binclusive ticket.
- `audit-accessibility`: Audit React, Next.js, Angular, React Native, Expo, ASP.NET, ASPX/Web Forms, WordPress themes or plugins (PHP, classic, block, hybrid, public, admin, or editor UI), SwiftUI, UIKit, native Android, Flutter, or Python accessibility from a prior Binclusive project map.
- `audit-runtime-accessibility`: Audit a live web page or user-provided browser flow through a connected Chrome, external browser extension, or harness browser.
- `define-accessibility-requirements`: Extract UI accessibility requirements from PRDs, business requirements documents, user stories, and acceptance criteria for product managers and business analysts.
- `fix-accessibility`: Fix accessibility tasks from Binclusive accessibility-todo.md with user-guided selection and verification across supported web, WordPress theme/PHP, mobile, native, Flutter, and Python projects.
- `map-project`: Map a React, Next.js, Angular, React Native, Expo, ASP.NET, ASPX/Web Forms, WordPress theme or plugin (PHP, classic, block, hybrid, public, admin, or editor UI), SwiftUI, UIKit, native Android, or Flutter codebase for accessibility auditing.
- `onboard-binclusive-cli`: Configure and verify the Binclusive CLI for a project, then run either the recommended dashboard-connected CI scan or a local-only scan.
- `review-design-accessibility`: Review UI designs and produce per-element accessibility checklists for developer handoff.
- `shopify-theme-audit`: Audit Shopify Online Store themes for accessibility from Liquid, JSON templates, sections, snippets, assets, config, and locale files.
<!-- generated:skills:end -->

Canonical skill files live in `skills/<skill-name>/SKILL.md`.

The skill lists in this README, the adapters, the install scripts and the `display_name` and `short_description` in each `agents/openai.yaml` are generated from each `SKILL.md` frontmatter (`name`, `description` and `metadata`). After you edit one of those, run `node scripts/generate-skill-copies.mjs`; CI runs it with `--check` and fails when a generated file differs.

## Design and Product Handoff

- Run `review-design-accessibility` on a Figma design, artifact, or screenshot to generate a per-element checklist. The project default is `Binclusive-auditing/design-accessibility-checklist.md`. When the review identifies components, `Binclusive-auditing/projectdesign.md` records design variants, requirements, and links to the source-code map where available.
- Run `define-accessibility-requirements` on a PRD or user stories to produce `Binclusive-auditing/accessibility-requirements.md` with source references, developer tasks, and testable acceptance criteria. Cross-reference the design checklist when available.
- Both workflows can run before CLI onboarding. The design skill can propose a mandatory project instruction for future UI design work and installs it with project-specific approval.

## Supported Audit Targets

- React and Next.js web applications.
- Angular (2+) web applications, including standalone-components and NgModule apps, the Angular router, Angular CDK a11y (`LiveAnnouncer`, `cdkAriaLive`, `cdkTrapFocus`/`cdkFocusInitial`), and Angular Material.
- Shopify Online Store themes, including Dawn-derived and custom Liquid/JSON theme structures.
- WordPress classic, block, hybrid, and child themes, including PHP template hierarchy, block templates/parts, custom blocks, hooks, JavaScript, CSS, `theme.json`, and theme-owned WooCommerce overrides.
- WordPress plugins, including public UI, wp-admin settings/list tables/notices/metaboxes, widgets and shortcodes, block/Site Editor controls, REST/AJAX states, onboarding, localization, and role/network variants.
- React Native and Expo mobile applications.
- ASP.NET MVC/Razor, Razor Pages, and ASPX/Web Forms applications.
- iOS apps built with SwiftUI, UIKit, or mixed SwiftUI/UIKit architecture.
- Native Android apps (Kotlin/Java) built with Jetpack Compose, the Android View system (XML layouts), or a mixed Compose/View architecture.
- Flutter apps (Dart) built with Material, Cupertino, or the base Widgets library, audited against the Flutter `Semantics` model.

React Native Android behavior is covered by the React Native/Expo references; the native Android references are for Kotlin/Java + Compose/View apps. For a project that ships both, map by the primary UI stack and keep platform sections separate.

Flutter apps are mapped and audited with the Flutter references (Dart + Material/Cupertino). A Flutter app ships `android/` and `ios/` host folders, so the inspector may also report native signals — map the Flutter UI with the Flutter references and use the native Android/iOS references only for genuinely native Kotlin/Java or Swift UI.

## Install

### Claude Code plugin

```text
claude plugin marketplace add Binclusive/Binclusive-Accessibility-Skills
claude plugin install binclusive-accessibility@binclusive
```

The plugin is displayed as **Binclusive Accessibility**. The marketplace rename map migrates the former `accessibility@binclusive` identifier to `binclusive-accessibility@binclusive` on compatible Claude Code versions.

### Windows PowerShell

```powershell
scripts/install.ps1 -Target all
```

### macOS/Linux

```bash
chmod +x scripts/install.sh
scripts/install.sh --target all
```

Targets:

- `codex`: copies skills to `$HOME/.agents/skills`.
- `claude`: copies skills to `$HOME/.claude/skills`.
- `copilot`: installs Copilot instruction templates into a target project when `--repo` / `-Repo` is provided.
- `cursor`: installs the Cursor project-rules file into a target project when `--repo` / `-Repo` is provided.
- `all`: installs Codex and Claude skills, and prints Copilot and Cursor template guidance unless a repo is provided.

## GitHub Copilot Adapter

Install Copilot instructions into a target project:

```powershell
scripts/install.ps1 -Target copilot -Repo C:\path\to\project
```

```bash
scripts/install.sh --target copilot --repo /path/to/project
```

This writes or updates:

- `.github/copilot-instructions.md`
- `.github/instructions/binclusive-accessibility.instructions.md`

The installer wraps the main Copilot block with markers so future installs update the same section instead of duplicating it.

## Cursor Adapter

Install the Cursor project rules into a target project:

```powershell
scripts/install.ps1 -Target cursor -Repo C:\path\to\project
```

```bash
scripts/install.sh --target cursor --repo /path/to/project
```

This writes or updates:

- `.cursor/rules/binclusive-accessibility.mdc`

The rules file is `alwaysApply: true`, so Cursor loads the Binclusive accessibility workflow as project rules that point back to the canonical `skills/<skill-name>/SKILL.md` sources. Shard Mode fan-out is capability-detected: when the Cursor runtime can dispatch parallel sub-tasks/agents the map and audit fan out one worker per shard, otherwise they run single-agent — the coverage ledger keeps either path honest.

## Usage

### Codex

Invoke skills explicitly with:

<!-- generated:codex-invocations:begin -->
```text
$accessibility-runtime-journey-creator
$accessibility-test-journey-creator
$aftertestvalidation
$audit-accessibility
$audit-runtime-accessibility
$define-accessibility-requirements
$fix-accessibility
$map-project
$onboard-binclusive-cli
$review-design-accessibility
$shopify-theme-audit
```
<!-- generated:codex-invocations:end -->

### Claude Code

Invoke skills explicitly with:

<!-- generated:claude-invocations:begin -->
```text
/accessibility-runtime-journey-creator
/accessibility-test-journey-creator
/aftertestvalidation
/audit-accessibility
/audit-runtime-accessibility
/define-accessibility-requirements
/fix-accessibility
/map-project
/onboard-binclusive-cli
/review-design-accessibility
/shopify-theme-audit
```
<!-- generated:claude-invocations:end -->

Plain requests route too, in English or Turkish — "run the onboarding", "onboarding yap", "map the project", "erişilebilirlik testi yap". If a request lands on the wrong skill, the receiving skill's trigger phrases are the thing to extend, not the caller's wording.

### Copilot

After installing the adapter into a project, ask Copilot to follow the Binclusive accessibility workflow. The intended order is:

1. Use the requested skill directly. CLI onboarding is optional; run it only for requested CLI setup or dashboard delivery.
2. Map the project.
3. Audit the mapped scope.
4. Fix only selected audit tasks.

## Optional CLI and dashboard integration

All skills can be used locally without CLI onboarding, login, dashboard access, credentials, binclusive.json, or cli-onboarding.json. Missing, stale, or invalid onboarding state never blocks mapping, auditing, remediation, journey creation, or CI/Diff Mode. Use onboard-binclusive-cli only when setup is requested. Dashboard publishing is optional; if its connection is unavailable, keep working locally. When selected, binclusive ci can upload findings and create trackable tickets; a local binclusive scan keeps results on the machine.

After an audit writes `Binclusive-auditing/accessibility-todo.md`, the workflow offers an optional MCP sync to `https://mcp.binclusive.io/mcp`. If accepted, it authenticates through browser-based OAuth when needed, asks the user to choose the destination organization and project, inspects the live `create_ticket` schema, and creates one structured dashboard ticket per open TODO. Each finding maps to native location, element, impact, evidence, description, and recommendation fields using plain text. The Markdown report and raw finding sections are never uploaded; exact code and report-only metadata stay in the local TODO, alongside task-to-ticket sync receipts.

## Map & Audit Reliability: Coverage & Shard Mode

Both the `map-project` and `audit-accessibility` skills share two mechanisms that keep large sweeps honest and complete: a coverage ledger that makes skipped files visible, and an optional Shard Mode that fans the work out across subagents. Map and audit stay symmetric — both enumerate a large scope to completeness, so both fan out the same way.

### Coverage ledger

The audit reads **every in-scope file end to end** — when a file is larger than a single read, it is read in paged offset chunks until it reaches EOF — and never audits a file it has only partially read. It tracks each in-scope file as **fully-read / partially-read / unread** in a read-coverage ledger carried in the report header, and reconciles that ledger against the scope the map handed it. The map does the mirror-image thing: it enumerates the full in-scope file set up front and reconciles a **mapped / partially-mapped / not-yet-mapped** ledger against that denominator. Any file or region either skill could not cover in full is surfaced as an explicit **coverage gap**, so "no findings here" is never confused with "not looked at here." This applies to **every** map and audit run.

### Shard Mode — subagent fan-out for large codebases

For large scopes, both skills can shard across subagents — one per slice of the file set (map) or the mapped worklist (audit) — so each slice is covered to completion rather than a single agent running low on attention and disclosing a long unread/un-mapped list. Fan-out is an **optimization layered on top of the single-agent path, never a replacement for it**: because the coverage ledger keeps reporting honest in either mode, opting out of fan-out degrades *throughput*, not *correctness*.

Shard Mode has three states (identical for map and audit):

- **Auto (default)** — shard only when the full-scope worklist is large enough to benefit: more than ~25 in-scope files, or more than ~6 shard groups (top-level folders / route-groups). Below that, run single-agent, since fan-out on a small scope is pure overhead.
- **Force on (`--shard`)** — fan out regardless of size, as long as the harness is capable (or ask to "fan out" / "shard" the map/audit).
- **Force off (`--no-shard`)** — always run single-agent, for cost control, reproducibility, or an unsupported harness (or ask to keep it single-agent).

**Harness-capability fallback (portable, not Claude-only).** Subagent fan-out requires exactly **one capability: the ability to spawn parallel sub-tasks** — and it is **portable across harnesses by capability detection**, not locked to one vendor (see [`.decisions/0001-portable-shard-mode-fanout.md`](.decisions/0001-portable-shard-mode-fanout.md) and [#21](https://github.com/Binclusive/Binclusive-Accessibility-Skills/issues/21)). The skill maps Shard Mode onto whatever parallel-subtask primitive the active harness exposes — the Claude Code `Task` tool, GitHub Copilot / Cursor parallel agents, or concurrent tool-call fan-out on Codex/OpenAI. Only a harness that exposes **no** such primitive at all **runs single-agent regardless of mode — including `--shard` — and produces the same report shape, with no error**; if `--shard` was requested it notes the fallback in the summary rather than failing the run. Narrowed / single-target scopes and CI / Diff Mode never shard either — that scope is already small.

See [`skills/map-project/SKILL.md`](skills/map-project/SKILL.md) and [`skills/audit-accessibility/SKILL.md`](skills/audit-accessibility/SKILL.md) for the full Coverage and Shard Mode rules, including the deterministic merge and the coverage-assertion step.

## CI/CD Accessibility Gate

The audit skill has a non-interactive **diff mode** for pull-request checks: it inspects git history first and audits only what the change touched, then fails the build on serious findings. No source code is modified in CI.

```
git-diff-scope.mjs   ->  audit (diff mode)   ->  gate.mjs
   changed files          write TODO for the      exit non-zero on open
   + line ranges          changed scope only       Critical/Serious findings
```

- **Scope** — `node skills/audit-accessibility/scripts/git-diff-scope.mjs .` returns the auditable files changed between the base ref and HEAD, with per-file changed line ranges, and points at any committed baseline map. Default scope is committed history (`base...HEAD`); add `--include-working` for local pre-commit runs that include uncommitted/untracked edits.
- **Audit** — run the audit skill in diff mode (`/auditaccessibility --diff`, or set `BINCLUSIVE_CI=1`); it scopes to the changed targets and writes `Binclusive-auditing/accessibility-todo.md`.
- **Gate** — `node skills/audit-accessibility/scripts/gate.mjs Binclusive-auditing/accessibility-todo.md --max-severity=serious` exits non-zero when any open finding is at/above the threshold, which fails the PR check.

Key settings: `BINCLUSIVE_BASE_REF` (diff base, defaults to `GITHUB_BASE_REF` then `origin/main`), `BINCLUSIVE_CI` (forces non-interactive mode), and `--max-severity` (`critical|serious|moderate|minor`). The `fix-accessibility` skill is intentionally **not** part of the gate — remediation stays a human-reviewed step.

### Dashboard delivery credentials

Sending findings to the dashboard as tickets — `binclusive ci` rather than a local `binclusive scan` — needs two values from **Settings → CI access**, set in the same shell (or CI secret store) that runs the command:

```bash
export BINCLUSIVE_API_KEY="b8e_paste_your_ci_token_here"
export BINCLUSIVE_PROJECT_ID="prj_paste_your_project_id_here"
b8e ci
```

`onboard-binclusive-cli` walks through this interactively; the user always enters the values in their own terminal, never into chat or a git-tracked file.

`b8e login` does **not** authorize `b8e ci`. The CLI keeps two non-overlapping credential lanes: human commands (`scan`, `whoami`, `audit`, `tickets`, …) read the session file and never the environment, while `ci` reads `BINCLUSIVE_API_KEY` and never the session file — so a logged-in laptop still uploads nothing without the exports. `BINCLUSIVE_ORG_ID` is not needed; the server derives the organization from the token's own membership.

**When `BINCLUSIVE_API_KEY` is unset, `b8e ci` scans and reports but uploads nothing, without erroring** — a deliberate local-first no-op. Dashboard delivery is therefore proven only by one of two stderr confirmations, never by a clean exit:

```text
binclusive ci — uploaded <N> finding(s) to the dashboard.
binclusive ci — clean scan reported to the dashboard (0 findings).
```

A zero-finding run still uploads and still counts as delivered — the run itself is the payload. Every other failure is loud: a key without `BINCLUSIVE_PROJECT_ID` throws, and a revoked, wrong-organization, or ingestion-disabled key is rejected with a specific message.

See [`skills/audit-accessibility/references/ci-cd.md`](skills/audit-accessibility/references/ci-cd.md) for the full pipeline, a ready-to-use GitHub Actions workflow, and the committed-vs-working-tree scope rules.

## Workflow Rules

- Map and audit skills observe and document only; they do not edit source code.
- Fixes are selected by the user before editing.
- `VISUAL-IMPACT` and `FUNCTIONAL-RISK` tasks require explicit approval.
- `RUNTIME-CHECK` tasks need runtime verification and must not be treated as solved by static code alone.
- Do not commit customer audit outputs, private project maps, or real accessibility reports to this repo.

## License

The skills, reference documentation, scripts, and adapters in this repository are licensed under the [Apache License 2.0](LICENSE), except where otherwise noted. Copyright 2026 Binclusive Teknoloji A.Ş. Redistribution must comply with the license's copyright and attribution requirements, including preservation of applicable notices from [NOTICE](NOTICE).

This repository's license does not grant access to Binclusive's hosted MCP server or dashboard, which are subject to their applicable service terms. Trademark rights are governed by Section 6 of the license.

Binclusive's privacy policy is available at [binclusive.io/privacy](https://binclusive.io/privacy).

## Repository Layout

<!-- generated:layout:begin -->
```text
skills/
  accessibility-runtime-journey-creator/
  accessibility-test-journey-creator/
  aftertestvalidation/
  audit-accessibility/
  audit-runtime-accessibility/
  define-accessibility-requirements/
  fix-accessibility/
  map-project/
  onboard-binclusive-cli/
  review-design-accessibility/
  shopify-theme-audit/
adapters/
  claude-code/
  codex/
  copilot/
  cursor/
scripts/
  generate-skill-copies.mjs
  install.ps1
  install.sh
```
<!-- generated:layout:end -->
