# Sky Peek

A single-file, zero-backend coordinate previewer and STScI MAST launcher built for both human skywatchers (`r/astronomy`) and AI tools.

Live URL: https://mjsechrest2.github.io/sky-peek/

## Why it works without a backend
STScI's MAST REST API does not reliably allow direct browser CORS requests. Sky Peek works around this by:
1. Rendering instant multi-survey cutouts directly from CORS-open endpoints (`CDS hips2fits` and `DESI Legacy Survey DR10`).
2. Keeping coordinates, field of view, pixel size, and active survey in URL query parameters (`?ra=...&dec=...&fov=...&survey=...&size=...`).
3. Generating one-click deep links into **STScI MAST Portal**, **Legacy Survey Viewer**, **ESASky**, and **SIMBAD**, plus copy-ready **AI JSON payloads**, **MAST Python snippets** (using proper form-encoded `data={"request": ...}` payloads), and **`r/astronomy` Markdown**.

## Local use
Open `index.html` in any browser. No build step, no dependencies.
