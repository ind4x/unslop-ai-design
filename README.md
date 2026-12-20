# unslop-ai-design

A 20-rule checklist an agent applies to frontend code it generates or reviews, to remove the visual habits that mark an interface as machine-made: vanity badges, random italics, glow blobs, monospace on ordinary numbers, broken nested radii, and screens with no loading or hover states.

Each rule in [SKILL.md](SKILL.md) comes with a concrete fix and code patterns, so the agent can act on it instead of just flagging it.

---

## Rules at a glance

| Group | Rules |
| :--- | :--- |
| Content and anti-clutter | 1 No filter badges, 2 Drop redundant labels, 3 Unitalicize random words, 4 Mono only where needed, 9 Make headlines specific, 13 Remove embellishments |
| Hierarchy and layout | 6 Show the actual product, 7 Enlarge the main feature, 8 Group with spacing, 10 Emphasize the CTA, 17 Align by eyes, not pixels |
| Geometry and tokens | 5 Use a defined design system, 11 Add an intentional accent color, 12 Keep icons consistent, 14 Concentric border radius |
| Typography and states | 15 Improve text contrast, 16 Wrap headlines properly, 18 Use tabular numbers, 19 Add loading states, 20 Animate useful feedback |

Some of the specifics: inner radius equals outer radius minus padding (rule 14); WCAG AA contrast of at least 4.5:1 for text and 3:1 for UI elements (15); `text-wrap: balance` on headlines (16); `tabular-nums` on metrics (18).

---

## Audit order

The skill runs four passes, each tied to specific rules:

| Pass | Focus | Rules |
| :--- | :--- | :--- |
| 1 | Strip anti-patterns | 1, 2, 3, 4, 13 |
| 2 | Fix geometry and layout | 6, 7, 8, 10, 14 |
| 3 | Verify typography and palette | 5, 9, 11, 15, 16, 18 |
| 4 | Harden states | 12, 17, 19, 20 |

Use it either while generating a new component or as a review pass over existing UI code.

---

## Install

### Antigravity / Gemini CLI

Global:

```bash
git clone https://github.com/ind4x/unslop-ai-design.git ~/.gemini/skills/unslop-ai-design
```

Single project, copying only the skill file:

```bash
mkdir -p .agents/skills/unslop-ai-design
cp path/to/unslop-ai-design/SKILL.md .agents/skills/unslop-ai-design/
```

### Claude Code

```bash
mkdir -p ~/.claude/skills/unslop-ai-design
cp SKILL.md ~/.claude/skills/unslop-ai-design/
```

### Cursor, Windsurf, Copilot

Add a short summary to the project rules file (`.cursorrules`, `.windsurfrules`, or `.github/copilot-instructions.md`) and point it at `SKILL.md`:

```markdown
# UI/UX Quality Standard: Unslop AI Design
Refer to SKILL.md for the 20-rule design rubric:
- Remove vanity badges, redundant labels, random italics, decorative meshes, and inappropriate monospace.
- Enforce concentric border radius: inner_radius = outer_radius - padding.
- Emphasize single primary CTA; use text-wrap: balance; use tabular-nums on all metrics.
- Group with spacing rather than boxing every item in bordered cards.
```

---

## Repository layout

```text
unslop-ai-design/
├── SKILL.md                         # full rubric, code patterns, audit workflow
├── skills/
│   └── unslop-ai-design/
│       └── SKILL.md                 # identical copy, for tools that expect skills/<name>/
├── README.md
├── LICENSE                          # MIT
└── .gitignore
```

---

## Related skills

`design-sources` handles discovery (references, fonts, icons, palettes) before a build. This skill runs after the build to audit the result.

---

## License

MIT. See [LICENSE](LICENSE).

---

## Author

Youssef Fellah (ind4x_): https://github.com/ind4x

---

## Collaborators

There are no external collaborators yet. Issues and pull requests are welcome.
