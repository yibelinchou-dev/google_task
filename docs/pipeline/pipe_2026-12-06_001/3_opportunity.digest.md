# Stage 3 — User Research 摘要

**Pipeline**: `pipe_2026-12-06_001`  
**Researched**: 2026-12-06T01:42:13Z  
**Recommendation**: **VALIDATE** (confidence: medium)

## Multi-list task manager for Google Tasks refugees

> Give power users with many lists fast list switching, archive/search, calendar sync, and painless migration off Google Tasks iOS regressions.

## 市场规模

- **TAM**: $5,000,000,000
- **SAM**: $800,000,000
- **SOM** (realistic Y1): $15,000,000

## 目标用户

### Longtime Google Tasks power user (many lists)

Pain 8/10 · WTP 7/10 · ~500,000 people

- "I need to find a new now because this is no longer efficient"
- "I absolutely despise that the little hamburger menu was taken away to flip through the many lists I have"

### Multi-list iPad/iPhone task switcher

Pain 7/10 · WTP 6/10 · ~800,000 people

- "Where is the list of categories that used to be in the lower left hand menu button?"
- "Now I'm sitting like an idiot tapping the bottle middle of the ipad screen where the button was"

### Archive/search refugee

Pain 7/10 · WTP 6/10 · ~600,000 people

- "Browser version works better because you can key word search, but not in the app"
- "Neither version let you archive completed tasks for future reference"

## 现有方案 & 弱点

| 方案 | 定价 | 主要弱点 |
|------|------|----------|
| Todoist | $0–$5/user/mo (Pro) | Migration of many Google Tasks lists still frictionful · Not positioned as Google Tasks replacement with one-click import |
| Apple Reminders / Things 3 | Free / $49.99 one-time | Reminders weaker for many-list power workflows · Things is Apple-only and weaker Google Calendar parity for all users |
| gTasks (third-party Google Tasks client) | Freemium / IAP | Still depends on Google Tasks backend and API limits · Does not solve Google removing features server-side |

## 产品假设

MVP in 6–8 weeks: iOS-first task app with hierarchical/multi-list sidebar (restore removed hamburger UX), full-text search, archive with timestamps, Google Tasks import + Google Calendar recurring sync, and a migration concierge checklist. Lead with App Store reviews citing list-menu regression and explicit switch intent; charge $4–8/mo or $40/yr for power-user sync. Product short name: TaskRefuge.

## Commercial Assessment (V2)

**Opportunity Score**: **3360** (high)  · formula: Pain × Frequency × ROI × SwitchingWill × Buyer × Persistence ÷ Competition ÷ WorkaroundQuality

| Dimension | Score | Notes |
|-----------|------:|-------|
| Pain | 8/10 | |
| Frequency | 8/10 | |
| ROI / Economic Impact | 5/10 | Primarily daily friction minutes for multi-list navigation and broken recurring  |
| Switching willingness | 7/10 | cost=7/10 |
| Buyer exists | 8/10 | buyer: Same individual on personal App Store / subscription card |
| Persistence | 6/10 | unknown / platform |
| Competition (÷) | 8/10 | |
| Workaround quality (÷) | 4/10 | satisfaction=3/10 |

### Switching Cost Breakdown

Data migration 8 · Learning 4 · Team 3 · Ecosystem 7 · Sunk cost 8

Long list histories and personal reference data create high sunk cost and Google ecosystem lock-in; learning curve for another task app is moderate if import works. Prefill suggested switching_willingness=1 (missed switch phrase) — overridden to 7 from explicit 'find a new now' quote.

### Workarounds Users Already Use

- Horizontal scrolling across many lists
- Using browser Google Tasks for search
- Third-party clients like gTasks still on Google backend
- Manual move to Todoist/Things/Reminders

Workarounds are clumsy; browser search helps but mobile regressions remain; gTasks does not remove Google dependency.

### Buyer Mapping

- **User**: Individual power user living in Google Tasks daily
- **Beneficiary**: Same individual (personal productivity / reference system)
- **Buyer**: Same individual on personal App Store / subscription card
- **Champion**: Longtime user publicly writing 1★ switch-intent reviews

## External Signals (Phase 2c)

**Mode**: broad · cluster `misc@google_tasks_get_things_done`

**GitHub persistence prefill**: 7/10 — unknown / Cluster persistence_hint=structural; no GitHub lifecycle data.

**Suggested scores (heuristic)**: switching=1 workaround÷=1 persistence=7


## Confidence Basis

- Sources: 1 · Products: 1 · Cross-run: True
- Switch intent present: True
- WTP signal present: False
- Rationale: Ten App Store reviews on Google Tasks share multi-list UX regression and switch language; cluster also appeared in pipe_2026-11-01_001. Still one store/one product—medium confidence, validate not build+high. GitHub unavailable this run due to unauthenticated rate limit.

## Evidence Ledger

### [high] Hamburger/list navigation regression creates explicit switch intent among multi-list users.

- `app_store` · Google Tasks: "I need to find a new now because this is no longer efficient"
- `app_store` · Google Tasks: "I absolutely despise that the little hamburger menu was taken away to flip through the many lists I have"

Assumptions:
- Users will pay for import+better list UX rather than wait for Google to restore the menu.

### [medium] List/category menu removal is perceived as a downgrade versus prior muscle memory.

- `app_store` · Google Tasks: "Where is the list of categories that used to be in the lower left hand menu button?- where have they gone with the new version"

Assumptions:
- Restoring sidebar UX is enough differentiation versus Todoist for refugees.

### [medium] Missing in-app search and archive keeps Completed lists congested versus the browser experience.

- `app_store` · Google Tasks: "Browser version works better because you can key word search, but not in the app"
- `app_store` · Google Tasks: "Neither version let you archive completed tasks for future reference"

Assumptions:
- Search+archive are table-stakes for paid power users.

### [medium] Recurring tasks failing to sync to Google Calendar across updates deepens lock-in frustration.

- `app_store` · Google Tasks: "There have been 2 updates and this issue still hasn’t been fixed. How do I put in an actual support ticket?"

Assumptions:
- Reliable calendar sync is a Pro conversion lever.

## Unsupported Assumptions

- A new indie task app can win paid conversions against Todoist/Things solely on list UX.
- Google will not restore the multi-list dropdown within one release cycle.
- Users will trust an indie with long-lived personal reference data.

## Validation Required

1. **[high] Message 30 Google Tasks 1★ reviewers who mention lists/hamburger/switch; offer free guided import + $39/yr founding plan waitlist.** — ≥8 reply; ≥5 join waitlist; ≥3 complete import trial.
2. **[high] Ship clickable prototype of multi-list sidebar + search/archive; 5 moderated usability tests with 20+ list users.** — ≥4/5 say they would switch within 30 days if import works.

## 研究结论

Dec 6 fullest-available rescan (HN+App Store live; GitHub rate-limited unauthenticated 403; PH/Reddit skipped—no tokens) again yields a Google Tasks App Store echo: 10 of 14 merged posts sit in misc@google_tasks_get_things_done, citing multi-list nav regressions, missing archive/search, calendar sync breaks, Duo parity, and explicit switch intent. Stage2 green (≥200): 2 items (324 multi-list, 280 list-menu downgrade). HN top thread is Microsoft support lockout (ICE 168) — acute but poor indie ease. Caveats: single-product App Store dominance (enricher flags single_source_echo), crowded task market, Google may restore UI, high switching cost of long list histories. Cross-run: same Tasks refugee theme as pipe_2026-11-01_001 / 10-30. Next: interview switch-intent reviewers and test paid import waitlist before build.
