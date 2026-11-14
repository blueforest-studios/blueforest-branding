# Pitch and proposal sites (v5 "Glow")

Client-facing proposals sent as a private link (Client Pitch Kit, `create-pitch` skill). One client, one decision. The page names their problem, shows the idea, and makes saying yes easy.

**Start from `templates/pitch.html`.** Copy it, replace every `REPLACE`, and run `grep REPLACE` before shipping. `BFS.audit()` also counts what's left.

## Section order

| # | Section | Surface | What goes in it |
|---|---|---|---|
| 1 | Nav | pale | Logo, three links, one outlined pill: "Approve & book" → `#next`. |
| 2 | Header | pale | `.bfs-hero`. The kicker carries the facts: `For <Client> · <VID code> · <Month Year>`. The headline names *their* outcome in their words; one sentence restating what they asked for; one blue button. One frame from their footage or a library still that matches the concept. |
| 3 | The problem | white | `.bfs-split`: their problem in their language and three `.bfs-ticks` symptoms, beside a picture of the problem and one `.bfs-callout` insight. Starts right under the header: no summary band. |
| 4 | Approach | slate | Heading + one sentence, then treatment frames as `.bfs-stills`, captioned "Frame 01 · …". |
| 5 | Plan | pale | `.bfs-flow`, one stop per phase, each line starting with when it happens (rule 7). The phase table (Phase · When · What happens · You get) folds into a `.bfs-more` under it. |
| 6 | Investment | white | `.bfs-tiers`: three `.bfs-tier` options with `.bfs-price`, then one `.bfs-callout` that takes the risk off the buyer. |
| 7 | Proof | night + lit field | `.bfs-split`: a `.bfs-quote` from the most similar past client, a ▶ text link, and the interview as a video tile. |
| 8 | Next step | pale | `.bfs-cta`: a date-anchored headline, what happens after yes, one blue button (`data-mag`), and a 15-minute call link. |
| 9 | Footer | pale | "Prepared for <Client> · <VID code>", email and phone. |

Drop sections that don't apply but keep the order. A small single-job pitch can be header, problem, investment, next step.

## Investment (Use the Science)

The three cards follow the principles repo's `science/` cards, within their honest-use lines:

- **Three real options** (card 05): every option is one we would happily deliver. No decoy.
- **Full version first** (card 04): the left card is the full scope with everything in it; the others are trimmed versions of it.
- **A good default** (card 02): the middle card is `.bfs-tier.pick` with a `.bfs-badge.done` "Our recommendation" and one sentence on why it fits *this* client. Add-ons start unticked.
- **Take the risk off** (card 07): the callout under the cards states revision rounds and what happens if the first cut misses, in terms we honour.
- **Proof from people like them** (card 06): the proof section uses the client in the same industry or size, never the most famous one.

Prices appear once, here. `.bfs-price` is Poppins, never mono. Write `$12,400`, not `$12.4K`.

## Rules specific to pitches

- `<meta name="robots" content="noindex">` always (in the template). Pitch sites are private links.
- The **project code** (`VID-YYYY-NNN`) appears in the header kicker and the footer. It comes from Blair; never invent one.
- **One primary action:** "Approve & book". The nav, header and next-step buttons all point to it. The call link is the only other path.
- **Client colors:** BlueForest leads. The client's palette may appear as an accent through two `--client-*` custom properties (a rule under the headline, the picked card's border); never as a surface.
- **Imagery:** a frame from their footage first, then library stills that match the concept (`references/imagery.md`). Never the client's own photos without permission. Fewer, bigger frames beat weak ones.
- **Lit field:** proof section only. No blue band on a pitch: the ask lives in the next-step section, where it can carry a sentence.
- **Copy:** confident, concrete, short. Name their problem before our process. Sentence-case headings, no exclamation marks. One line may be in Ammon's first person (SKILL.md rule 10).
- Always embed the review overlay, gated behind `?review` (`~/.claude/rules/frontend.md`).
