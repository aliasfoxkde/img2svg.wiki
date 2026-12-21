# Architecture

## Pipeline

```text
file / blob
  -> decode        browser codecs first (EXIF orientation, ICC), Rust decoders as fallback
  -> prepare       background removal, blur, resize, gradient detection, palette, assignments
  -> trace         Potrace per color layer (default) or VTracer
  -> post-process  speck removal, coordinate precision
  -> edit          color layers (recolor/hide/merge/delete), brightness/contrast/saturation/hue
  -> export        SVG, SVGZ, ZIP, PDF, EPS, DXF, PNG, JPG, WEBP, TIFF, AVIF
```

## Crates

- **`crates/core`**: all engine logic, no DOM. Modules: `preprocess` (resize, palette, layers, background), `gradient`, `trace` (entry point and VTracer), `svg` (path parsing, transforms, cleanup), `edit` (layer and color edits), `raster` (rasterization for raster exports), `export` (format writers), `settings` and `auto` (types and per-image detection).
- **`crates/web`**: the Leptos CSR app. Browser-only concerns: decoding through canvas, the tracing Web Worker, history in localStorage, downloads, and the UI.
- **`crates/server`**: axum API over the same engine for the legacy dashboard.
- **`crates/jxl-decode`**: JPEG XL decoder compiled as its own wasm module and loaded on demand.

## Web worker protocol

The main thread posts `{width, height, data, settings}` to the worker. The worker replies with `{svg}` or `{error}`. Tracing never blocks the UI; the progress bar is driven by the worker lifecycle on the main thread.

## Design decisions

- **Match Sharp's behavior, don't port Sharp.** libvips is a native C stack; the browser path uses browser codecs with Rust fallbacks and premultiplied-alpha resizing.
- **Potrace is the default** because it reproduces the original converter's per-layer masks; VTracer is offered for smoother color regions.
- **Layer overlap is optional** and confined to the traced silhouette. Neighboring Potrace contours are smoothed independently and can leave hairline gaps; setting `seam_overlap > 0` overlaps only inside the silhouette to close them without growing the outer shape.
- **Exports:** `minify_svg` strips internal `data-*` attributes and inter-tag whitespace for smaller SVG/SVGZ downloads. Vector exports (`PDF`, `EPS`, `DXF`) omit paths marked `display="none"`.

---

**Navigation:** [Home](https://github.com/aliasfoxkde/img2svg/wiki/Home) · [Getting started](https://github.com/aliasfoxkde/img2svg/wiki/Getting-Started) · [Usage](https://github.com/aliasfoxkde/img2svg/wiki/Usage) · [Engines](https://github.com/aliasfoxkde/img2svg/wiki/Engines) · [Development](https://github.com/aliasfoxkde/img2svg/wiki/Development) · [FAQ](https://github.com/aliasfoxkde/img2svg/wiki/FAQ) · [Source](https://github.com/aliasfoxkde/img2svg) · [Live demo](https://aliasfoxkde.github.io/img2svg)
