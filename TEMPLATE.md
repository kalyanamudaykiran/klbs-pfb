# PFB Slides & Labs — Locked Template Spec

**Locked:** 2026-11-17 · **Course:** 26MB5207E · **Dept of MBA (KLVZA)** · **PFBS**

This document is the single source of truth for every new module (CO2 → CO6).
Build against this, not against screenshots or memory.

---

## 1 · Design Tokens (CSS variables — copy verbatim into every deck page)

```css
:root {
  --bg:#0F172A; --panel:#1E293B; --line:#2B3A55; --ink:#E2E8F0; --dim:#94A3B8;
  --amber:#F5B041; --code:#0B1220;
}
```

Slide background: `#14213D` (navy) · Light slides: `#FAF7F0`
Slide-number color (light): `#4A5568` · (dark/amber slides): `#8FA3C0`
Amber accent: `#F5B041` · Rusted accent (light slides): `#C2570C`

---

## 2 · Header Structure (every page)

**Rule (locked):** page headers carry at most two right-side items — an optional single CTA (intro pages only) and **`All modules`** (back to index). No `CO{X} Lab`, `Download .ipynb`, or `Intro` buttons in headers; the hub is `index.html`.

```html
<header class="top">
  <div class="brand">PFBS &middot; 26MB5207E</div>
  <div class="crumb"><a href="index.html">Course</a> &nbsp;/&nbsp; {COX} Slides</div>
  <div class="grow"></div>
  <a class="btn ghost" href="index.html">All modules</a>
</header>
```

