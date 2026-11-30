# Veritas ATS Studio: design context

The design brief for this project. Read it before any visual or UX change, and keep it current when the design changes.
Source of truth for the look: the **Veritas ATS Studio v2** mockup (a Design artifact in claude.ai,
https://claude.ai/artifact/8wG3gCNExrF8Pj4QyMjdvQ). Everything below is implemented in `index.html`.

Items marked *(assumption)* were inferred from the mockup and the app copy, not stated by the owner. Confirm or correct them.

## 1. Who it is for

| Person | What they need from the page | Where they look first |
|---|---|---|
| Recruiter or hiring manager screening a candidate | A decision they can defend: advance, phone screen, hold or decline, and why | The verdict panel, then Evidence |
| Candidate checking their own resume against a role | What is missing, and stronger wording for weak bullets | Rewrites, then gaps |
| A reviewer the scorecard is sent to | A readable summary away from the tool | The Markdown, HTML or PDF export |

Context of use *(assumption)*: mostly desktop during a screening session, sometimes a phone between meetings, often printed or pasted into an ATS note.

## 2. Personality and voice

- **Three words:** evidentiary, calm, decisive *(assumption)*.
- **Voice:** plain and specific. Numbers before adjectives. Say what the resume proves, not what it implies.
- **Never:** hype, exclamation marks, emoji, invented facts. The rewrites leave bracketed slots for numbers only the candidate can supply.

## 3. Design principles

1. **Verdict first.** The decision and its reason are the first thing on the results side. Everything else is supporting evidence.
2. **Every number traces to a line.** Scores, gates, competencies and flags link to the resume text ("Show in resume").
3. **A color means one thing.** See the color map below. Never reuse a meaning color for decoration.
4. **Nothing invented.** The page never shows a number or claim that is not in the inputs or the engine's output.
5. **Calm by default.** Motion only marks a fresh result; it never decorates.

## 4. Color map

| Meaning | Color | Used for | Never used for |
|---|---|---|---|
| Action, selection, proof | Blue `#2E5BFF` (hover `#1C3FD1`, wash `#EEF2FF`) | Buttons, links, focus rings, pressed chips, the competency-match underline | Status, data bars, decoration |
| Metric | Highlighter `#FFE45C` with ink `#121A2B` | Numbers in the resume view, number slots in rewrites | Anything that is not a quantity |
| Strong band (score at or above the rubric's Advance threshold) | Green `#1F9D61` light, `#5BD08A` on dark | Pillar bars, ring, meter | |
| Watch band (at or above Phone screen) | Amber `#AD7A00` light, `#F2B544` on dark | Same | |
| Weak band (below Phone screen) | Coral `#D6453D` light, `#F07167` on dark | Same | |
| Status text | Green `#177245` on `#E3F3EA`, amber `#8A5300` on `#FBEFD6`, red `#B3312A` on `#FBE3E1` | Chips: Met, Missing, Verify, severity | |
| Red flag | Wavy underline `#D6453D` | Flagged text in the resume | |

Tier to band: Advance is green; Phone screen, Hold for pipeline and Manual review are amber; Hold (gate not met) and Not aligned are coral.
Bands follow the rubric's own thresholds (defaults 80 and 65), so pillar colors always agree with the decision.

## 5. Tokens

Neutrals are cool and ink-tinted. There is no pure black or gray.

| Token | Light | Dark |
|---|---|---|
| `--page` | `#F5F6F8` | `#0C1220` |
| `--surface` (cards) | `#FFFFFF` | `#131B2C` |
| `--surface-2` (inset wells: inputs, quotes, resume) | `#F7F8FA` | `#0F1626` |
| `--surface-3` (tracks: bars, tab rail) | `#EEF0F4` | `#1C2639` |
| `--border` / `--border-strong` | `#E3E6EC` / `#CDD3DC` | `#253047` / `#34405A` |
| `--ink` / `--ink-2` / `--ink-3` | `#121A2B` / `#4B5568` / `#5B6576` | `#E9EDF4` / `#B7C0CF` / `#98A3B5` |

**The dark island.** The verdict panel and the "Stronger version" half of each rewrite card use the `.island` class.
It redefines the tokens inside itself (`--v-bg #121A2B`, `--v-tile #1A2438`, `--v-line #26314A`, text `#FFFFFF` / `#D5DCE8` / `#A9B4C8`),
so chips, buttons, menus and bars inside it adapt with no extra rules. The island stays dark in both themes, and turns light in print.

**Radii:** 8, 12, 16 (tiles, inner panels), 20 (cards), 24 (verdict panel), pill for chips, buttons and tabs.
**Spacing:** steps of 4, 8, 12, 16, 20, 24, 28, 32, 48. Cards use 24px padding on desktop and 18px on phones.
**Elevation:** only the verdict panel casts a shadow (`0 18px 40px rgba(18,26,43,.18)`). Cards use a border, not a shadow.

## 6. Type

| Role | Family | Size and weight |
|---|---|---|
| Score in the ring | Bricolage Grotesque | 68px / 800 (54px on phones) |
| Candidate name | Bricolage Grotesque | 28 to 40px fluid / 800 |
| Page title | Bricolage Grotesque | 26px / 800 |
| Card title | Bricolage Grotesque | 20px / 700 |
| Pillar and tile numbers | Bricolage Grotesque | 38 to 40px / 800 |
| Body | Public Sans | 15px / 400, line height 1.55 |
| UI, tables | Public Sans | 14px |
| Secondary, meta | Public Sans | 13px, 12px |
| Eyebrow labels | Public Sans | 11px / 600, uppercase, 0.1em tracking |
| Resume text, quotes, rewrites | Source Serif 4 | 15 to 16px, italic for quotes |
| Code (Method tab, rubric JSON) | System monospace | 12.5 to 13px |

Numbers use tabular figures everywhere they are compared. Body text is capped near 66 characters per line.

## 7. Components

- **Verdict panel:** SVG score ring colored by tier; decision pill (largest chip), gate and confidence chips; name and role; one-paragraph verdict; Export; the thresholds bar with named ticks; one tile per weighted pillar with score, band word, bar and points.
- **Tabs:** a pill rail. The active tab is ink-filled, not blue.
- **Chips:** pills. A status tint plus a glyph (✓ ✕ ! ~ ◐), so meaning never relies on color alone.
- **Quotes:** serif italic in an inset well. Unverified AI quotes get a red tint, paraphrased ones amber.
- **Rewrite card:** original bullet on the left (light), stronger version on the right (dark island), number slots in highlighter.
- **Buttons:** primary is a blue pill; secondary is an outlined pill. Minimum 44px tall, 36px for small buttons.

## 8. Motion

- After a fresh evaluation, the score counts up while the ring, meter and pillar bars fill (1.1s, ease-out quart, bars staggered 90ms).
- Rubric edits update in place with no animation.
- "Show in resume" flashes the target line with a yellow and blue pulse.
- `prefers-reduced-motion` removes all of it.

## 9. Accessibility commitments

- Text at least 4.5:1, bars and other graphics at least 3:1 against their track, in both themes.
- Every interactive element is a real `button`, `a`, `input` or `select`, with a visible focus ring.
- Windows high-contrast (forced colors) keeps the ring and bars readable through system colors.
- Print output is always light, whatever the screen theme.
- No horizontal scroll from 320px wide up.

## 10. Anti-references

These belong to the old design or to generic AI styling. Do not bring them back.
Ruled-paper textareas and red margin lines; monospace used as decoration; glass or blurred headers; gradient washes;
cards with a colored side stripe; strikethrough on the original bullet; a second blue; emoji.

## 11. Open questions for the owner

- Confirm the personality words in section 2.
- The mockup also shows a candidate shortlist and a recruiter/candidate view toggle. They are not built because they are new features. Build them?
- The downloadable HTML report still uses the old styling because its code lives inside the scoring engine. Restyle it?
