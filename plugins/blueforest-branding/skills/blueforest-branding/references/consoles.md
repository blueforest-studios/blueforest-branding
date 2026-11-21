# Consoles (v5 "Glow")

Dashboards, internal tools, app screens and **project plans** (a project's working page). A white top bar, a pale sidebar, and **light-gray cards on a white page, each opening with a medium-gray header that carries an icon** (the Blair Console's card-header look). The layout model is the BlueBench console mockup (bluebench-wip-1295a3.pages.dev/console-mockup): grids of tiles whose top half is a drawing, not a paragraph. People open a console many times a day to read and act, so it is calmer than a marketing page (no lit field, no section surfaces), but it scrolls as smoothly and answers the pointer the same way.

## The 5.2 rules (Ammon, 2026-11-21)

1. **Every card and every section has a medium-gray header with an icon** (`--bfs-ice` #D8E0E4, ink text, a faint dot grid; 5.3 replaced 5.2's night headers to match Blair). Panels: `.bfs-panel-h`. KPI tiles: the `.lab` line is the header. Groups of tiles: a `.bfs-sec-h` band. Art tiles: the `.bfs-tile-art` drawing is the header. The icon is the header's first `<svg>`: paste a Lucide icon's paths and the stylesheet sizes and colors it (gray in a white square; blue and tilted on hover).
2. **Cards are light gray** (`--bfs-pale`) on the white page so they stand out. Tables inside a card get a tinted head and turn rows white on hover.
3. **Smooth scrolling and rollovers from Glow.** Load Lenis like any v5 page. Put `data-rv` on panels, tiles and KPI tiles. Sidebar `#anchor` links highlight the section in view on their own. Cards, header icons, chips, rows, sidebar links and `.bfs-more` toggles all respond to hover.
4. **Pictures over paragraphs here too.** Something that reads as a list of things (shoot days, people, places, deliverables) becomes **art tiles**; a sequence becomes a timeline or `.bfs-flow`; long text goes in `.bfs-more`. A panel that is only sentences is a draft.

**Start from `templates/console.html`.** Self-contained consoles (like Blair) inline `glow.css` and `glow.js`. Never put real business figures in a static file.

## Shell

| Part | Class | Rules |
|---|---|---|
| Grid | `.bfs-con` | Top bar over a 264px sidebar and the main area. The sidebar hides under 760px. |
| Top bar | `.bfs-con-top` | 57px, sticky. Logo (32px), console name with a one-line caption (`.ttl`), spacer (`.sp`), a freshness note (`.fresh`), the signed-in initials (`.me`). |
| Sidebar | `.bfs-con-side` | Pale. 17px Lucide icons (stroke 1.8) with a label. The current page is a **tinted pill** (`aria-current`), never a border. Counts that need attention sit in `<i>`. Group with `<h2>` labels past six links. |
| Main | `.bfs-con-main` | One inner `<div>`, max 1180px. It fades up 6px over 0.35s when the view changes. |
| Page header | `.bfs-con-h` | One `h1`, one line of context under it, controls on the right (`.bfs-seg` for ranges). |

## Components

- **KPI tiles** (`.bfs-kpis` > `.bfs-kpi`): four at most. A 13px label (`.lab`), the value (`.val`, with `data-count` so it counts up once), then a delta chip with context (`.sub` + `.bfs-delta`, `.bad` for bad news) or a goal meter (`.bfs-meter`, `--v` is the percent).
- **Panels** (`.bfs-panel`): light gray, 1px line, 16px corners. Header (`.bfs-panel-h`) is dark: icon, 15px/600 white title, a muted caption, optional `.sp` + badge on the right. Body is `.bfs-panel-b`. Two panels side by side use `.bfs-cols`.
- **Sections** (`.bfs-sec` > `.bfs-sec-h` + content): a dark rounded band with icon, `h2` and a caption, over a grid of tiles or panels. Give the section an `id` so the sidebar can follow it.
- **Art tiles** (`.bfs-tiles` > `.bfs-tile`): `.bfs-tile-art` is a dark 2:1 box holding an inline SVG line drawing (viewBox 320×160; `.ln` white-30% strokes, `.dim` faint fills, one or two `.on` blue accents) and a white `.bfs-tag` top-left (a Lucide icon + one or two words). `.bfs-tile-b` holds `.bfs-tile-t` (h3 + badge), one sentence, a `.bfs-facts` key/value list, and `.bfs-chips`. Set `--tile-w` for wider tiles.
- **Photos first in art tiles.** When a tile is a real place or moment (a property, a room, a shoot day), put a real photo in the art box (`<img>` as its first child after the tag; crop with `--focal`). Source order: our own frames, the client's website or listing photos, the pitch page's images, then a generated image (`scripts/imagegen.sh`) labeled as a concept. Client photos stay in the private project repo, never in this public one. Drawings are for things with no photo: people not yet cast, routes, gear, deliverables.
- **Drawings use the light style** (`.bfs-tile-art.light`: white box, gray lines, blue accent). Ammon, 2026-11-21: every line drawing (routes, gear, people, deliverables, documents) sits on white; the dark box is only behind photos. Maps put places where they really are relative to each other (Charlotte southwest of Wake Forest, Florida southwest of RDU). Drawings are simple diagrams of the thing (a camera on a slider, a route between pins, a person with a mic), never stock illustrations.
- **Tables** (`.bfs-table`): pale uppercase header row, 1px row lines, pale hover. Numbers right-aligned in mono (`.num`). Wrap wide tables in `.bfs-table-scroll`.
- **Status** is a badge (`.bfs-badge` + `.done`, `.live`, `.wait`, `.err`), never a card border or a colored row.
- **Project codes** are chips (`.bfs-code` + `.vid`, `.sys`, `.mkt`). The Division color always appears with its three-letter code.
- **Charts** are hand-written inline SVG (`.bfs-chart`): hairline axes (`.ax`), one blue line (`.ln`, draws once), a soft area under it (`.ar`), a dashed goal (`.goal`), 11px labels. No chart library. Give every chart an `aria-label` that states what it shows, its range and its goal.
- **Empty states**: a bold line and one muted sentence saying what will appear and how to make it appear.

## Rules

- **Blue is the action and the data color. Red is errors, overdue and risk only.** Amber is waiting, green is live.
- **Density:** 14px base text, 13px labels, 40px minimum hit area on anything clickable.
- **Motion:** Lenis smooth scroll, the view fade, panels and tiles rising 16px into view, numbers counting once, the chart drawing once, meters growing once. Hovers: tiles and KPI tiles lift 4px, art drawings zoom to 1.05 and their accent brightens, header icons turn blue and tilt, chips tint blue, panel shadows deepen, rows turn white, sidebar icons nudge right. Nothing loops. `prefers-reduced-motion` turns it off.
- **No color-only meaning** and WCAG AA contrast (4.5:1) on all text.
- A console page is not audited for word count or picture share (`BFS.audit()` returns `null`).
- The Blair Console still inlines the v3 stylesheets; it moves to these classes only when Ammon asks.
