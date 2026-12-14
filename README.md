# Heat-Map QA Skills

Standalone agent skills for running **heat-map-driven system testing** and **spec-blind exploratory
QA sessions** — completely standalone, with no Tollens installation or account required.

> **Status: early sketch — not yet fully tested.** This standalone pack is published early so the
> method and file formats are open and inspectable. Its real-world evidence so far comes from one
> Electron desktop prototype run; it has **not** yet been tested on web apps, CLIs, APIs, or across
> agent runtimes. Read [Status and known limits](#status-and-known-limits) before relying on it.

## What heat-map QA is

Unit and component tests check what you thought to assert. System testing runs the built product as
real users do, to find interaction defects, cross-component failures, discoverability problems, and
gaps between intent and behaviour.

In this method, a living **product risk heat map** (`product-map.json`) directs every session:

- The product is decomposed into a tree of **surface → panel → control**, tagged selectively with
  SFDIPOT `dimensions` (`data`, `interfaces`, `platform`, `operations`, `time`) and any project
  `qualities` (such as `security`, `accessibility`, `data-integrity`).
- **Coverage means facets probed, not buttons walked.** A control clicked once has had its function
  tried, not its data boundaries, persistence across relaunch, or modes.
- Each leaf carries live yield state (`traversals`, `bugsFound`, `dryStreak`, `probed`, `heat`:
  `unknown`, `hot`, `warm`, `cold`), updated mechanically by a dependency-free Node script with
  replay protection.
- Charters come from the hottest and most productive risk veins; every hunt report, product change,
  landed fix, and outside bug report folds back into the map.
- Testing stops on a **judged dry declaration** when no risk area remains worth a charter and
  results have asymptoted across several turns — not on an arbitrary pass count.

## Why two roles matter

A single agent that holds the product map, reads the source code, and also clicks through the app
cannot judge whether a real first-time user would ever find a control or understand an error. The
pack splits the loop into two roles:

1. **Map driver (`heat-map-system-testing`):** owns the map, may read source, specs, change history,
   and quality strategy, chooses the next charter, folds reports and outside bugs back into the map,
   routes bugs to your bug workflow, and declares the map dry.
2. **Spec-blind hunter (`exploratory-qa-session`):** runs one charter in an isolated agent session
   as a real human or agent user. It must **not** see the map, run log, fold files, earlier hunt
   reports, target node IDs, specs, or source code. It drives realistically (real keystrokes,
   visible controls, real CLI/API calls), proves findings twice, names the violated FEW HICCUPPS
   consistency oracle, and reports what it cleared, what failed, and what remains risky.

Neither role fixes bugs. Findings go to your bug workflow; when a fix lands, the map driver folds
its area as `changed` so heat rises for verification.

## The loop

```text
  Product changes, landed fixes,
  quality strategy, outside bugs
               │
               ▼
  ┌─────────────────────────────┐
  │  heat-map-system-testing    │  Map driver (sees map, specs, source)
  │  • fold changes & bugs      │  • scripts/update-map.mjs
  │  • pick hottest risk vein   │  • scripts/validate-map.mjs
  │  • write goal + angle       │  • scripts/enumerate-ui.mjs
  └──────────────┬──────────────┘
                 │  charter (user story + angle; NO map, NO node IDs)
                 ▼
  ┌─────────────────────────────┐
  │  exploratory-qa-session     │  Spec-blind hunter (isolated session)
  │  • drive as real user/agent │  • scripts/drive-app.mjs (web/Electron)
  │  • prove findings twice     │  • FEW HICCUPPS + newcomer oracle
  │  • stop for a named reason  │  • Bolton & Bach stopping heuristics
  └──────────────┬──────────────┘
                 │  hunt report (findings, what I cleared, next flows)
                 ▼
  ┌─────────────────────────────┐
  │  heat-map-system-testing    │  Fold report -> route bugs -> repeat
  │  until judged dry           │  (asymptote across several clean turns)
  └─────────────────────────────┘
```

## What is in this pack

This pack is intentionally scoped to the **two-role heat-map system-testing loop**. Post-bug
postmortem analysis (bug 2x2 root-cause/escape analysis) and blind testing-method evaluations
(bugs-as-oracles) are separate workflows kept out of this pack so it stays focused and lightweight;
bugs discovered anywhere still fold into `product-map.json` as outside evidence (`walked: false`).

| Component | Path | Purpose |
|---|---|---|
| **Map driver skill** | [`skills/heat-map-system-testing/SKILL.md`](skills/heat-map-system-testing/SKILL.md) | Own the heat map, pick charters, dispatch isolated hunters, fold results, and declare dryness. |
| Map-building guide | [`skills/heat-map-system-testing/references/build-the-map.md`](skills/heat-map-system-testing/references/build-the-map.md) | Build or extend a `surface → panel → control` map for web, Electron, CLI, API, or desktop apps. |
| Map schema | [`skills/heat-map-system-testing/scripts/product-map.schema.json`](skills/heat-map-system-testing/scripts/product-map.schema.json) | JSON Schema (draft-07) for `product-map.json`. |
| Map folder/updater | [`skills/heat-map-system-testing/scripts/update-map.mjs`](skills/heat-map-system-testing/scripts/update-map.mjs) | Fold hunt reports, outside bugs, and product changes; recompute heat atomically with replay protection. Node built-ins only. |
| Map validator | [`skills/heat-map-system-testing/scripts/validate-map.mjs`](skills/heat-map-system-testing/scripts/validate-map.mjs) | Check schema shape, unique IDs, facet tags, leaf/parent heat invariants, and convergence. Node built-ins only. |
| UI enumerator | [`skills/heat-map-system-testing/scripts/enumerate-ui.mjs`](skills/heat-map-system-testing/scripts/enumerate-ui.mjs) | Dump visible interactive affordances and screenshots for web or Electron screens (requires Playwright). |
| **Hunter skill** | [`skills/exploratory-qa-session/SKILL.md`](skills/exploratory-qa-session/SKILL.md) | Run one spec-blind exploratory QA session as human or agent actors and return an evidence-backed report. |
| Techniques & stopping | [`skills/exploratory-qa-session/references/techniques-and-stopping.md`](skills/exploratory-qa-session/references/techniques-and-stopping.md) | Bolton & Bach stopping heuristics, SFDIPOT/tours/attacks/FAILURE/RIMGEA, and non-web target adaptations. |
| App driver | [`skills/exploratory-qa-session/scripts/drive-app.mjs`](skills/exploratory-qa-session/scripts/drive-app.mjs) | Thin Playwright launch-and-screenshot helper for web URLs and Electron apps (requires Playwright). |

## Worked example

See [`examples/taskboard/`](examples/taskboard/README.md) for a small 13-node (7-leaf) product heat
map, a sample hunter charter versus private run log, and a sample fold.

You can smoke-test the shipped Node scripts immediately on a temporary copy (no dependencies
needed):

```sh
cp examples/taskboard/product-map.json /tmp/taskboard-map.json
node skills/heat-map-system-testing/scripts/validate-map.mjs /tmp/taskboard-map.json
node skills/heat-map-system-testing/scripts/update-map.mjs /tmp/taskboard-map.json examples/taskboard/sample-fold.json
node skills/heat-map-system-testing/scripts/validate-map.mjs /tmp/taskboard-map.json
```

Running `update-map.mjs` a second time with the same fold refuses it cleanly because the evidence ref
is already in `folded`.

## Install

### Claude Code plugin

Add the marketplace and install the plugin from inside Claude Code:

```text
/plugin marketplace add tollens-ai/heat-map-qa-skills
/plugin install heat-map-qa@tollens-heat-map-qa
```

Invoke the map driver with `/heat-map-qa:heat-map-system-testing` (or `/heat-map-system-testing`)
and the hunter with `/heat-map-qa:exploratory-qa-session` (or `/exploratory-qa-session`).

### Codex CLI / IDE extension

Install both skill directories with the built-in skill installer:

```text
$skill-installer Install skills/heat-map-system-testing and skills/exploratory-qa-session from the GitHub repository tollens-ai/heat-map-qa-skills.
```

Then invoke `$heat-map-system-testing` for the map driver or `$exploratory-qa-session` for a single
exploratory session.

### Generic `SKILL.md` agents (Cursor, OpenCode, and others)

Copy both folders under [`skills/`](skills/) into your agent's skills directory:

- `skills/heat-map-system-testing/`
- `skills/exploratory-qa-session/`

Both skills are self-contained Markdown plus standard Node.js scripts (Node 18+ for `update-map.mjs`
and `validate-map.mjs`; Playwright installed in your target project only if you use
`enumerate-ui.mjs` or `drive-app.mjs`).

## Status and known limits

**This pack is an early sketch and is not yet fully tested.** Here is the exact state of evidence
today:

- **What has been tried:** the core heat-map loop and hunter workflow were exercised on one Electron
  desktop prototype (including a five-turn campaign on a 102-node / 81-leaf map where `data` and
  `time` tags steered findings and persistence checks, and an audited blind rediscovery pass against
  five held-out user-found bugs that found 3/5 across two approaches, judged inconclusive because no
  target was pre-registered). The Node map scripts (`update-map.mjs` and `validate-map.mjs`) have
  been smoke-tested against the worked example in [`examples/taskboard/`](examples/taskboard/).
- **What is not yet tested:**
  - Web apps, CLIs, APIs, non-Electron desktop apps, mobile apps, docs/skills, and agent actors.
  - Cross-runtime behaviour across Claude Code, Codex, Cursor, and other `SKILL.md` agents.
  - Behavioural comparison against unguided exploratory testing.
  - Headless browser limits: Playwright headless harnesses cannot exercise some real-display
    interactions (for example native drag-resize); `exploratory-qa-session` instructs hunters to
    report those under "Not tested".
- **Isolation depends on your runtime:** the hunter's discoverability oracle depends on keeping the
  map directory outside the hunter's working tree (and read-denied where supported). If your agent
  runtime cannot isolate subagents, log that discoverability verdicts are compromised.

## Optional connections

Heat-Map QA Skills works completely on its own. It also connects cleanly with sibling
[`tollens-ai`](https://github.com/tollens-ai) skill packs when you use them:

- **[`tollens-ai/quality-strategy-skills`](https://github.com/tollens-ai/quality-strategy-skills)** —
  supplies the stakeholder quality priorities you can record in top-level `qualities` on
  `product-map.json`, so heat tracks quality risk as well as product surfaces.
- **[`tollens-ai/actually-good-qa-skills`](https://github.com/tollens-ai/actually-good-qa-skills)** —
  portable exploratory QA tester skills from Tollens for deeper standalone exploratory testing.

## Credits

The testing framework builds on **James Bach** and **Michael Bolton** (Rapid Software Testing,
SFDIPOT / HTSM, FEW HICCUPPS, SBTM, stopping heuristics) and **Cem Kaner**, **Michael D. Kelly**,
**Ben Simo**, **Elisabeth Hendrickson**, **James Lyndsay**, **Dale Emery**, and **Joe Harter**.
Heat-map system testing method and skills by **Yanqing Cheng**. See [`NOTICE.md`](NOTICE.md) for
full attribution.

## Feedback

Concrete field reports — especially from trying this pack on a web app, CLI, API, or different agent
runtime — are welcome via
[GitHub issues](https://github.com/tollens-ai/heat-map-qa-skills/issues). Please do not include
private project data, credentials, or internal transcripts in public issues.

## License

[MIT License](LICENSE).
