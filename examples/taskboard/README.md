# Worked example: Taskboard

A minimal, fictional web app example showing how `product-map.json`, a spec-blind charter, and a
fold work together with the scripts in `skills/heat-map-system-testing/scripts/`.

## What is in this folder

- [`product-map.json`](product-map.json) — a 13-node (7-leaf) product heat map mid-campaign. It
  illustrates all four heat states (`hot`, `unknown`, `warm`, `cold`), parent heat rollup, a leaf
  held at `warm` despite `dryStreak: 2` because its `data-integrity` quality has not been probed
  yet (`control:new-task-input`), a parked known bug (`control:task-card-menu`), and a sibling
  `heatOverride` for a generalised finding (`control:export-json`).
- [`sample-charter.md`](sample-charter.md) — what the map driver sends to the spec-blind hunter
  versus what stays private in the driver's run log.
- [`sample-fold.json`](sample-fold.json) — the fold produced after the hunter finishes
  `hunt:2026-09-21-c2`: one new bug on `control:import-json` and clean probes that cool
  `control:new-task-input` and `control:theme-toggle` to `cold`.

## Try the scripts on a temp copy

Run these commands from the repository root (Node.js only, zero dependencies):

```sh
cp examples/taskboard/product-map.json /tmp/taskboard-map.json
node skills/heat-map-system-testing/scripts/validate-map.mjs /tmp/taskboard-map.json
node skills/heat-map-system-testing/scripts/update-map.mjs /tmp/taskboard-map.json examples/taskboard/sample-fold.json
node skills/heat-map-system-testing/scripts/validate-map.mjs /tmp/taskboard-map.json
```

Running `update-map.mjs` a second time with the same `sample-fold.json` fails cleanly without
modifying the map, because `hunt:2026-09-21-c2` is already recorded in `folded`.