Per page type:
- **Theory deck** (`coX-theory.html`): crumb `… / {COX} Slides` + `All modules` only
- **Labs page** (`coX-labs.html`): crumb `… / {COX} Labs` + `All modules` only
- **`intro.html`**: crumb `… / Intro Slides` + CTA `Start CO1` + `All modules` (the intro's single job is to launch the course; this CTA is the exception to the "one button" rule)

---

## 2b · Labs = Colab (locked model, 2026-11-17)

Labs are **not** rendered on the website. Each module ships:

| File | Role |
|---|---|
| `co{X}-labs.html` | Short instructions page: one amber **`Open in Colab`** button per notebook (`https://colab.research.google.com/drive/{FILE-ID}`, `target="_blank"`) + a dim one-line download fallback under each (`Download the file instead` → `co{X}-lab.ipynb` / `co{X}-tutorial.ipynb` with `download` attribute, for offline/Colab-down) + 3 numbered steps (open → run cells in order, YOUR TURN cells → `Save copy in Drive`) + "what's inside" summary |
| `co{X}-lab.ipynb` | The Colab notebook: blank start, **zero pre-loaded outputs**, lecture walkthrough cells, `YOUR TURN` practical cells, optional auto-checker cell. Also uploaded to the course Google Drive (shared "anyone with the link – Viewer") — the Drive copy is the source the `Open in Colab` button points at |
| `co{X}-tutorial.ipynb` | The Tutorial notebook (added 2026-11-18): a code-along build project with `YOUR TURN` case + auto-checker cell. Same hygiene rules, own Drive link on the same labs page |
| `co{X}-case.html` | The Case Study page (added 2026-11-29, CO1: `co1-case.html`): a short, self-contained "complete-CO" story on a small data set that ties all of the module's COIs together, ending in one small function the student writes. **No Colab, no Drive upload, no .ipynb** — the labs-page card links straight to this page (`Open the case`, no download fallback line). Sits **below** the Tutorial card (last card on the labs page) |
| `co{X}-case-solution.html` | The model answer page for the Case Study (CO1: `co1-case-solution.html`): the reference function + expected self-check values, in normal reading size. Linked from the case page ("See the model answer on its own page"); the case page itself never prints the model answer |

- A module may ship **one or two Colab notebooks** (Theory &amp; Practicals, and optionally a Tutorial) plus an optional **Case Study page** (`co{X}-case.html`); `co{X}-labs.html` carries one CTA card per item, ordered Theory &amp; Practicals → Tutorial → Case Study. The Case Study card links straight to its page (no Colab, no Drive, no download fallback)
- The raw download is a **fallback only** — never the primary action
- The CO1 executed lab record (`co1-lab.html`) was retired and has been **deleted** from the repo — do not reintroduce executed-record pages
- Index tiles: `<a class="btn ghost" href="co{X}-labs.html">Labs</a>`
- Notebook student hygiene: no instructor-only model answers in the shared file (CO1 Tutorial's "INSTRUCTOR ONLY: model answer" cells 18 & 25 were stripped from the site's `co1-tutorial.ipynb` before publishing; strip equivalents before sharing any module's Drive copy)

### Per-module Colab link registry (update when a module ships)

| Module | Colab open link (Drive file ID) |
|---|---|
| CO1 Theory & Practicals | `https://colab.research.google.com/drive/1zpiq14ZD6k69-BjAxwxEKjtEZlutXGev` |
| CO1 Tutorial | `https://colab.research.google.com/drive/14Sc8HgOrB0bkZ7j0x2RxoCbFnIOSDARy` |
| CO2 Theory & Practicals | `https://colab.research.google.com/drive/1NK2sRzwYnoiXMjXuJuntB_C7YFw4jKl7` |
| CO2 Tutorial | `https://colab.research.google.com/drive/19htboXTkco_XmwUdXQU43moq7LEtfvjD` |
| CO3 Theory & Practicals | `https://colab.research.google.com/drive/1GMbYbr6ngDvoeD4-mWZ028XzOkVP7S8g` |
| CO3 Tutorial | `https://colab.research.google.com/drive/1COwBmX-CdQqkEas_XJQcoDydLTN9bzKJ` |
| CO4 Theory & Practicals | `https://colab.research.google.com/github/kalyanamudaykiran/klbs-pfb/blob/main/co4/co4-lab.ipynb` |
| CO4 Tutorial | `https://colab.research.google.com/github/kalyanamudaykiran/klbs-pfb/blob/main/co4/co4-tutorial.ipynb` |
| CO5 Theory & Practicals | `https://colab.research.google.com/github/kalyanamudaykiran/klbs-pfb/blob/main/co5/co5-lab.ipynb` |
| CO5 Tutorial | `https://colab.research.google.com/github/kalyanamudaykiran/klbs-pfb/blob/main/co5/co5-tutorial.ipynb` |
| CO6 Theory & Practicals | `https://colab.research.google.com/github/kalyanamudaykiran/klbs-pfb/blob/main/co6/co6-lab.ipynb` |
| CO6 Tutorial | `https://colab.research.google.com/github/kalyanamudaykiran/klbs-pfb/blob/main/co6/co6-tutorial.ipynb` |

**GitHub method (CO4 onwards, 2026-12-27):** the `Open in Colab` button opens the notebook straight from this repo, so there is no
Drive upload. Pushing a new version of the `.ipynb` updates the lab. Students must use `File → Save a copy in Drive` to keep their work.

When a new module's notebook is uploaded to Drive: share it "anyone with the link – Viewer", copy the link, add the row here, and use its ID in the `co{X}-labs.html` button.

---

## 3 · Stage / Slide Geometry

- `.stage` = `1280 × 720px`, centered, scaled to viewport with `transform: scale(s)`
- All shapes are `<div class="shp" style="left:Lpx;top:Topx;width:Wpx;height:Hpx;…">`
- **No shape may exceed the stage bounds:** `L + W ≤ 1280` and `T + H ≤ 720`
- Slide number div: `left:1150px; top:36px; width:48px; height:29px;` (top-right, text-align right)

---

## 4 · Slide Number Convention

| Slide type | Number color | Position |
|---|---|---|
| Content slides (light bg) | `#4A5568` | top-right, `left:1150px; top:36px` |
| Recap / Checklist (dark/amber bg) | `#8FA3C0` | top-right, `left:1150px; top:36px` |

Title slide, section-divider slides, and activity slides carry **no** number.

---

## 5 · "Next:" Footer (recap + checklist slides only)

Appears on every **`· RECAP`** slide and the final **`CHECKLIST`** slide.

```html
<!-- left:601px top:667px — bottom-right, amber on dark bg -->
<div class="shp" style="left:601px;top:667px;width:618px;height:29px;…">
  <p style="">
    <span style="letter-spacing:0.9px;font-size:19px;color:#F5B041;text-align:right;width:100%">
      Next: CO{X+1} &mdash; {CO{X+1} module name from index.html}
    </span>
  </p>
</div>
```

On the **final CO** slide, change to: `Next: {CO{X+1}} · {module title}`

**Module names (from index.html, use exactly):**
- CO1: Python Fundamentals & Control Flow
- CO2: Data Wrangling with pandas & numpy
- CO3: Relational Data & SQL
- CO4: Programmatic Data Analysis
- CO5: APIs, Data Acquisition & Version Control
- CO6: End-to-End Reproducible Analysis

---

## 6 · Slide Nomenclature (exact strings from PPTX handout)

```
{COX}                         → section divider (COI badge slide)
{COX} / COI{N} / LECTURE {N} → lecture content slides
{COX} / COI{N} / LECTURE {N} · {TOPIC}   → topic sub-slide
{COX} / COI{N} / LECTURE {N} · RECAP     → recap slide
{COX} CHECKLIST                    → final checklist slide
ACTIVITY · {N} MINUTES               → practical activity slide
```

---

## 7 · Bullet Style

All bullet lines use the **inline bullet character** (`&#8226;` = `•`) inside the
same `<span>` as the text — never a separate inline-block span:

```html
<p style="margin-bottom:21px">
  <span style="font-size:37px;color:#14213D">&#8226; {bullet text}</span>
</p>
```

This is the locked format. The earlier `padding-left + inline-block` approach
collapsed visually and is no longer used.

---

## 8 · Code / Output Panel Convention (operator slides)

For slides with a code panel + output panel side-by-side:
- Code panel: right-aligned, `left:601px; top:{y}px; width:616px; height:{h}px`
- Output panel: **directly under** the code panel, same left/width:
  `left:601px; top:{y + h + 10}px; width:616px; height:{h2}px`
- Bullet text / explanation: left half, `left:62px`

---

## 9 · Nav + Keyboard Script (copy verbatim — one per deck page)

- Arrow keys / tap / swipe: advance or go back
- `F`: toggle fullscreen
- Hash routing: `#/N` (N = 1-based slide number)
- `fit()`: scales `.stage` to `min(availW/1280, availH/720)` on every resize

**PPT-HTML decks (CO2, 2026-11-29):** a deck page generated from the PPT-HTML export keeps its own
engine (scroll-snap + hash routing) but gets the same navigation chrome as the CO1 deck, injected as
the `pfb-co2-chrome` layer: a fixed top header (brand / Course crumb / Notes / All modules) and a fixed
bottom bar (prev / counter / next + key hints + progress line; the engine's own `.deck-pager` is
hidden). The engine's scale calc reserves the chrome height, and slide 2 (blank page-number-only
slide in the PPTX export) is dropped in both the DOM sections and the positional `deck-motion`
JSON `slides` array — they must always stay aligned.

**Self-contained SQL export decks (CO3, 2026-12-10):** `co3-theory.html` (source export
`Relational_Data_SQL_Slides.html`, 56 slides) is a *fully self-contained* deck — one `<script>`
owns everything (`.slide` sections, a `#deck` 1920×1080 canvas scaled by `scaleDeck()`, hash
routing via `history.replaceState` + a `hashchange` listener, a TOC overlay, fullscreen and an
idle-hiding `#ui` pill). It is not the PPT-HTML `deck-motion` engine, so there is **no
`deck-motion` JSON and no blank-slide drop** — all 56 sections are kept as-is. It gets the same
`pfb-co3-chrome` layer (top header brand / Course crumb / Notes / All modules; bottom bar
prev / counter / next + TOC + fullscreen + key hints + progress line). Two mechanical patches:
(1) `scaleDeck()` reserves chrome height — `Math.min(window.innerWidth/1920,
(window.innerHeight - 130)/1080)`; (2) the engine's own `#ui` pill and `#progress` bar are hidden
(`display:none !important`), and the chrome's counter/progress line sync from the engine's
`#count` element via `MutationObserver` (the engine navigates with `replaceState`, which fires no
`hashchange` event). If this export is ever regenerated, re-apply both patches; a regeneration
with a new slide count still works because `total` is derived from `querySelectorAll('.slide')`.

---

**Beginner decks (CO4 onwards, 2026-12-27):** `co4-theory.html` uses the CO1 engine and colours (cream content slides, navy dividers,
amber activities, slide number bottom-right as in the live CO1 deck) with CO3's content blocks: code + real output, an "In simple words"
strip, and a Do / Don't pair. CO5 (27 slides) and CO6 (26 slides) follow the same model. Content is laid out with CSS classes, not absolute `.shp` boxes. Rules: **30 slides at most per CO**, one idea
per slide, plain English, one ready-joined table (`co4/data/sales.db`), and no separate recap slides (the checklist closes the module).

---

## 10 · index.html Grid Layout (1–2–2–2)

```
[ Introduction  — full width, amber "INTRODUCTION" kick ]
[ CO1  ·  FUNDAMENTALS ]  [ CO2  ·  DATA WRANGLING ]
[ CO3  ·  RELATIONAL   ]  [ CO4  ·  ANALYSIS         ]
[ CO5  ·  DATA+APIs    ]  [ CO6  ·  CAPSTONE         ]
```

- Active tiles: `<a class="btn" href="co{X}/co{X}-theory.html">Slides</a>
                <a class="btn ghost" href="co{X}/co{X}-notes.html">Notes</a>
                <a class="btn ghost" href="co{X}/co{X}-labs.html">Labs</a>`
- Coming-soon tiles: `class="card soon"` + `<span class="tag-soon">Coming soon</span>`
- Footer: faculty names + coordinator (copy from current index.html footer verbatim)

### Tile promotion (when a module ships)

1. `class="card soon"` → `class="card"`
2. Replace `<span class="tag-soon">Coming soon</span>` with the three active-tile buttons above
3. No other `index.html` edits — and the `intro.html` "Start CO1" button stays as-is

---

## 11 · File Naming

| Purpose | File |
|---|---|
| Theory deck | `co{X}-theory.html` |
| Labs instructions page (Colab download + steps) | `co{X}-labs.html` |
| Lab source notebook (the actual lab, downloaded & run in Colab) | `co{X}-lab.ipynb` |
| Tutorial notebook (optional, Colab + Drive, own card on the labs page) | `co{X}-tutorial.ipynb` |
| Case Study page (optional; direct link, no Colab/Drive; the model answer is never printed on this page) | `co{X}-case.html` |
| Case Study model answer page (linked from the case page) | `co{X}-case-solution.html` |
| Data files the module's notebooks create themselves, kept as optional downloads beside the labs page | `co{X}/data/*.csv` (CO2 ships `data/sales.csv`, `sales_raw.csv`, `products.csv`, `stores.csv`; CO3 ships `retail.db`, `retail_setup.sql`; CO4 ships `sales.db`, CO5 `orders.json`, `rates_sample.json`, `history_sample.json`, CO6 `store_report.csv`, `learners.csv`; the CO4–CO6 notebooks download these from GitHub) |
| Intro deck (shared) | `intro.html` |
| Module index | `index.html` |
| Root favicon (every page links `<link rel="icon" href="{relpath}favicon.ico">`; relative path depends on the page's depth) | `favicon.ico` |
| GitHub Pages 404 (served for any missing path, links back to `index.html`) | `404.html` |
| Sitemap, regenerated on every module ship (lists every `.html` page with its live URL + priority) | `sitemap.xml` |
| Repo description / course metadata | `README.md` |

**CO-level folder layout (locked 2026-11-29):** every module's pages and notebooks live in a `co{X}/` directory
(`co1/co1-labs.html`, `co2/co2-lab.ipynb`, …). Only the shared pages — `index.html`, `intro.html` and this
`TEMPLATE.md` — sit at the repo root. Links *inside* a `co{X}/` folder use `../index.html` for the hub;
root pages link *into* a module as `co{X}/co{X}-….html`. Move-on-rebuild: when a module ships, create its
folder and keep all its files together, so a downloaded repo reads one folder per CO.

---

## 12 · Verification Checklist (run before marking a module done)

- [ ] All slide numbers top-right, none at `top:667` (bottom)
- [ ] No shape exceeds `left+width>1280` or `top+height>720`
- [ ] All `href` / `src` targets exist on disk (no broken links)
- [ ] Recap + checklist slides have `Next: CO{X+1} — …` footer
- [ ] Bullet lines use inline `&#8226;` format
- [ ] Operator slides: output panel directly under code panel, same left/width
- [ ] Headers are minimal: theory + labs pages show `All modules` only; intro keeps its `Start CO1` CTA (see §2)
- [ ] Labs page: `Download Colab file` button uses the `download` attribute (file downloads, never opens) and the 5-step + what's-inside sections are present
- [ ] Notebook ships blank: zero pre-loaded outputs, no instructor-only cells
- [ ] Screenshots at `2560×1440` for all content slides, spot-check `1280×760`
