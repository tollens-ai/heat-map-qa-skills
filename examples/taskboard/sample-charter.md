# Sample charter handoff (`2026-09-21-c2`)

This shows the separation between what the **map driver** sends to the spec-blind **hunter** and
what the map driver keeps in its own `product-map.log.md`.

## Sent to the hunter (no map, no node ids, no heat reasoning)

- **Charter id:** `2026-09-21-c2`
- **Build:** commit `a1b2c3d` (`npm run build && npm run preview` -> `http://localhost:4173`)
- **User story:** As a Taskboard user migrating my tasks from another device, I want to add a few
  tasks, switch my display preference, and bring in an existing JSON backup — including a broken
  file — so that I do not lose the work already on my board.
- **Angle:** Check **User expectations** and **Claims** around backup recovery and persistence:
  create tasks with long or special-character titles, reload immediately to verify nothing is lost,
  try switching display theme at narrow and wide viewports, and try importing both a valid and a
  truncated JSON file.
- **Known bugs:** Check the project bug tracker before reporting so you report only new issues.
- **Report path:** `./hunt-2026-09-21-c2.md` (inside your working tree).
- **Fences:** Use only the running app, README, and user-facing help. Do not read source code,
  specs, tests, product maps, run logs, or earlier hunt reports.

## Kept only in the map driver's run log (`product-map.log.md`)

- **Targets:** `control:import-json` (`unknown`, open `charterIdeas` item), `control:new-task-input`
  (`warm`, `dryStreak=2` with un-probed `data-integrity`), `control:theme-toggle` (`warm`,
  `dryStreak=1` with un-probed `platform`).
- **Why this area:** `control:task-card-menu` and `control:export-json` are parked on unfixed
  `BUG-42`; `control:import-json` is the highest-risk unwalked `data-integrity` control, and
  pairing it with two warm leaves lets us probe their remaining facets in one realistic flow.
