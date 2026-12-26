# Changelog

All notable changes to what users receive. Newest first.

## [Unreleased]

### Added
- Official skills from b2c-developer-tooling (b2c-cli): `b2c-object-types`, `b2c-project`, `b2c-replication`, `b2c-security`, `b2c-setup`, `b2c-storefronts`.
- Official skills from b2c-developer-tooling (b2c-ops): `b2c-integration-triage`, `b2c-performance-triage`.
- Official skills from b2c-developer-tooling (storefront-next): `sfnext-site-audit`.
- Official skills from b2c-developer-tooling (b2c-agentic): `agentic-search-activity-readiness`, `agentic-search-api-test`, `agentic-search-questionnaire`, `agentic-search-storefront-test`.
- Official skills from b2c-dx-mcp (b2c-dx-mcp): `b2c-mcp-claude-artifacts`, `b2c-mcp-logs`, `b2c-mcp-site-import`.
- Official skills from storefront-next-template (storefront-next-template): `sfnext-site-audit`.

### Changed
- Official sources updated: b2c-developer-tooling 1.12.1 → 1.12.2; b2c-cli 2.7.1 → 2.8.0; storefront-next-template 8babfe5 → 945578a; spec-kit v1.2.0 → v1.2.1; graphify 0.9.91 → 0.9.92.
- Official sources updated: b2c-developer-tooling 1.12.2 → 1.17.0; b2c-dx-mcp 3.4.1 → 3.19.1; b2c-cli 2.8.0 → 2.19.0; storefront-next-template 945578a → 116e84e; spec-kit v1.2.1 → v1.5.1; graphify 0.9.92 → 0.9.133.

## [2.3.0] - 2026-10-15

### Changed
- Official sources updated: b2c-cli 2.6.0 → 2.7.1; storefront-next-template 6149218 → 8babfe5; spec-kit v1.1.3 → v1.2.0; graphify 0.9.89 → 0.9.91.

## [2.2.0] - 2026-10-15

### Added
- A project profile, for projects of any stack. The plugin's `tools/profile.mjs` studies a project read-only and
  records what it finds, each fact with the file it came from, or "not found" rather than a guess:
  - the platform (Salesforce B2C Commerce, SFRA or Storefront Next), languages and the Node or Python pin;
  - the package manager, and the build, test and lint commands;
  - the layout and conventions (`AGENTS.md`, `CLAUDE.md`, `.cursor/rules`, spec-kit, decision records, pull request
    template, tracker), and protected-branch candidates.

  It never opens credential files or records a secret value, and the same project always gives the same bytes. The
  profile, the team's guardrail settings and each developer's personal file (which can only add or tighten) live in
  `.cartwright/`, in a marked section of `AGENTS.md`, or on this machine only. Stack detection is one module per
  stack (Node/TypeScript, Python, SFCC). Guide: `documentation/16-project-profile-and-guardrails.md`; decision
  records 0011–0013.
- A `project-profile` skill (0.1.2) for setup, refresh and settings changes. The person approves the exact write
  command, and the profile and a client kit go in one pull request.
- Session-start grounding. In a profiled project, each session starts with the project's facts and their sources,
  for the folder it names, and with the rule that the project's own rules files win. It also lists the guardrails in
  force. It says when the profile is out of date, when the guardrail settings are broken, and when the guardrails
  can't run in this agent.
- Hard-block guardrails in Claude Code, Codex, GitHub Copilot and VS Code's agent mode, from a new PreToolUse hook:
  - in every project: committing secrets, and deleting or overwriting things outside the project;
  - once a project has guardrail settings: pushing to protected branches, hand-editing generated files, and the
    project's own rules;
  - always: changing the guardrail settings without the person, including through a script the agent writes and
    runs.

  Each block says why and what to do instead, and there's no bypass. A file edit is judged by the project the file
  is in, and a command by the folder it runs in. `tools/guard.mjs explain "<command>"` shows what would be blocked
  and why. Not on Windows.
