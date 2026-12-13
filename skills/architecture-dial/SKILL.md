---
name: architecture-dial
description: >-
  Build an interactive radial "dial" view of a system's architecture: every
  component on a ring grouped into arcs by zone, flows drawn as bundled
  chords through the middle, drill-down from areas to components, a focus
  view of one component's neighbourhood, flow tracing and a step-by-step
  journey player. Plain SVG, deterministic layout from data, no chart
  library. Use when someone asks for an architecture diagram, service map,
  dependency or data-flow view, threat-model view, or a visual of how their
  services, queues, datastores and partners talk to each other, especially
  one generated from a service catalogue, IaC, OpenAPI specs or an event
  catalogue rather than drawn by hand.
---

# Architecture dial: a radial view of a system's components and flows

This is a build spec. Read it end to end before starting, and work with
access to the repository and to whatever describes the system (service
catalogue, architecture docs, IaC, OpenAPI specs, event catalogue). It is
domain-neutral: the first job is to map *this* system onto the abstract
model in §1, and only then build.

## 0. Your role and the goal

You are building an interactive **radial architecture view** ("the dial") for this team's system. It shows every
component on a ring, grouped into arcs by zone, with the flows between them drawn as curves through the middle. You can
drill down from areas to components, focus on one component to see its neighbourhood as a small left-to-right diagram,
follow one flow end to end, and play an ordered journey (a business process) step by step.

The dial is a **viewer**, not an editor: nothing is dragged into place by hand. Every position comes from the data,
using deterministic algorithms, so the same data always gives the same drawing.

Work in this order and don't skip steps:

1. **Discover and map** the team's domain onto the abstract model in §1. Write the mapping down (a table) and show it to
   the person before you write rendering code. Ask when something doesn't map cleanly. Don't invent data.
2. **Build the data file** (§2) from real sources, with a citation for every record.
3. **Build the pure functions** (§3) with unit tests.
4. **Build the renderer** (§4 to §9) in milestones (§12), checking each one in a browser.

## 1. The abstract model (map the team's world onto this)

| Abstract concept | What it is | Typical examples (pick what fits *this* team) |
|---|---|---|
| **Component** (a node on the ring) | Something that sends or receives a flow | Microservice, job, gateway, message broker, database, cache, secret store, external partner, client app |
| **Component type** | Decides only the node's stroke colour | `service`, `client-app`, `job`, `gateway`, `broker`, `datastore`, `cache`, `secret-store`, `external-system` |
| **Part** (`part_of`) | A sub-component that is drawn as its parent | A module inside a service, a topic consumer inside an app |
| **Zone** (a tree, `parent`) | Where a component runs or who controls it. A top-level zone is a big arc; a child zone is a smaller, dashed arc inside it | Cloud account / cluster / namespace, trust boundary, network segment, third-party SaaS, the internet |
| **Area** | A coarse grouping for the first level of drill-down (5 to 8 of them). Derived by **rules** from ownership, top zone and type, never from a hand-kept list of names | "Our platform", "Shared platform", "Partner systems", "Customer apps", "Other" |
| **Owner** | The team or teams that own a component | Team slugs |
| **Flow** (an edge) | One directed interaction from caller to receiver, optionally through intermediaries (`via`) | HTTP call through an API gateway, Kafka publish/consume, DB read/write, webhook, file drop |
| **Flow quality ("tone")** | One attribute per flow that is drawn as **line style**. Pick the single dimension that matters most for this team | Threat modelling: evidence + authentication. Others: SLO health, encryption in transit, ownership clarity, deprecation status |
| **Annotation** | Things attached to a component that are counted and coloured by severity | Open findings, incidents, alerts, tech-debt tickets, failing checks |
| **Journey** | An ordered list of flows that tell one business process, each step with a short note | "Customer onboarding", "Payment from initiation to settlement" |
| **Store / table** (optional) | Data stores a component owns and their tables, with a sensitivity flag | Postgres schemas and tables, Mongo collections, flagged when they hold personal data |

**Tone for a threat-modelling view, as a worked example** (adapt it to your dimension; keep it to four values):

