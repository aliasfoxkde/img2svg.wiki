# Sample Gallery

The app includes a curated set of sample images to demonstrate different tracing scenarios. Load a sample with the **Load random sample** button or browse the `samples/` directory in the repository.

## Categories

### Flat color illustrations
- **Spring bird**: Clean shapes, small palette. Good for color grouping and background removal.
- **Low-poly fox**: Large flat polygons, earthy colors. Use vivid palette with minimal cleanup.
- **Mount Fuji poster**: Limited red/black/white. Remove white field, vivid palette keeps graphic colors.

### Line art
- **Iris study**: Fine black contours, pale background. Grayscale with minimal cleanup.
- **Line art face**: Thin contours, small details. Grayscale tracing with light cleanup.

### Patterns
- **Rosette**: Repeated petals, thin outlines. Compare balanced and vivid palettes.
- **Circle pattern**: Dense rings with enclosed holes. Fine tracing, little smoothing.
- **Flower pattern**: High-detail floral repeat. High resolution, low simplification.
- **Wavy pattern**: Curved bands, narrow channels. Low curve smoothing, keep details.

### Black and white
- **Japanese symbol (love)**: Bold calligraphic mark. Two grayscale layers, remove white edge.
- **Japanese temple**: High-contrast silhouette, fine gaps. Keep cleanup low for details.

### Photos
- **Cute cat**: Soft fur colors, pale green backdrop. Preserve background (tones blend into subject).

### Sketches
- **Parrot face**: Pencil-style. VTracer with balanced palette, remove paper background.
- **Flower sketch**: Loose pencil strokes. VTracer with vivid palette, background removal.
- **Lion sketch**: Shaded pencil portrait. VTracer with balanced palette preserves tonal range.

## Recommended settings

Each sample has tuned defaults in `crates/web/samples/manifest.json`. The app applies these automatically when you load a sample. Key parameters:

- **Color layers** (`quantize_k`): 2–16 depending on complexity
- **Trace resolution**: 500–1300 px based on image size
- **Curve smoothing**: 1–5 (lower for line art, higher for photos)
- **Remove tiny details** (`simplify`): 1–9 (higher for noisy images)
- **Line cleanup** (`cleanup`): 0–2 (lower preserves fine details)
- **Remove background**: enabled for most samples
- **Tracer**: Potrace (default) or VTracer (smoother color regions)

---

**Navigation:** [Home](https://github.com/aliasfoxkde/img2svg/wiki/Home) · [Getting started](https://github.com/aliasfoxkde/img2svg/wiki/Getting-Started) · [Usage](https://github.com/aliasfoxkde/img2svg/wiki/Usage) · [Engines](https://github.com/aliasfoxkde/img2svg/wiki/Engines) · [Development](https://github.com/aliasfoxkde/img2svg/wiki/Development) · [FAQ](https://github.com/aliasfoxkde/img2svg/wiki/FAQ) · [Source](https://github.com/aliasfoxkde/img2svg) · [Live demo](https://aliasfoxkde.github.io/img2svg)