- In Claude Code, a guardrail-settings change shows Claude Code's own approval prompt with Cartwright's reason. In
  the other agents, and in Claude Code's `acceptEdits` and `bypassPermissions` modes, it's blocked with the command
  for the person to run.
- Starter guardrail settings in the overlay template (`templates/overlay/.cartwright/`): agents can't push to `main`
  or `develop`, or hand-edit the overlay's build output. Existing overlays can copy the folder in.
- Deterministic profile and guard tests at every test level and in CI (`npm run e2e:profile`, `npm run e2e:guard`),
  covering every block in each agent's payload shape.
- An AI development team for working on Cartwright, with the owner as team lead:
  - `ba` (requirements), `architect` (design, decision records, reviews), `developer` and `tester` agents in
    `.claude/agents/`;
  - the process in `documentation/15-how-we-work.md` (gates for the brief and significant designs, asking instead
    of guessing, engineering principles);
  - a requirement brief template, a GitHub issue template, and decision records for the significant choices made
    so far (`documentation/decisions/`).

### Changed
- The first session in a project asks one combined line: study the project and save a profile, and connect a
  client's project skills if it's for a client ("set up", "not now" or "never here"). It replaces the separate
  client question. Earlier "not now", "no client" and "done" answers are kept, and "never here" stops asking in that
  project.
- Codex asks once, in `/hooks`, to approve Cartwright's hooks: the new guard and the updated session start. Both
  hook entries are fixed from this release on, so later updates don't ask again.
- `client-setup` (0.2.0) and `tools-without-install` (0.2.2) take what they need from the project's profile instead
  of asking or opening the project's files.
- The AI development team process (decision record 0010) is accepted. Cartwright adopts its own shipped employees,
  profile and guardrails for its own development as each phase ships. This repo switches the released plugin on for
  Claude Code and Copilot, so its own profile and guardrails apply to agents working here.
- The `release-tester` agent is now `tester`, and it also proves each acceptance criterion of a change.
- Test levels (decision record 0013, superseding 0009):
  - patch and minor releases run the `minor` level, which drives Claude Code, Copilot CLI and Codex at the same time
    through the grounding and guardrail scenarios;
  - `major` adds the long setup conversations, including the first run;
  - Codex runs through npx in a throwaway home, with its hooks' trust pre-seeded from hashes Codex itself reports
    (`scripts/codex-trust.mjs`); `quick` and CI check those hashes still match the hooks;
  - every level ends with one timing step, run alone, that reports a busy machine instead of failing.
- Official sources updated: b2c-developer-tooling 1.12.0 → 1.12.1; b2c-cli 2.5.1 → 2.6.0; storefront-next-template
  1d553d1 → 6149218; spec-kit v1.1.2 → v1.1.3; graphify 0.9.82 → 0.9.89.

### Fixed
- The plugin's session-start hook now runs in GitHub Copilot CLI. It never did, because the plugin's Copilot
  manifest didn't declare it, and Copilot only takes session-start context as JSON. Copilot users now get the
  session notes. The setup offer reaches Copilot too (see Known issues).
- The session-start notes now reach Codex. Codex accepts only JSON there, and dropped the plain text without saying
  so.
- The setup offer now comes before the tools note in every agent.
- The weekly release no longer fails on its own temporary files: they go to the runner's temp folder instead of the
  checkout, which the release step requires to be clean. A new check in `npm run check` catches the pattern.
- Kit setup rejects malformed agent settings or Codex marketplace JSON before writing any kit files, and names the
  file to fix or remove.
- Kit setup keeps disabled Codex plugins disabled, and reports how to enable them in `.codex/config.toml`.
- `link` leaves foreign symlinks and existing files alone when creating or refreshing skills, consistently with
  pruning.
- The tool runner's docs cover the missing-runner and unknown-version exceptions, and plans and runs explain why an
  older installed copy is used.

