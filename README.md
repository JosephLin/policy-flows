# Policy Flows

No live demo: the public GitHub Pages site (josephlin.github.io/policy-flows) was
taken down on 2026-11-28. Run it locally (below).

A prototype of an info-view map for a city's policy platform, modeled on the
resource overlays in SimCity and Cities: Skylines. Each policy is a hex island, and
a resource bar picks one network (staff, data, know-how, care, access, space and
supply). The rest of the city goes gray while that resource's lanes animate between
the islands that send and receive it.

The island layout and the from→to flows were re-described from the public
structure of [puma.taipei/heart-island](https://puma.taipei/heart-island), which
shows the same flows as walkers in a 3D diorama. The six resource groups and all
the wording here are ours (see `data.js`).

There are two views over the same data and side panel (`ui.js`):

- `index.html` / `scene.js`: a 3D diorama in Three.js (pinned on jsDelivr via an
  import map). Everything is procedural and original:
  - Islands, roads and bridges.
  - 36 policy items as small models from `landmarks.js`. Pointing at one names its
    policy.
  - Lanes arc between islands, and people carrying resource-colored crates walk
    each lane's route, dressed for their flow.
  - `env.js` draws the surroundings: sky, a shader sea with live ripples and
    lapping foam, the hills of the basin, clouds, boats and wind turbines.
  - The bar's 人物, 箭頭 and 夜晚 toggles show carriers, arcs and a moonlit night
    with lit windows and lamps.
  - On load, the map tours the six resources until the viewer interacts.
- `flat.html` / `flat.js`: the original flat SVG hex map, also the fallback when
  WebGL is unavailable.

`ROADMAP.md` has the dated history and next steps, and `docs/milestones/` has
before/after screenshots of every milestone. `CLAUDE.md` covers how to work on it.

There's no build step. Run `python3 serve.py`, then open http://localhost:5178. Any
static server works, but this one disables browser caching, so edits show on reload.

## Hosting

Not hosted. From 2026-10-23 to 2026-11-28, GitHub Pages served the repo root of
`main` as-is (`.nojekyll` stops Jekyll from processing the files). Pages is now
turned off; to bring the demo back, re-enable it in the repo settings with source
`main` / root. Changes still go through a branch and PR. `build_artifact.py` is only for the private
claude.ai artifact copy, which was published once early on and isn't kept in sync.
