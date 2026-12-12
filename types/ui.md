# UI spec: screens and interaction

What the user sees and how it reacts. A UI spec is done when every screen a scenario passes through is described, with its states and interactions.

````markdown
# <Title>: UI

<Summary: which screens are new or changed, link to prd.md and scenarios.md.>

## Navigation
How the user reaches the screens and moves between them (Mermaid flowchart when there are more than two).

## U1-<slug>: <Screen name>

**Purpose**: <what the user does here>  ·  **Reached from**: <menu, button, link>  ·  **Used in**: S1-<slug>, S2-<slug>

```text
+------------------------------------------------+
| Invoices > INV/2026/0042            [Send] [⋮] |
|------------------------------------------------|
| Customer  [Azure Interior      v]              |
| Due date  [2026-12-20]                         |
| ...                                            |
+------------------------------------------------+
```

**Elements**
| Element | Behaviour |
|---|---|
| Send button | Visible when state is posted. Opens U2-reminder-wizard. |

**States**: empty, loading, error, read-only: only those that differ from the obvious.

**Interactions**: what happens on click, edit, keyboard shortcut, drag, when it is not evident from the elements table.

## U2-<slug>: ...

## Open questions
- [ ] ...
````

Notes:

- A UI spec is mostly a drafting tool. At promotion, wireframes of screens that now exist are dropped; keep navigation and behaviour rules the screens do not make evident.
- Wireframes are low fidelity: layout, hierarchy, and labels. Exact styling belongs to the design system, not the spec.
- Describe a change to an existing screen as a delta ("add a *Reminders* tab after *Other info*") rather than redrawing the whole screen.
- Use the real labels the user will read; they are part of the spec.
- Link an external mockup (Figma, image in the folder) when one exists, and keep the wireframe as the text-searchable summary.