### Known issues
- Claude Code 2.1.300 may skip the first-run setup offer and answer the first message directly (#53).
- Copilot's model doesn't reliably open with the setup offer (#45).

In both, ask the agent to "set up this project".
## [2.1.0] - 2026-10-09

### Added
- A test framework with three levels (`npm run test:release -- --level quick|minor|major`), the
  `release-tester` agent that runs it and investigates failures (`.claude/agents/release-tester.md`), and a
  guide (`documentation/14-end-to-end-test.md`). It checks the plugin on a simulated bare machine
  (`npm run e2e`: packaging, tools without installing, the client-setup chain, that every plugin source in
  the kit resolves, optionally a real pull request) and drives real agents headless (`npm run test:agents`:
  Claude Code and Copilot scenarios, with flaky agents reported as such). Fixtures for a made-up client live
  in `tests/`. `CARTWRIGHT_STATE_DIR` moves the plugin's per-user state, which the tests use.

### Changed
- The session-start setup offer is worded as a required first line, so agents ask it reliably; the test
  framework caught an agent skipping it.

### Fixed
- The plugin's `tools/run.mjs` did nothing (and reported success) when started through a symlinked path, such
  as macOS's `/var` → `/private/var` or a symlinked home folder, so tools couldn't be run without installing
  there. Scripts now compare real paths to decide whether they were run as a command. Found by the end-to-end
  test.

## [2.0.0] - 2026-10-09

A major release: the library is renamed **Cartwright**, so the plugin and install commands change. Uninstall
the old `agent-skills` plugin and install `cartwright@cartwright` (see *Changed*). Everything else carries on
as before, and now runs the B2C CLI, spec-kit and graphify without installing them.

### Added
- Run the B2C CLI, spec-kit and graphify without installing them. `tools/run.mjs` in the plugin uses an
  installed copy, or fetches the version pinned in `upstream.lock.json` on demand (`npx` for the B2C CLI,
  `uvx` for spec-kit and graphify) and caches it, so a machine needs only Node.js, git and uv. The
  session-start hook tells the agent which tools are missing and to run them through the helper, which also
  makes Salesforce's official skills work without the B2C CLI installed. New skill `tools-without-install`
  and guide `documentation/13-tools-without-install.md`. The B2C CLI (`@salesforce/b2c-cli`) is now a pinned
  source tracked by the daily upstream check.
- The tools stay current: the daily upstream check bumps their pins as they release and now smoke-tests every
  pinned tool (`run.mjs --smoke`, results in the upstream pull request) before the update is proposed. An
  installed copy older than the pin is skipped in favour of the pinned version, with the command to update it
  (`CARTWRIGHT_PREFER_INSTALLED=1` keeps the old behaviour for pre-approved installs).

### Changed
- BREAKING: the library is now **Cartwright**: Claude Code reserves the name `agent-skills`, so the plugin
  couldn't be installed under it. The repo becomes `shriramjanakiraman/cartwright` and the plugin
  `cartwright@cartwright` in Claude Code, Codex and Copilot. Reinstall with
  `claude plugin marketplace add shriramjanakiraman/cartwright` then `claude plugin install cartwright@cartwright`
  (Codex: `codex plugin marketplace add …` / `codex plugin add cartwright@cartwright`), and remove the old
  `agent-skills` plugin. Overlay repos and marketplaces are now named `<code>-cartwright` (plugins stay
  `<code>-skills`); the project kit, templates, guides and install commands use the new names. Per-user setup
  choices move to `~/.cartwright/`.

### Fixed
- `npm run branch` accepts a version in a branch name, so `bugfix/sync-1.2.0` (the name AGENTS.md gives for
  resolving a post-release sync conflict) no longer fails with "name must be lowercase words joined by
  hyphens".

## [1.2.0] - 2026-10-09

### Added
- Client setup: install the plugin once and, in any client project, get every shared SFCC skill plus the
  project skills other developers wrote for that client. A session-start hook (Claude Code, Codex, GitHub
  Copilot CLI and VS Code) offers setup in projects that aren't connected yet; the new `client-setup` skill
  asks which client, finds its project skills from any spelling or abbreviation ("AC" = "Acme Corporation"),
  checks access, and after asking adds a small project kit to the client repo (on any git host) and opens a
  pull or merge request, so everyone who opens the project gets both plugins with no setup. For a client
  with no project skills yet, it guides creating and registering them.
- An encrypted client registry (`registry/overlays.json`, `npm run registry`): finds a client's overlay
  from any of its names without the core repo containing any client name. Names are key-stretched (scrypt)
  and the details encrypted (AES-GCM); `npm run check` validates the file.
- The project kit (`.claude/settings.json`, `.github/copilot/settings.json`, `.agents/plugins/marketplace.json`,
  `.codex/config.toml`, `AGENT-SKILLS.md`) supports overlays on GitHub, GitLab, Bitbucket or any git host.
  `build-overlay` also writes it to `client-project/`, replacing `client-project-settings.json` (Claude Code only).
- The plugin ships the Agent Plugins 1.0 manifest (`plugin/plugin.json`, `plugin/mcp.json`) that GitHub
  Copilot CLI and VS Code read, plus `plugin/tools/` (the setup helper and registry) and `plugin/hooks/`.
- `overlay.json` gains `client`, `aliases` and `lead`.
- `documentation/12-client-setup.md`.
- Official skills from b2c-developer-tooling (b2c-ops): `b2c-edge-traffic-triage`.
- Official skills from b2c-dx-mcp (b2c-dx-mcp): `b2c-mcp-cip`, `b2c-mcp-config`, `b2c-mcp-debugger`, `b2c-mcp-scapi`, `b2c-mcp-server`.

### Changed
- Official sources updated: b2c-developer-tooling 1.11.0 → 1.12.0; b2c-dx-mcp 3.2.1 → 3.4.1; storefront-next-template a45f45b → 1d553d1; spec-kit v1.1.0 → v1.1.2; graphify 0.9.77 → 0.9.82.
- Official skills removed or renamed upstream in b2c-dx-mcp (b2c-dx-mcp): `b2c-config`, `cip`, `debugger`, `scapi`, `server`.

## [1.1.0] - 2026-10-06

### Added
- Codex plugin: the repo is now also a Codex plugin marketplace (`.agents/plugins/marketplace.json` and
  `plugin/.codex-plugin/plugin.json`, generated by `npm run build`), with the same skills and the B2C MCP
  server: `codex plugin marketplace add shriramjanakiraman/agent-skills`, then
  `codex plugin add agent-skills@agent-skills`. Overlays get the same through `build-overlay`.

## [1.0.0] - 2026-10-06

The first major release. Nothing in it breaks how the library is used today; 1.0.0 marks it as the
version teams can rely on, with weekly releases, the duplicate check and overlay releases in place.

### Added
- `documentation/`: one guide per feature (getting started, writing a skill, scrubbing, branches and pull
  requests, the duplicate check, releases, official skills, build and distribution, project overlays,
  promoting to core) and an automation reference, linked from the README.
- Duplicate check (`duplicate-check` workflow, core and the overlay template): every skill a pull request
  adds or changes is compared, offline, with the skills it can see. Core skills are compared with core and
  the official skills; overlay skills with their overlay, core and the official skills (never other
  overlays). Each likely repeat gets a comment with a suggestion (use, build on, or combine with the other
  skill), the pull request gets "Request changes", and the check fails until every comment is resolved.
  Skills listed in `depends-on` are never flagged. Run it yourself with `node scripts/similar-skills.mjs <file>`.
- `branch-guard` opens an issue when a pull request is merged with a duplicate comment still open (the
  free plan can't block the merge). `protect-branches.sh` requires the `duplicates` check for when
  rulesets are available.
- The upstream pull request lists new or changed official skills that may overlap ours.
- Weekly releases: every Wednesday at 00:00 IST, `weekly-release` cuts a release from `develop` and opens
  the pull request into `main`, but only when *Unreleased* in the CHANGELOG has entries. Fixes only → patch
  (0.5.0 → 0.5.1); anything added or changed → minor (0.5.0 → 0.6.0). Majors stay manual: *Removed* or
  `- BREAKING:` entries, or unreleased commits with no CHANGELOG entry, open an issue for the owner instead.
- `npm run release` without a version picks patch or minor from the CHANGELOG (`scripts/next-version.mjs`).

### Changed
- Official skills updated: b2c-developer-tooling 1.10.3 → 1.11.0. Storefront Next gains `sfnext-accessibility`,
  `sfnext-analytics-consent`, `sfnext-commerce-features`, `sfnext-overview`, `sfnext-quality-gates`,
  `sfnext-revalidation`, `sfnext-scapi`, `sfnext-security`, `sfnext-seo` and `sfnext-theming`. Salesforce
  removed or renamed `sfnext-create-component`, `sfnext-create-vertical`, `sfnext-custom-apis` and
  `sfnext-scapi-management`, so those are no longer delivered.
- Tracked tools updated: spec-kit v1.0.13 → v1.1.0, graphify 0.9.73 → 0.9.77, storefront-next-template
  `d0987c0` → `a45f45b`.
- `skill-intake` 0.4.0 → 0.4.3: releases are described correctly (they go through `release/`, not a
  `develop` merge); overlay branching and commit steps; a *Promoting a project skill to core* section;
  how to handle a duplicate-check comment. Both `AGENTS.md` files cover duplicate comments too.

### Fixed
- The daily upstream pull request now writes its own CHANGELOG entries under *Unreleased* (new official
  skills under *Added*; version bumps and official skills removed or renamed upstream under *Changed*), so
  an upstream-only week releases on its own as a minor release. Before, nothing added one and the
  upstream branch couldn't be committed to, so the weekly release stopped with an issue instead. Its checklist no longer tells
  reviewers to bump `package.json`.
- Overlay changes now have a way to reach the team. The overlay template said changes ship "when `develop`
  is merged into `main`", which its own `branch-name` rule refuses, and nothing ever raised the overlay's
  version, so Claude Code wouldn't pick up a change. Overlays now release like core: a `CHANGELOG.md`,
  `cut-release.mjs --overlay <repo>` (version in `overlay.json`), a weekly `weekly-release`, `release-gate`,
  and a tag plus `main → develop` sync on merge. The template also gains an `AGENTS.md` (with `CLAUDE.md`)
  so agents working in an overlay follow the same rules, and its README now covers changing a skill,
  releasing and how teammates pick up updates.
- `validate` refuses an active skill that still contains the skill template's stock text.
- Promoting a project skill to core is now documented end to end: split it, check the client denylist,
  core pull request, **wait for the core release** (the overlay's checks validate `depends-on` against
  core's `main`, so updating the overlay earlier fails), then trim or deprecate the overlay skill. Covered
  in the overlay README and `skill-intake`.
- `scrub-scan --denylist` refuses a missing or empty client list instead of passing without checking any
  client names.

## [0.5.0] - 2026-10-06

### Added
- `AGENTS.md` (and `CLAUDE.md` pointing to it): AI agents classify each change as feature, bugfix, hotfix
  or release themselves, say which and why, branch accordingly, and stop at an open pull request.
- `npm run branch -- <type> <name>`: starts a correctly named branch from the right base, after listing
  the open pull requests. `AGENTS.md` tells agents to add to a related open pull request in the same repo when it's safe
  (same topic and kind, a human-owned branch) instead of opening another; with none open, they just branch.
- `npm run release -- <x.y.z>`: cuts `release/<x.y.z>` from `develop` (or prepares a `hotfix/` branch in
  place), sets the version, dates the CHANGELOG section, rebuilds, checks and commits. `AGENTS.md`
  gains the full release and hotfix procedure, including how to pick the version and resolve the
  CHANGELOG conflict in the post-release sync.
- Branching model: `main` (stable, what users install) and `develop` (test bed). Every change, owners
  included, arrives through a pull request from one of four branch types: `feature/`, `bugfix/` (into
  `develop`), `release/<x.y.z>` and `hotfix/` (into `main`).
- `release-gate`: pull requests into `main` must come from `release/` or `hotfix/`, bump the version
  (matching a `release/` branch name) and have a CHANGELOG section. Merging publishes the tag and release
  notes, then opens a pull request syncing `main` back into `develop`.
- `branch-name`: fails pull requests from wrongly named branches or aimed at the wrong target.
- `branch-guard`: flags and opens an issue for any commit that reaches `main` or `develop` without a
  merged pull request. Pre-push hook refuses direct pushes and unknown branch names locally.
- `scripts/protect-branches.sh`: applies the GitHub rulesets to core or an overlay once the plan allows.

### Changed
- The upstream check runs daily instead of weekly, from `develop`: GitHub only runs schedules from `main`,
  so a small `upstream-schedule` workflow there starts `upstream-watch` on `develop` each day, and changes
  to the check take effect as soon as they merge into `develop`. It raises its pull request into `develop`
  instead of `main`, and keeps one standing pull request (`feature/upstream-updates`) that each run
  refreshes, instead of one per run.
- The upstream check runs validate, scrub, sync and build checks itself before proposing an update,
  because pull requests opened by a workflow don't trigger CI automatically.
- `skill-intake` 0.4.0 starts its work with `npm run branch` on a `feature/` (or `bugfix/`) branch into `develop`.
- Overlay template gains the same branches, hooks and guards.

### Fixed
- CI secret scan can read pull request commits (it failed on the first pull request run).

## [0.4.0] - 2026-10-05

### Added
- `skill-intake`: the first core skill. Walks a developer from an idea, a just-finished workflow or an
  existing project skill to an open pull request: duplicate check, core-or-overlay decision, draft,
  scrub, validation, and submission after an explicit yes.
- `npm run find` (`scripts/find-skill.mjs`): search our skills, all bundled official skills and an
  optional overlay by name and description.
- `npm run new-skill` (`scripts/new-skill.mjs`): create a correctly labelled draft, core or overlay,
  with owner, version, date and project labels filled in.

### Changed
- Contributors no longer bump `package.json`; the owner sets the library version at release.

## [0.3.0] - 2026-10-01

### Added
- Project overlays build into their own private plugin (`scripts/build-overlay.mjs`), enabled per client
  project through a generated `client-project-settings.json`.
- `validate --overlay`: project skills must be prefixed with the project code, carry `project:`, start their
  description with `Project <code> only:`, and not reuse a core or official name.
- Overlay starter kit: `overlay.json`, a project skill template, and CI that runs the core checks.

## [0.2.0] - 2026-10-01

### Changed
- One install now delivers everything: the plugin bundles every official Salesforce B2C Commerce skill
  (75, mirrored read-only into `upstream/` at the pinned versions, with their Apache-2.0 licences) and
  registers the B2C MCP server, alongside our own skills.
- `skills/common/` and `skills/sfcc/` are replaced by a single `core/` folder for every skill we write.
  The `scope` field is gone; use `applies-to`.
- `link` now gives non-plugin agents the same full set by linking built skill folders.

### Added
- `sync-upstream` script and CI check; the upstream watch now re-mirrors and rebuilds in its pull request.

## [0.1.0] - 2026-10-01

### Added
- Repository scaffold: contribution standard, governance, skill template, project overlay template.
- Door A: `upstream.lock.json` pinning official sources, `upstream-check` script, weekly `upstream-watch` workflow.
- Door B: `validate`, `scrub-scan`, pre-commit hook, CI, generated Claude Code plugin and `INDEX.md`,
  `link` for other agents, `check-updates` staleness nudge.
