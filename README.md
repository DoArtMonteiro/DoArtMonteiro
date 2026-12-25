<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/identity/night-atlas-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/identity/night-atlas-light.svg">
  <img alt="Technology, business and operations: a connected path from problem to system, evidence and outcome" src="assets/identity/night-atlas-light.svg">
</picture>

# Duarte Monteiro

**Technology × Business × Operations**
Industrial Engineering & Management, consulting experience, and independently initiated software and engineering projects.

*Systems for work. Space for play.*

I identify practical problems, build systems around their constraints, and use evidence to make decisions and trade-offs clear.

[Engineering projects](#engineering) · [Games and experiments](#creative-work) · [Project index](#project-index) · [GitHub activity](#activity)

## Engineering

### [Autonomous Systems V&V Lab](https://github.com/DoArtMonteiro/autonomous-systems-vv-lab)

Repeatable simulation and verification for autonomous missions. The system separates controller observations from verified state, was built to replay seeded faults, and checks event traces with a separate verifier. New runs, replays and benchmarks are suspended in the current version.

[![Simplified V&V flow: scenario and true state, simulator, controller and actuator model, then separate verification](assets/diagrams/vv-overview.svg)](assets/diagrams/vv-architecture.svg)

- **Status:** M9, M9.1 and M11 to M18 are merged in main. [Studio 0.29.0](https://github.com/DoArtMonteiro/autonomous-systems-vv-lab/releases/tag/v0.29.0) is a pre-release (25 December 2026): it opens and analyses recorded runs and adds Horizonte, a recreational simulator that produces no evidence. Both Studio and the lab's own simulators refuse to start, replay or recompute scientific runs in this version, and live sessions are untested in the package. Owner acceptance is still pending. The M10.0 design is merged; the M10 implementation ([PR #15](https://github.com/DoArtMonteiro/autonomous-systems-vv-lab/pull/15)) was closed without merge.
- **Evidence:** The public results report records 780 M9 runs and 1,050 M9.1 runs. The raw campaign outputs are not in public main, so these remain project-reported totals. [M9 CI checks](https://github.com/DoArtMonteiro/autonomous-systems-vv-lab/actions/runs/40852112731) passed Linux and Windows.
- **Explore:** [Full architecture diagram](assets/diagrams/vv-architecture.svg) · [M9 results](https://github.com/DoArtMonteiro/autonomous-systems-vv-lab/blob/main/docs/m9-powered-landing.md) · [Reproduction guide](https://github.com/DoArtMonteiro/autonomous-systems-vv-lab/blob/main/docs/reproducibility.md) · [M9 integration, PR #12](https://github.com/DoArtMonteiro/autonomous-systems-vv-lab/pull/12) · [M10.0 design, PR #13](https://github.com/DoArtMonteiro/autonomous-systems-vv-lab/pull/13)

### [JARVIS / Donna](https://github.com/DoArtMonteiro/jarvis)

A local assistant runtime with a Rust policy core, typed tools, scoped approvals and an OS-isolated worker. Donna is its desktop client; a separate Windows Session Agent handles approved clipboard writes.

[![Simplified JARVIS trust boundaries: Donna and CLI, Rust policy core, isolated worker, and bounded tools](assets/diagrams/jarvis-overview.svg)](assets/diagrams/jarvis-architecture.svg)

- **Status:** Local prototype. M7 reliability and privacy work and Donna Experience V1 are merged in main. It is not a general autonomous assistant.
- **Engineering focus:** The Core owns policy, approvals, durable state and tool execution. The worker cannot grant itself permissions. Windows privacy boundaries and known gaps are documented.
- **Explore:** [Full architecture diagram](assets/diagrams/jarvis-architecture.svg) · [Threat model](https://github.com/DoArtMonteiro/jarvis/blob/main/docs/threat-model.md) · [Windows validation](https://github.com/DoArtMonteiro/jarvis/blob/main/docs/windows-validation.md)

### [WildfireWatch](https://github.com/DoArtMonteiro/wildfire-watch)

A map of sampled NASA FIRMS thermal observations, with source provenance and feed-health reporting.

[![WildfireWatch data flow from NASA FIRMS observations through ingestion and freshness checks to the map](assets/diagrams/wildfirewatch-overview.svg)](assets/diagrams/wildfirewatch-dataflow.svg)

- **Status:** Completed project. The satellite feed it used ended in November 2026; the map shows its 4 November 2026 snapshot.
- **Limit:** A thermal detection is not a confirmed fire. Freshness, derived estimates and unknown operational status remain distinct.
- **Explore:** [Map](https://wildfire-watch.duartemonteiro.workers.dev) · [Full data-flow diagram](assets/diagrams/wildfirewatch-dataflow.svg) · [Data and operations](https://github.com/DoArtMonteiro/wildfire-watch/blob/main/README.md)

### [CallBrief](https://github.com/DoArtMonteiro/callbrief)

A local Python prototype for funding-opportunity research and evidence-linked eligibility checks. Source facts, organisation profiles and explicit rules remain separate; missing or unsupported evidence stays uncertain.

[![CallBrief workflow from selected public sources through a provenance-aware catalogue and explicit rules to an evidence-linked assessment](assets/diagrams/callbrief-workflow.svg)](assets/diagrams/callbrief-workflow.svg)

- **Status:** The public main branch is a command-line prototype. The approved desktop-first product direction is not implemented as an application.
- **Evidence:** The 59-query development evaluation uses manually prepared labels that were not independently reviewed. It does not establish production accuracy or predict funding outcomes. Some source-reuse conditions still need confirmation.
- **Explore:** [Evaluation and current scope](https://github.com/DoArtMonteiro/callbrief/blob/main/README.md) · [Source coverage and reuse limits](https://github.com/DoArtMonteiro/callbrief/blob/main/README.md#current-source-coverage)

## Creative work

### [Atlas Arcade](https://github.com/DoArtMonteiro/atlas-arcade)

A browser arcade of geography games built around quick rounds and varied ways to explore places and data.

- **Status:** Public demo.
- **Limit:** Scores are not server-verified, so the leaderboard is not an authoritative competitive record.
- **Explore:** [Play Atlas Arcade](https://atlasarcade.app) · [Browse the source](https://github.com/DoArtMonteiro/atlas-arcade)

### [Murdoku / Alibi](https://github.com/DoArtMonteiro/murdoku)

A deduction game where witness clues constrain suspect positions on a house map until only the suspect left with the victim can be accused.

[![Alibi puzzle logic: read witness clues, place each suspect in a unique row and column, then identify who remains with the victim](assets/diagrams/alibi-puzzle-flow.svg)](https://murdoku.duartemonteiro.workers.dev)

- **Product name:** Alibi. **Source repository:** Murdoku.
- **Explore:** [Play Alibi](https://murdoku.duartemonteiro.workers.dev) · [Browse the source](https://github.com/DoArtMonteiro/murdoku)

### [OMNIQUIZ](https://github.com/DoArtMonteiro/omniquiz)

A free, account-free browser trivia game where uncommon recognised answers score more. Four modes and themed packs share a deterministic scoring engine; the answer atlas stays server-side.

[Play the live demo](https://omniquiz.duartemonteiro.workers.dev)

[![Real OmniQuiz desktop landing page showing the deep-sea world and game modes](https://raw.githubusercontent.com/DoArtMonteiro/omniquiz/58c32098173cdd7b4f0d72e27f0d128f40e66efd/docs/screenshots/landing-desktop.jpg)](https://omniquiz.duartemonteiro.workers.dev)

## Project index

**Engineering:** [Autonomous Systems V&V Lab](https://github.com/DoArtMonteiro/autonomous-systems-vv-lab) · [JARVIS / Donna](https://github.com/DoArtMonteiro/jarvis) · [WildfireWatch](https://github.com/DoArtMonteiro/wildfire-watch) · [CallBrief](https://github.com/DoArtMonteiro/callbrief)

**Games:** [Atlas Arcade](https://github.com/DoArtMonteiro/atlas-arcade) · [Murdoku / Alibi](https://github.com/DoArtMonteiro/murdoku) · [OmniQuiz](https://github.com/DoArtMonteiro/omniquiz)

**Other experiments:** [Roundcraft](https://github.com/DoArtMonteiro/roundcraft)

## Activity

The map below uses GitHub's public contribution calendar and refreshes daily from GraphQL. The query does not request private or restricted-contribution fields. The separate eight-repository commit calendar is a public engineering-activity metric, not GitHub's account total.

[![Living portfolio refresh](https://github.com/DoArtMonteiro/DoArtMonteiro/actions/workflows/living-portfolio-refresh.yml/badge.svg?branch=main)](https://github.com/DoArtMonteiro/DoArtMonteiro/actions/workflows/living-portfolio-refresh.yml?query=branch%3Amain)

The map and project dashboard load from the published `portfolio-assets` branch. Each refresh records its source-through date and provenance. Treat the data as stale after 36 hours without a successful run; the workflow badge links to its status and history.

<picture>
  <source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: no-preference)" srcset="https://raw.githubusercontent.com/DoArtMonteiro/DoArtMonteiro/portfolio-assets/current/github-calendar/live/calendar-dark-animated.gif">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/DoArtMonteiro/DoArtMonteiro/portfolio-assets/current/github-calendar/live/calendar-dark.svg">
  <source media="(prefers-color-scheme: light) and (prefers-reduced-motion: no-preference)" srcset="https://raw.githubusercontent.com/DoArtMonteiro/DoArtMonteiro/portfolio-assets/current/github-calendar/live/calendar-light-animated.gif">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/DoArtMonteiro/DoArtMonteiro/portfolio-assets/current/github-calendar/live/calendar-light.svg">
  <img alt="Isometric calendar of public GitHub contributions over the latest 365 days; exact daily counts and zero days are available in the accessible view" src="https://raw.githubusercontent.com/DoArtMonteiro/DoArtMonteiro/portfolio-assets/current/github-calendar/live/calendar-light.svg">
</picture>

[Accessible 2D calendar](https://raw.githubusercontent.com/DoArtMonteiro/DoArtMonteiro/portfolio-assets/current/github-calendar/live/calendar-accessible.svg) · [Daily counts CSV](https://raw.githubusercontent.com/DoArtMonteiro/DoArtMonteiro/portfolio-assets/current/github-calendar/live/calendar-normalized.csv) · [Refresh metadata](https://raw.githubusercontent.com/DoArtMonteiro/DoArtMonteiro/portfolio-assets/current.json) · [Data provenance](https://raw.githubusercontent.com/DoArtMonteiro/DoArtMonteiro/portfolio-assets/current/provenance.json)

The separate [eight-repository commit calendar](https://raw.githubusercontent.com/DoArtMonteiro/DoArtMonteiro/portfolio-assets/current/calendar/live/calendar-light.svg) · [dark version](https://raw.githubusercontent.com/DoArtMonteiro/DoArtMonteiro/portfolio-assets/current/calendar/live/calendar-dark.svg) · [daily counts](https://raw.githubusercontent.com/DoArtMonteiro/DoArtMonteiro/portfolio-assets/current/calendar/live/calendar-normalized.csv) counts distinct public commits in the selected repositories.

<picture>
  <source media="(max-width: 480px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/DoArtMonteiro/DoArtMonteiro/portfolio-assets/current/projects/projects-dashboard-mobile-dark.svg">
  <source media="(max-width: 480px) and (prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/DoArtMonteiro/DoArtMonteiro/portfolio-assets/current/projects/projects-dashboard-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/DoArtMonteiro/DoArtMonteiro/portfolio-assets/current/projects/projects-dashboard-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/DoArtMonteiro/DoArtMonteiro/portfolio-assets/current/projects/projects-dashboard-light.svg">
  <img alt="Activity dashboard for eight selected public repositories; the linked report below provides repository links and the full timeline" src="https://raw.githubusercontent.com/DoArtMonteiro/DoArtMonteiro/portfolio-assets/current/projects/projects-dashboard-mobile-light.svg">
</picture>

[Full project activity report](https://raw.githubusercontent.com/DoArtMonteiro/DoArtMonteiro/portfolio-assets/current/projects/projects-activity.md) · [Project activity data](https://raw.githubusercontent.com/DoArtMonteiro/DoArtMonteiro/portfolio-assets/current/projects/projects-activity.json)

The refresh workflow publishes current contribution and project-activity visuals to a dedicated asset branch. If a refresh fails, the previous snapshot remains visible with its source-through date; treat it as stale after 36 hours. Neither view measures work quality or business impact. Data sources, permissions and recovery steps are described in the [living portfolio guide](docs/living-portfolio.md).

## Toolkit and contact

- **Systems and verification:** Rust, Python, simulation and automated checks.
- **Product engineering:** TypeScript, Next.js and Supabase.
- **Delivery:** GitHub Actions and Cloudflare Workers.
- **Contact:** [GitHub profile](https://github.com/DoArtMonteiro).
