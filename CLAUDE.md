# Play Garden

Single-file web app (`index.html`) for preschoolers, served by GitHub Pages from `main`.

## Rules for any change
- Never push to `main`. Open a pull request from a dated branch; the owner reviews and merges.
- Keep it one self-contained file: no external images, scripts, links, analytics, ads or network calls (the Google Fonts stylesheet is the only exception).
- Content must suit ages 3–5: friendly, gentle, no scary themes, no "wrong" buzzers or timers that pressure.
- No copyrighted or branded characters. Draw original SVG art.
- No personal information about any child or family in files or commits.
- Do not weaken the grown-up lock or the break timer.
- New colouring pictures go in the `PICS` array (regions tappable via `class="f"`); new puzzle scenes go in `SCENES` (400×400 SVG, distinct colours in each quadrant).
- Quiz-style mini-games use `makeGame(id, title, def)` (see Shapes, Counting, Patterns, Odd one out, Animal sounds, Shadows), plus a home tile with `data-go="id"`. `def.round(level)` returns the prompt, spoken line and options; wrong taps only get a gentle hint.
- After editing, check the script parses (`node --check` on the extracted script).
