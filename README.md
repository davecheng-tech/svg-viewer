# Laser Cutter SVG Viewer

**A read-only SVG viewer on a millimetre grid** — built for a TAS1O laser-cutting unit, so students can check the SVG they exported from Tinkercad before it goes to the cutter.

Upload (or drag in) an SVG and it's drawn over a 1 mm grid with a darker line every 10 mm and a heavier one every 100 mm. Zoom, pan and measure to see whether the drawing is really the size it's supposed to be, and switch on **Caution** to find narrow features that can burn on the cutter or snap afterwards.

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
| Fit whole drawing | **Fit all** button | **Fit all** button | `F` or `0` |
| Fill the view with its width | **Fit width** button | **Fit width** button | `W` |
| Show/hide grid | **Grid** button | | `G` |
| Caution areas | **Caution** button | | `C` |
| Measure | **Measure** button, then click two points | | `M` |

Shadow box exports are tall, narrow strips of panels, so **Fit all** leaves them a sliver in a wide window — **Fit width** fills the view with the drawing's width and lets you pan down through the panels.

**Contrast** switches between the two line styles. Unlit — the default — redraws every line dark at a fixed on-screen width, which a file has to open in because Tinkercad exports 0.001 mm red hairlines that render as nothing at all. Lit shows the file's own bright red. Lit is the loud state, so the button reads the same way round as Grid and Caution.

Readouts: cursor position in mm (bottom left), a scale bar (bottom right) and the current zoom in px/mm (toolbar).

## The panels

**Drawing size** — the artwork's bounding box in mm, the document size, the units found in the file, and the total length of all cut lines (useful as a rough proxy for cutting time).

**File contents** — how many shapes, how many separate outlines (each `M` in a path starts a new one, so a four-panel shadow box reads as four or more), the stroke colours declared in the file, and the file size.

**Checks** — short verdicts on things worth a second look before cutting: whether the units are real millimetres, shapes outside the document edge, fill colours (a cutter only cuts outlines), live text that needs converting to outlines, embedded images, and a one-line summary of the caution areas below.

There is deliberately no "hairline strokes OK" line. Hairlines are the normal output of the export students were told to do, and a check that passes on every correct file teaches them to skim the panel.

**Caution areas** — see below. Appears when the mode is on.

These are advisory. The viewer never modifies the file, and it isn't a substitute for the cutter's own software.

## Caution areas

Narrow features cook. Two cuts a couple of millimetres apart leave a ribbon of material with too little mass to carry the heat away, and the second cut goes into stock the first one already warmed; on corrugated the ribbon can curl off the bed and lose its heat sink entirely. Mesh, netting and hatching are the usual culprits.

What matters is not the closest approach anywhere — a triangle tip is fine — but **how far the geometry runs close to itself**. So the viewer samples every path, gives each sample its distance to non-adjacent geometry, and flags a stretch only where that distance stays both small *and* roughly constant. A taper opens out quickly and is left alone; a slot, a mesh bar or a thin ribbon does not and is highlighted.

Because it measures between cut *lines*, it catches thin solids and narrow gaps alike — they are the same geometry seen from either side.

"Opens out quickly" is judged on each side of a point separately, not across it. A centred measurement is zero at the tip of a V — the gap widens by the same amount in both directions — so every taper tip would read as perfectly parallel. That mistake is invisible at a long minimum run and floods the panel at a short one.

The comparison looks the same distance along the outline each way, staying inside that subpath and wrapping round if it is closed. A neighbouring point with no match at all counts as the full threshold rather than as unknown: nothing nearby means the gap is opening out, which is the opposite of a reason to flag it.

Defaults match the classroom rule of "no solids or gaps under 4 mm", treated as a soft limit:

| Setting | Default | Meaning |
| --- | --- | --- |
| Gap | 4 mm | flag anything closer than this |
| Run | 6 mm | ...but only if it stays close for at least this far, *at that gap* |
| — | under 3.5 mm | **Very close** (red) rather than **Close** (amber) |

**The length needed falls away as the gap tightens**, as `Run × (gap ÷ Gap)²`, never below 1 mm:

| gap | length needed |
| --- | --- |
| 4 mm | 6 mm (the full Run) |
| 3 mm | 3.4 mm |
| 2 mm | 1.5 mm |
| 1 mm | 1 mm (the floor) |

That is because two different failure modes are in play. Heat needs *sustained* proximity — a long thin ribbon cooks. Fragility doesn't: a 1 mm neck snaps however short it is, and the cutter may well take one side of it, travel away around the shape, and come back cool, so it never burns at all. A fixed length rule catches the first and misses the second, and a gently sloped one still misses necks a few millimetres long.

Both are editable in the toolbar, since the right number depends on the material: a 1 mm ribbon in 3 mm corrugated is far worse than in 1.5 mm greyboard.

The panel itself shows no measurements — students get a numbered list of areas labelled **Very close** or **Close**, most serious first (by severity, then by how far it runs), and clicking one zooms to it. The millimetres are what drive the colours, but a student doesn't need to read "1.2 mm over 9 mm" to know to go and fix it; the two editable thresholds above are the teacher-facing control.

**What it can't know** (deliberately kept here rather than in front of students, where it was just noise): this is geometry, not a thermal model. It knows nothing about material, thickness, power, speed, air assist, number of passes, or the order the cutter takes the paths in — and cut order strongly affects heat build-up. Engraved and rastered regions are a different risk it doesn't model at all. A clear result means "worth a second look passed", never "safe to cut". Supervise the machine.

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
