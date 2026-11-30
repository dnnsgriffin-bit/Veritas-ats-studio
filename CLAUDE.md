# Veritas ATS Studio

A single-file web app (`index.html`) that scores a resume against a job description, entirely in the browser.

## Before any design or UI change

Read `DESIGN.md`. It holds the design context: who the page is for, the principles, the color map, tokens, type, motion and accessibility commitments.

## How index.html is laid out

- `<style>` in the head: all styling, built on the tokens described in `DESIGN.md`.
- Script block 1: `window.VERITAS_BUILD` flag.
- Script block 2: the scoring engine (`window.Veritas`). Pure functions, no DOM access.
- Script block 3: sample data (`window.VeritasSamples`). Fictional people and companies.
- Script block 4: the UI layer. Renders everything with text nodes, never `innerHTML`.

## Rules

- Do not change script blocks 1 to 3 during design work. A redesign must leave the engine and samples byte-for-byte identical.
- Keep every feature working: samples, file open and drag-drop, Ctrl/Cmd+Enter, tabs with arrow keys, Show in resume, highlight layers, export menu, rubric editor, matching lab, deep review (Claude or a Gemini key), print.
- Keep the Content-Security-Policy meta tag as strict as it is. Fonts load only from Google Fonts.
- After a visual change, check: the same scores for all three samples, no console errors, contrast on any new color pair, and no horizontal scroll at 320px wide.
