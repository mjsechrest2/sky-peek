# Sky Peek v5.0

**Zero-backend astronomical coordinate previewer, multi-wavelength comparator, and STScI MAST launcher — built as a single static HTML file.**

**Live app:** https://mjsechrest2.github.io/sky-peek/

## Highlights
- **8 CORS-open surveys** with automatic mirror failover (`alasky` → `alaskybis`):
  DSS2 Color, Pan-STARRS DR1, SDSS DR9, DESI Legacy DR10, 2MASS Color, unWISE Mid-IR, GALEX GR6/7 UV, and ROSAT RASS X-ray.
- **4 Viewing Modes:** `Single`, interactive `Split` wipe (`S`), adjustable-speed `Blink` (`B` / `Space`), and **2×2 `Quad` grid** (`Q`) comparing 4 wavelengths at once.
- **Annotated Plate Card PNG + Raw JPG + Direct FITS:** Export a clean publication-style PNG card with target title, J2000 & Galactic coordinates, FOV, and survey credit—or download raw JPG / FITS cutouts directly.
- **OpenNGC 13,900+ Atlas Loader:** Load the full OpenNGC catalog (`CC-BY-SA-4.0`) on demand in the browser with auto-FOV framing from major axis (`MajAx`), morphology filters, sorting (`Curated`, `A–Z`, `Largest FOV`, `Smallest FOV`), and live search.
- **Observing & Archive Handoffs:** Instant `Best Season · Hemisphere` cue, live cursor RA/Dec, TAN compass, scale bar, darkroom stretch presets (`Natural`, `Deep`, `High`, `Invert`), duplicate-free Saved Plates (with JSON export), and direct links to **STScI MAST**, **Legacy Survey**, **ESASky**, **SIMBAD (CfA)**, **NED**, and **AstroBin**.
- **AI & Developer Exports:** Copyable JSON payload, form-encoded STScI MAST Python/curl snippet, URL API summary, and `r/astronomy` Markdown.

## URL API
```
https://mjsechrest2.github.io/sky-peek/?ra=202.4696&dec=47.1953&fov=0.24&survey=dss2&compare=unwise&mode=split&name=M51
```
Parameters: `ra`, `dec`, `fov`, `survey`, `compare`, `mode` (`single|split|blink|quad`), `tone` (`natural|deep|high|invert`), `size` (`600|800|1000|1200`), `name`.

## Keyboard Shortcuts
| Key | Action |
|---|---|
| `1` – `8` | Switch primary survey |
| `S` | Toggle split-wipe compare |
| `B` / `Space` | Toggle blink compare |
| `Q` | Toggle 2×2 quad wavelength grid |
| `X` | Swap primary & compare surveys |
| `←` / `→` | Previous / next target |
| `+` / `−` | Zoom in / out |
| `0` | Reset FOV to target default |
| `Z` | Step back in history |
| `R` | Load random plate |
| `C` | Toggle center reticle |
| `F` | Toggle fullscreen |
| `?` | Show shortcuts dialog |

## Data Credits
- **CDS `hips2fits`** (Université de Strasbourg) — DSS2, Pan-STARRS DR1, SDSS DR9, 2MASS, unWISE, GALEX, ROSAT
- **DESI Legacy Survey DR10** (`legacysurvey.org`)
- **OpenNGC** — Mattia Verga (`CC-BY-SA-4.0`)
- **SIMBAD / Sesame Mirrors** — CfA Harvard & IDIA South Africa
- **Archive links:** STScI MAST, ESASky, NED, AstroBin

Zero backend. Zero tracking. Single file.
