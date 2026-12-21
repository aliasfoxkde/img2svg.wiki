# Troubleshooting

## Trace looks wrong

**Thick borders around shapes**
- Reduce **curve smoothing** (try 1–3 instead of 5+)
- Lower **remove tiny details** (`simplify`) to 1–2
- Check if **remove background** is enabled when it shouldn't be

**Missing fine details**
- Increase **trace resolution** (try 900–1300 px)
- Reduce **line cleanup** to 0–1
- Lower **curve smoothing** to preserve sharp corners

**Colors look washed out or wrong**
- Try **vivid** palette mode instead of balanced
- Increase **color layers** (`quantize_k`) for more detail
- Check if the image has a gradient that's being detected incorrectly

**Background not removed**
- Enable **remove background** checkbox
- For images with complex backgrounds, try increasing **remove tiny details** to 5–9
- Some images have backgrounds that blend into the subject (e.g., soft fur on pale backdrop) — preserve background in these cases

## Performance issues

**Trace is slow**
- Lower **trace resolution** (try 500–700 px)
- Reduce **color layers** to 4–8
- Increase **remove tiny details** to skip small regions

**Browser tab becomes unresponsive**
- Tracing runs in a Web Worker, so the UI should stay responsive
- If it freezes, check browser console for errors
- Try a smaller image or lower resolution

## Export issues

**SVG file is very large**
- Reduce **color layers** (fewer colors = fewer paths)
- Increase **remove tiny details** to skip small paths
- Enable **minify SVG** in export options

**Raster export looks blurry**
- Increase **trace resolution** before exporting
- Check the **scale** factor in raster export options
- Some formats (JPG, WEBP) use compression that can reduce quality

**PDF/EPS/DXF export fails**
- Ensure the SVG is valid (try opening it in a browser first)
- Check that all paths have valid coordinates
- Vector exports omit paths marked `display="none"` — this is intentional

## Common errors

**"Decode failed"**
- Image format may not be supported (try PNG, JPG, WEBP, TIFF)
- File may be corrupted
- For JPEG XL, ensure the on-demand decoder loaded successfully

**"Trace failed"**
- Image may be too large (try resizing to 2000 px max)
- Check browser console for detailed error
- Try switching between Potrace and VTracer engines

**"Export failed"**
- Output format may not be supported in your browser
- Check available memory (large images + high resolution can exceed limits)
- Try a different export format

## Getting help

- Check the [FAQ](https://github.com/aliasfoxkde/img2svg/wiki/FAQ) for common questions
- Search [existing issues](https://github.com/aliasfoxkde/img2svg/issues) before opening a new one
- Include browser version, image format, and settings when reporting bugs

---

**Navigation:** [Home](https://github.com/aliasfoxkde/img2svg/wiki/Home) · [Getting started](https://github.com/aliasfoxkde/img2svg/wiki/Getting-Started) · [Usage](https://github.com/aliasfoxkde/img2svg/wiki/Usage) · [Engines](https://github.com/aliasfoxkde/img2svg/wiki/Engines) · [Development](https://github.com/aliasfoxkde/img2svg/wiki/Development) · [FAQ](https://github.com/aliasfoxkde/img2svg/wiki/FAQ) · [Source](https://github.com/aliasfoxkde/img2svg) · [Live demo](https://aliasfoxkde.github.io/img2svg)