- `red`: the flow is weak (no authentication, network-only, or the receiver can't tell who the caller is). Drawn as a
  thick solid red line. This is the one thing the view shouts about.
- `ink`: verified in code, IaC or live config. Solid line.
- `pencil`: only designed (from docs). Dashed line.
- `unk`: not known. Dotted, faint.

A bundle of flows takes one tone: `red` if any flow is red; `unk` only if all are unknown; `ink` if every flow is ink
or unknown; otherwise `pencil`.

## 2. Data contract

One JSON document loaded by the page (build it with a script from your sources; never edit it by hand). Keep these
field names unless the team already has a model; then write an adapter rather than renaming theirs.

```jsonc
{
  "zones":      [{ "id": "zone.x", "name": "…", "parent": "zone.y|null", "perimeter": "short text (optional)" }],
  "components": [{ "id": "svc-a", "name": "…", "type": "service", "zone": "zone.x",
                   "part_of": "svc-b|null", "ownership": ["team-slug"], "tags": [] }],
  "flows":      [{ "id": "flow.a-to-b-orders", "name": "svc-a → svc-b: create order",
                   "from": "svc-a", "to": "svc-b", "via": ["gateway-1"],          // ordered intermediaries
                   "protocol": "https|kafka|grpc|sql|…", "interface": "POST /orders",
                   "summary": "One or two sentences a person can read.",
                   "state": "as-built|as-designed|proposed",                       // or your own tone inputs
                   "auth": { "mechanism": "…", "caller_identity_at_receiver": "per-caller|shared|none|unknown",
                             "enforced_by": ["gateway-1"] } }],
  "annotations":[{ "id": "…", "name": "…", "severity": "critical|high|medium|low", "status": "open|closed",
                   "applies_to": ["svc-a"] }],
  "journeys":   [{ "id": "journey.onboarding", "name": "…",
                   "steps": [{ "flow": "flow.…", "note": "what happens at this step" }], "tables": ["table.…"] }],
  "tables":     [{ "id": "table.orders", "name": "orders", "owner": "svc-b", "store": "postgres", "pii": true }]
}
```

Rules:

- **Ids are stable.** URLs, history and tests depend on them.
- Every record carries a source (file and line at a commit, a doc link, or a dated note). A record you can't source
  doesn't go in; ask instead.
- `rep(id)` = the component a node is drawn as: its `part_of` parent if it has one, else itself. Apply `rep` to every
  flow end and every `via` before you count or draw anything.
- A component appears on the ring only if some flow touches it (as end or via) or it has an open annotation.

## 3. Pure functions (no DOM; unit-test every one)

Keep these in clearly marked blocks (`// rules:begin` … `// rules:end`) so tests can import or extract them. Each takes
everything it needs as arguments.

1. **`areaOf(component)`**: the area rules. Parts follow their parent (with a depth guard). Order matters: ownership
   first, then top zone, then type, then `"other"`.
2. **`tone(flow)`** and **`toneOfAll(tones[])`** as in §1.
3. **`rollup(flows, o)`**: folds flows to the nodes drawn at the current level. Options:
   `{ area(id), rep(id), open(areaId) -> bool, shown(id) -> bool, hops: bool, weak(f), tone(f) }`.
   - A node key is the component id when its area is open, else `"@" + area` (a folded area node).
   - Path = `hops ? [from, ...via, to] : [from, to]`, mapped through `rep`, with hidden nodes removed (their visible
     neighbours join up) and consecutive duplicates removed.
   - Map the path to keys and remove consecutive duplicates again (A → gateway → B, with gateway and B in the same folded
     area, becomes one link).
   - Fewer than two keys left: the flow is "inside" that area. Otherwise each consecutive pair is a link
     `{ k: "a>b", a, b, flows[], red, protocols }`, adding each flow to a link at most once.
   - Returns `{ links, inside, nodes, flows }`; each link gets `tone = toneOfAll(...)`.
4. **`areaStats(flows, o)`**: per area, its components, flows out and in grouped by the other area, flows inside, and
   the count of red flows.
5. **`focusModel(flows, svc, o)`**: the neighbourhood of one component. Every flow with `svc` at one end gives a
   neighbour, with its direction:
   - **left**: neighbours in svc's own area;
   - **right, opened**: neighbours in the one other area the user has opened;
   - **right, folded**: one node per other area.
   - Data stores are taken out here: they go on a separate line *below* the component.
   - Each neighbour keeps `out[]`, `in[]`, `red`, `tone`, `count`. Sort by count descending, then by name; folded areas
     in a fixed area order.
6. **`hopPath(flow, rep)`**: caller → each `via` → receiver as nodes with roles (`caller | via | receiver`) and
   `checks: true` when the node is listed in `auth.enforced_by`, plus the hops between them.
7. **`journeyLine(steps, rep)`**: the journey's components in order of first appearance, one arc per step from
   caller to receiver. Arc `up` when it goes rightwards. Steps between the same two components (either direction) stack
   in `lane` 0, 1, 2… so they never overlap.
8. **`parseDrill(path, query)`**: the URL to the level `{ level: "areas"|"area"|"all", area, select }`, with unknown
   values falling back to `areas`.

## 4. Levels (drill-down)

- **Areas (L0):** one hub per area that has components. Hub radius `min(34, 12 + 3.2·√n)` for `n` components, with the
  count written inside a big hub (radius ≥ 24) or under a small one. Each link is labelled with how many flows it stands
  for (and "· k red"), placed at 30% of its length so the two directions don't overprint.
- **Area (L1):** that area's components on the ring, plus one folded hub (radius 14) for each other area **it actually
  exchanges flows with**.
- **All:** every component (the full dial).
- **Focus:** one component in the middle (§8). **Flow:** one flow end to end. **Journey:** a journey on one line.

Breadcrumbs over the canvas ("Areas › Payments › svc-a"). `Esc` / `Backspace` goes up one level. Every level and focus
state is in the URL (`#/arch/area/<id>`, `#/arch/<componentId>?open=<area>&pick=<key>&flow=<id>&play=<journeyId>`).
A user click pushes a history entry, the browser's Back restores the state without pushing, and a shared link opens the
same view.

## 5. Ring layout (the core algorithm)

**Geometry is computed from all flows, never from the filtered ones, so filters never move a node within a level.**
The layout is cached per level.

### 5.1 Node size and strips

For each component hub:

- `deg` = number of flows (component to component, after `rep`, self-loops dropped) it is an end of.
- Hub radius `r = min(13, 4.5 + 0.85·√deg)`. Draw an inner circle at `0.55·r` in the type colour when `r > 7`.
- **Strips:** small marks laid outward from the ring, one strip per kind that is non-zero, in the order
  `out` (calls out), `in` (called by), `via` (flows passing through), `find` (open annotations). Columns per strip from
  its maximum count `n`: `n ≤ 3 → 1`, `≤ 12 → 2`, `≤ 36 → 3`, else `4`. Pitch `P = 5.6`.
- Hub width on the ring = `max(18, Σ(cols·P) + (strips − 1)·0.9·P)`.

### 5.2 Order on the ring (greedy chaining)

`chain(items, weight(a, b), size(x))`: sort by size descending and take the first. Then, until the pool is empty, take
the item with the highest weight to **either end** of the chain and attach it to that end. Neighbours on the ring are
then the ones that talk most, so curves stay short.

1. Order the **top zones** with `chain`: weight = flows between the two zones, size = components in the zone.
2. Within each top zone, group by child zone (the top zone's own components first, then child zones by id), and order
   each group's hubs with `chain`: weight = flows between the two hubs, size = `deg` (or component count for a folded
   area hub).
3. Gaps before each hub: `6` between hubs, `22` before a new child zone, `46` before a new top zone.

### 5.3 Radii and angles

- `need = Σ(width + gap)`. Hub circle radius `R0 = max(380, need / 2π)` (L0: 330). Curves end on the inner circle
  `R1 = R0 − 150` (L0: `R0 − 100`), where the hubs are drawn.
- Spread the slack evenly: `spare = (2π·R0 − need) / hubCount`. Walking round from `−π/2` (12 o'clock), each hub gets a
  slot `width + spare`; its angle is the slot's middle, and each strip's angle is offset inside the slot by its own
  width.
- Strips start at `R0` and grow outward one row per `P`. The zone arcs go outside the longest strip:
  `RB = R0 + maxRows·P + 18` for child zones, `RZ = RB + 14` for top zones, and the outer bound is `RZ + 26` (used to
  fit the view).
- Each zone arc spans from its first hub's slot start to its last hub's slot end (pad ±0.004 rad).

### 5.4 Labels

- **Hub labels** are radial text just outside `R1 + r + 6`, cut to 24 characters, with a stroke halo in the background
  colour (`paint-order: stroke`). **Turn a label round when it would read upside down:** `cos(angle + cameraRotation) < 0`
  → rotate 180°, put x on the other side, `text-anchor: end`. Recompute only when the flip state changes.
- **Zone names** use a `textPath` on an invisible arc, centred (`startOffset: 50%`). Drop trailing words until the name
  fits the arc (about 8.6 px per character for top zones, 5.6 for child zones, keeping at least two words, never ending
  on "and/the/of"); the full name goes in a tooltip. Flip the arc direction (and move it out by 14) when
  `sin(mid + rotation) > 0.15`, so the text stays upright on the bottom half.

## 6. Flows on the ring (chords)

Draw one path per **link** (bundled pair), not per flow.

- **Endpoints:** `pol(R1 − r − 3, angle)` for each hub.
- **Lanes:** two directions of the same pair take two lanes, offset perpendicular by ±3.2 (sign by ring index order).
- **Across top zones (edge bundling):** a cubic Bézier whose control points are pulled towards each zone's **anchor**,
  the point at the zone arc's middle angle on radius `rr = R1·(0.74 − 0.52·d)`, where `d` is the angular distance
  between the two zones' middles divided by π. Mix each anchor with the straight line at t = 1/3 and 2/3 using `B = 0.8`
  (control = `0.8·anchor + 0.2·linePoint + laneOffset`). Every flow between the same two zones then shares one path and
  reads as a ribbon.
- **Within a zone:** a quadratic curve through the middle angle at radius `R1·(0.84 − 0.55·d)` (`d` = the two hubs'
  angular distance / π), so it stays near the rim.
- **Stroke width** = `0.9 + 0.55·√flowCount`. Arrowhead marker at the end, one marker per tone plus one in the accent.
- **Z-order:** draw weak tones last so red is on top.
- **Hit area:** a transparent copy of the path with stroke width 9 for hover and click.

**Strip marks per hub:** one mark per flow (squares, rotated to the ring angle, side `0.66·P`) or per annotation
(circles, diameter `0.82·P`, coloured by severity). Flows are sorted by tone, annotations by severity. Row `i / cols`,
column centred. A mark's tooltip names the flow or annotation; a click opens it.

**Centre text:** at rest, the number of flows shown in large light type, "flows between N components" under it, and
the red count in the red colour. In an area: the area name, its flow count, how many are inside and how many cross. With
a journey on: "step k of n in <journey>". Scale the centre text with zoom up to 1.4×.

## 7. Interaction on the ring

- **Hover** waits for the pointer to rest (70 ms to enter, 90 ms to leave) and repaints only when the hovered thing
  actually changes. **No opacity transitions** (each one redraws the whole SVG).
- **Lighting rule** (one function, `paintState`): pick the focus in this order: open flow > journey shown > hovered or
  selected link > zone-pair bundle > hovered or selected hub. Links that match get `.hl` (inked ones turn the accent);
  links that don't get `.fade` (opacity 0.04). Hubs at the ends of lit links stay; the others get `.dim` (0.22). The
  zone arcs of the focused hub get `.hot`.
- **Selecting a hub** turns the dial so that hub faces the side panel: target rotation = `−angle`, taking the shortest
  way (`near(rot) = rot + 2π·round((current − rot) / 2π)`). With nothing selected the dial rests upright.
- **Clicking an area hub** drills into it. Clicking a component on the ring opens the focus view, except while a journey
  is shown on the whole ring (then it only lights).
- **Search** over every component, not just the ones on the ring: matches on the ring get `.match` and the rest dim; a
  folded area lights with its match count.
- **Filters** (tone/state, "weak only", project, layer, journey) change which flows are drawn, never where nodes sit.
  A node with no visible flows is dimmed, not removed.
- **Empty-canvas click** clears the selection. Pan by dragging (start only after 4 px, so a click stays a click), zoom
  with the wheel about the pointer (min `0.6 × fit`, max 8). End a pan on `pointerup`, `pointercancel`, window `blur` and
  when the button is found released. A pan left "stuck" keeps the camera from ever resting.

## 8. Focus view (one component and its neighbourhood)

The ring stays in the DOM, hidden (`display: none`), so leaving the focus view is instant.

- The component sits in the middle. **Left column:** its neighbours in the same area. **Right column:** other areas as
  folded nodes; an opened area lists its components under a heading, with the folded ones below a gap.
- Columns **bow outward like the rim of a disc:** row y from the centre, `t = y / (span/2 + ROW)`,
  `x = side·(132 + AX·√(1 − t²))`, `AX = min(110, 0.22·span)`, `ROW = 26`.
- **Links:** one cubic per direction from the middle to the node (`p0 = [side·28, …]`, `c1 = [side·80, 0.32·y]`,
  `c2 = [x − side·62, y]`), ±5 lanes when there are both directions, and one dot per flow along it. `out` has its arrow at
  the neighbour, `in` at the middle.
- **Picking a neighbour** lists its flows straight under it like an accordion: a stem, a tick and a row per flow
  (`SUB = 17` high), grouped under small journey headings with the step number, then the flows in no journey. Show 8, then
  "… n more". The first row is "Focus on <neighbour>", which re-centres on it.
- **Data stores** hang on a line down from the component, with their tables as rows; tables flagged as sensitive get a
  small warning tag.
- **Flow view:** `hopPath` laid out left to right; each intermediary is a plate, a small "checks" mark where
  authentication is enforced, and a dot runs caller → receiver and rests 0.8 s.
- **Journey view:** `journeyLine` on one horizontal line, arcs above for rightward steps and below for leftward ones,
  stacked by lane, numbered.
- In focus the camera is upright and fits the focus drawing's bounding box (scale clamped to 0.15–1.45).

## 9. Journey player

- Panel controls: Back, Play/Pause (one toggle button with `aria-pressed`), Next. `←` / `→` step while the journey is
  shown.
- No timers: the frame loop advances it. A dot travels the current step at `SPEED = 230` units/s (travel time = path
  length / SPEED), waits `DWELL = 0.35` s, then moves to the next step. It stops on the last step; Play there starts again
  from step 1.
- Back/Next pause it and move one step: the dot travels that step once and rests at the receiver.
- The current step's marker on the drawing and its row in the panel are lit. A visually hidden live region says
  "Step 3 of 9, caller → receiver", quiet while it plays by itself.
- It plays on its own when a journey opens, except with reduced motion: then it starts paused with the dot at the
  receiver.

## 10. Rendering and performance (this is what makes it feel smooth)

- **Plain SVG + vanilla JS** (or your framework, with the drawing kept outside its reactivity). No chart library: the
  geometry is the product. Create elements with `createElementNS`, and delegate events on group elements rather than
  attaching a listener per node.
- **Layer groups** inside one `world` group, in this order: guide circles, zone arcs, chords, chord labels, chord hit
  paths, strip marks, hubs, journey step markers; then the focus group.
- **Camera** `{x, y, s, rot}` eases to a target every frame: `e = 1 − exp(−dt/140)` (`dt` capped at 64 ms; `e = 1` under
  reduced motion). When within epsilon (0.05 px, `1e-4` relative scale, `1e-4` rad), **snap exactly to the target**, so
  a dial at rest stops changing.
- **Move a picture while in motion, redraw once at rest:** keep the transform the world was last drawn with. While the
  camera moves, apply only the *difference* as a CSS `transform` on the `<svg>` (`will-change: transform`; the
  compositor moves the existing picture). When it comes to rest, write the real `transform` attribute once and clear the
  CSS one. Re-aim only on a real size change (round the ResizeObserver size to whole pixels).
- **Moving signals** (a dot travelling along each visible chord, staggered with a random offset and a 3–12 s rest;
  lit chords run more often with a bigger dot) live in a **separate overlay `<svg>`** with `pointer-events: none`,
  repainted every frame, with a **pool** of reused circles. **Sample each path once** (`getPointAtLength` every ~6 units
  into a `Float32Array`) and interpolate, instead of asking the path every frame.
- **Lifecycle:** one `AbortController` for every listener. The frame loop stops itself when the host leaves the DOM, and
  draws no signals while the tab is hidden.
- Disable text selection on the canvas (a native text drag steals the pointer mid-pan). Hide the browser focus outline
  on SVG groups (it draws a big rotated box) and show keyboard focus on the node's own circle instead.

## 11. Visual language, panel and accessibility

**Visual language:**

- **Line style carries the quality dimension; stroke colour carries the node type; fills stay flat.** One accent colour
  for selection and the live state, and one alarm colour reserved for the "red" tone. Everything comes from CSS custom
  properties (`--bg`, `--fg`, `--muted`, `--faint`, `--line-strong`, `--accent`, `--accent-soft`, `--redline`,
  `--ink`, `--pencil`, `--t-svc`, `--t-gw`, `--t-bus`, `--t-db`, `--t-ext`, severity colours), with a light and a dark
  set. Use the team's design tokens if they have them.
- Restraint: no 3D, no gradients, no glow. Low resting opacity on chords (ink 0.28, pencil 0.45, red 0.62) so the
  picture reads as texture until something is lit.
- A small key ("How to read the dial") in the panel: line styles, node types, strip kinds.

**Side panel** (resizable 320 px to 70% of the width, collapsible, both kept in `localStorage`):

- At rest: a summary of the level and the key.
- Selected component: type, zone path, owners, "Calls out" / "Called by" / "Passes through" / annotations as
  collapsible sections listing flows with protocol and tone.
- Selected link: the flows in it.
- Journey: the steps with notes and the player.
- Every item links into the view.

**Accessibility:**

- Roving tabindex across the ring's hubs (arrows, Home/End; Enter/Space opens), and the same in the focus view.
- An `aria-label` on each hub with its counts, and an `aria-label` on the SVG naming the level.
- A polite live region announcing what changed ("Payments opened: 6 components").
- Keyboard shortcuts: `/` search, `Esc` up a level.
- Reduced motion: no easing, no travelling dots.
- Contrast checked in both themes.

**Export:** the visible flows as CSV (id, from, to, via, protocol, tone).

## 12. Milestones and acceptance checks

1. **Mapping table and data file:** validated, every record sourced. Unit tests for §3 pass.
2. **Static ring at "all":** zone arcs and names, hubs, labels that flip, chords with bundling, strips. Check: the same
   data gives the identical SVG twice; toggling a filter moves no node.
3. **Camera:** pan, zoom, fit, select-to-rotate, ease and snap to rest. Check in DevTools Performance that the world is
   not re-laid out every frame while turning, and that nothing changes at rest.
4. **Hover, lighting and the panel.**
5. **Levels:** areas → area (with folded hubs) → all, breadcrumbs, URL state, Back/forward.
6. **Focus view, flow view, journey view and the player.**
7. **Search, filters, keyboard, live region, reduced motion, dark theme, CSV export.**
8. **Scale test:** generate synthetic data with 300 components and 1,500 flows; panning and turning must stay smooth
   (no dropped frames at rest, smooth motion while moving).

## 13. Pitfalls we hit (avoid them)

- **Layout from filtered data** makes the dial jump on every filter click. Always lay out from all flows.
- **CSS opacity transitions** on hundreds of SVG elements redraw the dial constantly. Toggle classes instead.
- **Upside-down labels** on the bottom half and while rotating: flip them, and recompute only when the flip changes.
- **A pan that never ends** (pointer captured by a text drag or a gesture) leaves the CSS transform on and the drawing
  slightly blurred or tilted. End drags on every exit path.
- **Labels that collide in dense areas:** prefer drilling down (areas → area) over shrinking the font. The ring at "all"
  is for the overview; the focus view is for reading.
- **Names as rules:** decide areas and groupings from attributes (ownership, zone, type), never from a list of component
  names. A new component must fall into place without a code change.
- **Unsourced records:** if the data isn't backed by code, IaC, config or a dated doc, mark it as designed or leave it
  out. The view is only as trustworthy as the file behind it.
