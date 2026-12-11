# AGENTS.md: notes for AI coding assistants

Single-file social content dashboard (Instagram .csv + 小红书 .xlsx) (`index.html`: HTML, CSS, plain JavaScript; no framework, no build). The owner is a non-programmer: explain changes plainly and keep them small.

## Rules

1. **No data in the repository.** The page reads the viewer's Meta Business Suite CSV / 小红书 xlsx export in the browser and stores it only in localStorage (keys start with `igdash.v1.`). Never commit CSV/Excel files or paste real figures into the code.
2. **Figures come from the file.** Never hardcode a number; every figure, light and "Make next" idea is computed from the loaded posts. Comparisons use the account's own median.
3. **No network.** Keep the Content-Security-Policy; no external scripts, fonts, analytics or CDNs.
4. **Render text safely.** Build DOM with the `h()` / `s()` helpers (textContent); never `innerHTML` with data.
5. **Honest labels.** Neither export has per-second retention; skip rate, average watch time and drop second are typed in by the owner. Do not draw or invent a retention curve.
6. **Look.** Navy, cream and gold (gold is decoration only, never text). Check 375 px and desktop widths.

## Try it

Serve the folder (for example `python -m http.server`) and load a CSV export with the button on the page.

