# SVG Grid Viewer

**A read-only SVG viewer on a millimetre grid** — built for a TAS1O laser-cutting unit, so students can check the SVG they exported from Tinkercad before it goes to the cutter.

Upload (or drag in) an SVG and it's drawn over a 1 mm grid with a darker line every 10 mm and a heavier one every 100 mm. Zoom, pan and measure to see whether the drawing is really the size it's supposed to be.

No build step, no dependencies, no backend. It's one `index.html` that runs entirely in the browser.

**The file never leaves the device.** It's read with `FileReader` and drawn into the page; nothing is uploaded anywhere, and nothing is saved between sessions.

## What students do

1. In Tinkercad, open the design and choose **Export → For Lasercutting → SVG**.
2. Open the viewer and drop that `.svg` file onto the page.
3. Zoom in and check the drawing against the grid.

## The grid is true millimetres

Tinkercad's laser export states its size in millimetres (`width="112mm"`) with a `viewBox` whose user units match one-to-one, so one grid square really is 1 mm. The viewer works this out for itself rather than assuming it:

- It reads the root `width`/`height` (in `mm`, `cm`, `in`, `pt`, `pc` or `px`) and divides by the `viewBox` size to get millimetres per user unit.
- If there's no `viewBox`, the declared units are used directly.
- With neither, user units are treated as CSS pixels (96 per inch) and the panel says so — sizes are then a best guess, not a measurement.

The drawing keeps its original coordinates, so the numbers on the grid match the coordinates in the file. Tinkercad centres its exports on the origin, which is why the drawing usually straddles 0 (the slightly heavier axis lines).

Grid levels drop out as you zoom out, once their lines would be closer than a few pixels apart — so the 1 mm grid appears only when you're zoomed in far enough to use it.

## Controls

| Action | Mouse / trackpad | Touch | Key |
| --- | --- | --- | --- |
| Zoom | Scroll over the drawing | Pinch | `+` / `-` |
| Pan | Drag | Drag | — |
| Fit to view | **Fit** button | **Fit** button | `F` or `0` |
| Show/hide grid | **Grid** button | | `G` |
| Measure | **Measure** button, then click two points | | `M` |

**Contrast** swaps the file's own colours (Tinkercad exports near-invisible 0.001 mm red hairlines) for high-contrast lines at a fixed on-screen width, so the drawing stays visible at any zoom. Turn it off to see the file's real colours.

Readouts: cursor position in mm (bottom left), a scale bar (bottom right) and the current zoom in px/mm (toolbar). The dashed tan rectangle is the document edge; the dashed orange one is the bounding box of the actual artwork.

## The panels

**Drawing size** — the artwork's bounding box in mm, the document size, the units found in the file, and the total length of all cut lines (useful as a rough proxy for cutting time).

**File contents** — how many shapes, how many separate outlines (each `M` in a path starts a new one, so a four-panel shadow box reads as four or more), the stroke colours declared in the file, and the file size.

**Checks** — plain-language notes on things worth a second look before cutting:

- whether the file's units are real millimetres
- shapes sitting outside the document edge
- hairline strokes (expected and correct for a Tinkercad laser export)
- fill colours, which a cutter ignores — only outlines are cut
- live text, which must be converted to outlines before cutting
- embedded images, which aren't cut lines

These are advisory. The viewer never modifies the file, and it isn't a substitute for the cutter's own software.

## Running it locally

Open `index.html` in a browser — that's all. Or serve the folder:

```sh
python3 -m http.server 8000
```

## Deploying

A static site with nothing to build. On Netlify, connect the repo and accept the defaults (`netlify.toml` sets the publish directory to the repo root and leaves the build command empty), or drag the folder onto the Netlify dashboard.

## Examples

`examples/shadow-box-110x90.svg` is a Tinkercad laser export of four 110 × 90 mm panels — a known-good file for checking that the grid reads true: each panel should measure exactly 110 mm across and 90 mm down.

## Notes

Uploaded markup is sanitised before it's put in the page: scripts, event handlers, animation elements and references to anything outside the file itself are stripped. The SVG is rendered, never executed.
