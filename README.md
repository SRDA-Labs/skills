# skills

Agent skills from [SRDA Labs](https://srdalabs.com), published for the
[open agent skills ecosystem](https://skills.sh). Works with Claude Code,
Cursor, Codex, OpenCode, and the other agents the `skills` CLI supports.

## Install

```bash
npx skills add SRDA-Labs/skills
```

Or pick a single skill and target one agent:

```bash
npx skills add SRDA-Labs/skills --skill architecture-dial -g -a claude-code
```

To install by hand, copy a skill's folder into `~/.claude/skills/` (every
project) or `.claude/skills/` in a repository (that repository only).

## Skills

### `architecture-dial`

Build an interactive radial view of a system's architecture. Every
component sits on a ring, grouped into arcs by the zone it runs in, and the
flows between them are drawn as bundled curves through the middle. You can
drill down from areas to components, focus on one component to see its
neighbourhood, follow a single flow hop by hop, and play a business process
step by step.

The dial is a viewer, not an editor: nothing is placed by hand. Every
position comes from the data through deterministic algorithms, so the same
data always draws the same picture, and filtering never moves a node.

The spec starts by mapping *your* system onto an abstract model
(components, zones, areas, flows, journeys) and building a sourced data file
from your service catalogue, IaC, OpenAPI specs or event catalogue, before
any rendering code. It then covers the pure functions with their unit tests,
the ring layout and edge bundling, the camera, the focus and journey views,
accessibility, and the performance work that keeps it smooth at 300
components and 1,500 flows. It ends with the pitfalls worth avoiding.

Plain SVG and vanilla JavaScript, or your framework with the drawing kept
outside its reactivity. No chart library: the geometry is the product.

| File | What's in it |
| --- | --- |
| `SKILL.md` | The full build spec: model, data contract, algorithms, interaction, rendering, milestones and pitfalls |

## Licence

MIT. See [LICENSE](LICENSE).
