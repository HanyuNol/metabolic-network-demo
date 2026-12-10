# Metabolic Network — Interactive Demo

A single-file, offline-first interactive map of human metabolism, built for the
Biochemistry II comprehensive homework.

**Open the demo:** https://HanyuNol.github.io/metabolic-network-demo/

The page is one self-contained HTML file: no server, no network requests, no
external CDN. It includes the 25 pathway views, the regulation matrix, the route
explorer, comparison view and the 80-question self-test.

Source code and course materials are kept separately and are not part of this
public demo repository. This page is shared for course review only; please do
not redistribute the course-derived content.

On phones the layout switches automatically: the map goes full-screen, the detail
card becomes a bottom sheet, and Overview reflows the 13 pathway blocks into a portrait two-column graph with larger labels, keeping every inter-pathway flow line. Tap a line to see its hub metabolite in a bottom toast. Drag with one finger to pan; pinch with two to zoom.

Four visual themes are built in: **Atlas** (paper atlas), **Blueprint**
(technical grid), **Bauhaus** (poster), and **Botanical** (parchment).
Quiz answers include courseware page references; a text-only public workbench is included as `workbench.html`; slide images remain local-only.

**Compact mode** is on by default: enzymes are small dots, hover to reveal
the enzyme name/EC, click for the detail card. Maps fit their actual content
instead of the full canvas.
