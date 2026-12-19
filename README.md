# Kuala Lumpur Debate Orators Camp website

Static website for the Kuala Lumpur Debate Orators Camp (December 2026, TEDOH, Kuala Lumpur),
published at https://bootcamp.kualalumpurdebate.com with GitHub Pages (deployed from the `main` branch).

- `index.html` – camp landing page
- `school-package.html` – School Package page (`international-school-package.html` redirects there)
- `young-adults.html` – redirects to the main page (the one-day Young Adults session has ended)
- `assets/` – photos, logos and the downloadable camp pack PDF
- `_pack/` – sources for the camp pack PDF (see below)

The design is edited on the "Kuala Lumpur Debate Orators Camp Landing Page" canvas and re-exported here,
so make changes on the canvas rather than editing the HTML by hand.

## Camp pack PDF (the "Download the full schedule (PDF)" button)

`assets/KL-Debate-Orators-Camp-2026-Camp-Pack.pdf` is built from:

1. `_pack/brief.html` – the camp brief (front page), one page with the three posters (`assets/camp-poster-1..3.jpg`) and the fees, school package and FAQs page (last page)
2. `_pack/schedule-source.pdf` – the four schedule pages, exactly as designed

When the schedule changes, replace `_pack/schedule-source.pdf` with the new PDF (same file name), then rebuild:
`cd _pack && npm ci && node render.js && python3 build_pack.py` (needs Python with `pymupdf` and `pypdf`),
and commit the updated `assets/KL-Debate-Orators-Camp-2026-Camp-Pack.pdf`. GitHub Pages publishes it from `main`.
If the schedule still says "KL DEBATE CAMP" or ages "7 to 20" / "16–20", the build fixes those to
"KL DEBATE ORATORS CAMP" and 19 automatically.

## Re-exporting from the canvas
`_tools/build.py` converts the canvas artboards (`Main.dc.html`, `Schools.dc.html`, `YoungAdults.dc.html`) into the three pages.
It needs the canvas files and a JSON map of canvas file ids to local files:
`python3 _tools/build.py <canvas project folder> <assets_map.json> <output folder>`.
