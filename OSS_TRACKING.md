# OSS contribution tracking

Upstream: https://github.com/PostHog/posthog

Tracking only; never merge this branch or base contribution PRs on it.

## Rules
- Verify upstream contribution and AI policies, instructions, PR template, CI and historical rejected PRs. Disclose AI assistance truthfully; respect assignment and approval rules.
- Select open, unassigned issues regardless of author association, without active competing PRs or claimed work; check timelines, comments, linked PRs and current code. Recheck before submission.
- One active upstream PR per organization. Independently base fixes on current upstream target; no stacked PRs. Minimal cohesive change with regression tests, no unrelated refactoring.
- Reproduce, run relevant tests and check fork CI without adding secrets. Record exact SHAs, commands, results and limitations. Do not claim unrun checks passed or submit if validation cannot be established.
- Review diff for scope, compatibility, style, test quality and security. Leave approval/merge to maintainers. Monitor own PR comments and CI and address substantive feedback; do not spam.
- Record issue selection, exclusions, PR links, reviews, CI, blockers and next steps here; no secrets or private details. Pursue an interview through appropriate hiring channels after accepted work.

## Log
- 2026-12-04: Upstream parent verified; tracking initialized. No new contribution submitted.

## 2026-12-04 — initial screening
- Initial open unassigned issue search identified member-authored #147877, #147642, #143481 and others. Check linked work, contribution policy and CI requirements before selection.
- No implementation or PR submitted; initial scan only.

## 2026-12-04 — cycles 2–4
- CONTRIBUTING.md and AI_POLICY.md require personal understanding/testing, end-to-end evidence, frontend demos or backend regression tests, and AI disclosure. Backend CI does not run on upstream fork PRs; maintainers recreate accepted changes internally. No upstream PR until these gates are met.
- #143481 has related PRs #144095/#143500; #147877 requires internal design decision; #76278 already has a reported implementation and another contributor's claim. #147642 depends on private messaging configuration for validation.
- Screened five additional member-authored candidates via issue timelines: #142214 linked #143892; #136251 linked #140131/#144362/#144366/#144425/#144450; #141359 linked #141376 and requires internal decision; #130324 linked #130335; #126142 explicitly asks contributors to check with team before work. Do not duplicate these or presume unassigned means available. No implementation selected.

## 2026-12-04 — revised workflow
- User removed the maintainer-authorship eligibility restriction; all issue authors may qualify. Repository-specific approval, no duplicate/claimed work, independent PR base, tests and CI gates remain unchanged.
- The hourly schedule is read-only PR status notification; no repository writes, implementation, CI triggers, reviews or tracking updates from the schedule. Implementation, validation and PR creation are separate interactive work.

## 2026-12-04 — PostHog quota candidate
- Community-reported issues eligible. #113981, #99993, #76193 have related PRs #144118/#113992, #100111, #145890/#76796/#87641 respectively. #146519 is open, unassigned, zero comments; report links three closed-unmerged guarded-engine attempts #56654/#109142/#113525. Current frontend/src/initKea.ts blob bad547d2dfd0f086cb6a5ecea746fe02411e17d1 line 410 still calls localStoragePlugin() without explicit engine. #113525 review included bot request for Storybook coverage of new presentational component; actual closure reason not established. Need other closed PR feedback and exact active-overlap check before implementation. Local Chromium browser launches with Playwright but navigation to file and local intercepted HTTP origin both fail ERR_BLOCKED_BY_ADMINISTRATOR; git clone DNS also fails. Browser probe did not run, no app-level reproduction or fix validated. Do not submit duplicate or unvalidated PR; frontend demo required by AI policy. No source changes.

## 2026-12-04 — cycle 16: quota reproduction and prior PR decisions
- Verified #56654, #109142, #113525 closed unmerged. #109142 author explicitly closed saying low incidence and a different fix is preferable. #113525 added eviction and a debug UI; missing browser demo and full typecheck, closure reason not established. Do not resubmit a generic guarded storage engine or automatic deletion without team agreement. Two searches for open PRs with localStorage/quota/pinnedColumns/#146519 returned no results; not exhaustive.
- Current frontend/src/queries/nodes/DataVisualization/dataVisualizationLogic.ts blob 19bdbf4258476084da5ee8a476067773baa8da1d lines 1379–1398 persists pinnedColumns with a per-insight key even when default is empty; lines 2005–2011 also save pinnedColumns to query tableSettings. Investigate whether unnecessary per-instance persistence can be removed without changing dashboard/insight local preferences; this is a design question, not yet a validated patch.
- Actually ran Node 22.16.0 --experimental-webstorage with disposable localstorage file: filled native Node Storage via large/small/tiny writes to quota; bracket assignment to data-visualization-pinned-columns-probe threw QuotaExceededError; existing preference remained readable. Confirms primitive failure, not real browser or Kea integration. git ls-remote still DNS blocked; pnpm absent. No code patch or upstream PR. Next: resolve design direction with team or rotate to another issue rather than duplicate rejected approaches.

## 2026-12-04 — cycle 79
- #113981 excluded: active #144118; previous #113992 closed unmerged. #76193 excluded: active #145890; related #76796 and #87641. #99996 excluded: active #121845. #99993 previous #100111 closed stale; reviewer identified root-view validation gap requiring API design decision. #89767 previous #89809 and #95699 closed unmerged. #99991 previous #113716 closed; unresolved parser parity cases.
- #91448 open, unassigned, no comments; previous #95714 closed due to age/unrelated changes (15 files); maintainer welcomed targeted fix. Read current Navigation.scss (blob 5753b78c2c5ae0b3ccf71766ebc564c6339da661), TodayFrame.scss, MainContentColumn.tsx, base.scss and storybook test runner/docs. Preserve storybook-viewport-layout opt-out. Local Chromium/Playwright simplified HTML/CSS reconstruction of relevant grid/flex/height rules: baseline fullscreen body height grew 720 -> 1700; proposed auto-height override same result. Normal and pinned viewport body stayed 720 with internal scrollHeight 1700. Minimal fixture does NOT reproduce reported bug; no fix justified by this experiment. Full actual heatmap story build blocked by git DNS failure and unavailable pnpm. No code changes or upstream PR. Schedule unchanged.

## 2026-12-04 — cycle 92
- #44914/#37748/#49390/#48172 have related PRs; excluded pending detailed state checks. #47876 open, zero comments, exact issue PR search empty; broader search did not surface clearly matching PR. DateFilter.tsx and FixedRangeWithTimePicker.tsx default use24HourFormat=false; DatePicker.tsx also exposes flag. Actual Node Intl.DateTimeFormat probe with hour numeric/minute 2-digit, UTC: en-US h12, en-GB h23, de-DE h23, en-IN h12. Not full UI reproduction; need trace display formatting, locale/user setting contract, callers and targeted tests before fix. pnpm and psql/postgres absent from PATH. Supabase #54614 reporter claimed and open #54615 covers all five attributes, #53141 covers STRICT; excluded. No code or upstream PR, automation unchanged.

## 2026-12-04 — cycle 93
- #47876 continued: existing merged #44872 intentionally introduced opt-in use24HourFormat for log callers, default false for shared DateFilter. dateFilterLogic.ts uses formatDateTime/formatDateTimeRange for trigger labels; datetime.ts formatDateTimeRange hardcodes HH:mm. Current AIObservabilityScene.tsx:110 and redesign/shell/ShellDateRangeHost.tsx:11 omit use24HourFormat. Existing datetime.ts:265–281 formatLocalizedTime resolves browser locale hour cycle and caches format, with malformed locale fallback; reused by recording UI and AI observability TurnTiming. Actual local Node v22.16.0 isolated transcription of helper logic passed 6 locale cases and repeat reads (en-US, en-GB, de-DE, explicit h23/h12 Unicode overrides, invalid locale). This is not actual app/React testing. Global default change could alter intentional caller behavior; narrow explicit 24-hour opt-in at both AI observability callers would align with existing HH:mm trigger, but changes 12-hour user input and is not a general locale-preference fix. Need confirm current UI path and desired contract before submitting; no patch or PR. tsc available, pnpm not found; git ls-remote again failed DNS. No automation changes.

## 2026-12-04 — cycle 117
- #35666: inspected current datasetToActorsQuery.ts (already supplies compare and series), handleTrendsChartClick.tsx, PersonsModal.tsx (renders compare dropdown when multiple options), insight_actors_query_options_runner.py (dispatches Trends/Lifecycle/Funnels only, no Stickiness), and earlier inspected Stickiness actor runner. Candidate requires backend comparison-aware query options and selected period handling. Preserve existing membership/cohort semantics for absent compare and investigate series selection separately before implementation. Actual local Python sqlite3 model: five assertions passed for unfiltered UNION ALL across distinct periods (shared actor duplicated), current-only, previous-only, series isolation, cumulative count predicate. Synthetic fixture only; not actual PostHog/HogQL/ClickHouse tests. Actual git ls-remote failed DNS exit 128; /mnt/data has handoff archive only; pnpm and ClickHouse not on PATH. No product code or upstream PR; competing-PR clearance incomplete. No automation changes.
