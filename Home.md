# PixCore Wiki

Lightweight, buffer-in / buffer-out image processing and canvas creation for Node.js — no native dependencies, no compilation step.

> Built and tested for use with Bail-Lite — includes a WhatsApp-sticker EXIF writer out of the box.

## Navigation

- [Getting Started](#getting-started)
- [Core API](#core-api)
- [Transformations](#transformations)
- [Color Operations](#color-operations)
- [Filters](#filters)
- [Geometric Operations](#geometric-operations)
- [Alpha Operations](#alpha-operations)
- [Canvas API](#canvas-api)
- [Output Formats](#output-formats)
- [WebP Metadata Encoding](#webp-metadata-encoding)
- [Supported Formats](#supported-formats)
- [Design Notes](#design-notes)
- [License](#license)

---

## Getting Started

### Install

```bash
npm install pixcore
```

### Quick Start

```js
import { read, createCanvas } from 'pixcore'

// Process an existing image
const img = await read(buffer)
const out = await img
    .resize(500, 500, { fit: 'cover' })
    .sharpen(0.5)
    .toBuffer({ format: 'jpeg', quality: 85 })

// Create an image from scratch
const canvas = createCanvas(500, 500, { background: '#fff9e6' })
canvas
    .rect({ x: 10, y: 10, width: 480, height: 480, radius: 24, fill: '#fff9e6', stroke: '#2b2b2b', strokeWidth: 6 })
    .circle({ x: 250, y: 200, radius: 80, fill: '#ffd166' })
await canvas.text('Hello!', { x: 250, y: 350, size: 48, color: '#2b2b2b', align: 'center', font: './Menlo-Bold.ttf' })

const canvasImg = PixCore.fromCanvas(canvas)
const buffer = await canvasImg.toBuffer({ format: 'png' })
```

---

## Core API

| Method | Description |
|---|---|
| `read(buffer)` | Decodes a PNG, JPEG, or WebP buffer into a PixCore instance. Format is auto-detected from magic bytes. |
| `metadata()` | Returns format, dimensions, alpha usage, and original file size. |
| `stats()` *(async)* | Returns per-channel mean values (R, G, B, A). |

```js
const img = await read(buffer)

img.metadata()
// { format: 'jpeg', width: 1920, height: 1080, channels: 4, hasAlpha: false, size: 482103, space: 'srgb' }

await img.stats()
// { channels: [{ mean }, { mean }, { mean }, { mean }] }
```

---

## Transformations

| Method | Description |
|---|---|
| `resize(width, height, { fit })` | Resize; omit a dimension to preserve aspect ratio. `fit`: `'fill'` (default), `'cover'`, `'contain'`. |
| `extract({ left, top, width, height })` | Crop to a rectangle. |
| `extend({ top, bottom, left, right, background })` | Pad the canvas. `background` is `[r, g, b, a]`. |
| `trim({ threshold, background })` | Trim uniform borders (auto-detected if `background` omitted). |
| `composite(layers)` *(async)* | Alpha-blend overlay images onto the current image. |

```js
img.resize(300, 300, { fit: 'cover' })
img.extract({ left: 10, top: 10, width: 200, height: 200 })
img.extend({ top: 20, bottom: 20, left: 20, right: 20, background: [255, 255, 255, 255] })
img.trim({ threshold: 5 })
await img.composite([{ input: logoBuffer, left: 10, top: 10 }])
```

---

## Color Operations

| Method | Description |
|---|---|
| `grayscale()` / `greyscale()` | Convert to grayscale (luminance-weighted). |
| `negate()` | Invert RGB channels. |
| `normalize()` / `normalise()` | Stretch contrast to full 0–255 range per channel. |
| `tint([r, g, b])` | Multiply each channel toward a target color. |

---

## Filters

| Method | Description |
|---|---|
| `blur(radius = 2)` | Separable box blur. |
| `sharpen(amount = 1)` | 3×3 Laplacian-style sharpen. |

---

## Geometric Operations

| Method | Description |
|---|---|
| `flip()` / `flop()` | Vertical / horizontal mirror. |
| `rotate(degrees = 90)` | Rotate by a multiple of 90°. |

---

## Alpha Operations

| Method | Description |
|---|---|
| `ensureAlpha()` | No-op (internal format is always RGBA); kept for API parity. |
| `removeAlpha()` | Flattens alpha channel to fully opaque. |

---

## Canvas API

### Setup

```js
const canvas = createCanvas(500, 500, { background: '#fff9e6' })
```

### Shape methods

| Method | Description |
|---|---|
| `canvas.rect({ x, y, width, height, radius, fill, stroke, strokeWidth })` | Rectangle (rounded if `radius` set). |
| `canvas.circle({ x, y, radius, fill, stroke, strokeWidth })` | Circle centered at `x, y`. |
| `canvas.ellipse({ x, y, rx, ry, fill, stroke, strokeWidth })` | Ellipse centered at `x, y`. |
| `canvas.line({ x1, y1, x2, y2, color, width })` | Line with optional thickness. |
| `canvas.path({ commands, fill, stroke, strokeWidth })` | Custom path via SVG-like commands. |
| `canvas.arc({ x, y, radius, startAngle, endAngle, fill, stroke, strokeWidth })` | Arc (angles in radians). |
| `canvas.polygon({ points, fill, stroke, strokeWidth })` | Polygon from `{ x, y }` points. |
| `canvas.triangle({ x1, y1, x2, y2, x3, y3, fill, stroke, strokeWidth })` | Triangle. |
| `canvas.star({ x, y, points, outerRadius, innerRadius, fill, stroke, strokeWidth })` | Star. |
| `canvas.gradient({ type, from, to, stops })` | Linear or radial gradient. |

### Text methods

| Method | Description |
|---|---|
| `canvas.text(str, { x, y, size, color, font, align, strokeColor, strokeWidth })` | Draws text. Requires `opentype.js` and a font file. |
| `canvas.textBg(str, { x, y, size, color, font, align, bg, bgPadding, borderRadius })` | Draws text with a background box. |

### Conversion

```js
const img = PixCore.fromCanvas(canvas)
const buffer = await img.toBuffer({ format: 'png' })
```

---

## Output Formats

| Method | Description |
|---|---|
| `.jpeg(opts)` / `.png(opts)` / `.webp(opts)` | Sets output format/options ahead of `.toBuffer()`. |
| `.toBuffer(opts)` *(async)* | Encodes the pipeline and returns a Buffer. Defaults to jpeg quality 80. |

```js
await img.toBuffer({ format: 'jpeg', quality: 85 })
await img.toBuffer({ format: 'png' })
await img.toBuffer({ format: 'webp', quality: 80 })
```

---

## WebP Metadata Encoding

Passing `exif` when encoding to WebP embeds pack name, author, and emoji categories directly into the output — writing a real EXIF chunk into the WebP RIFF container (synthesizing a VP8X chunk if needed), matching what WhatsApp clients read.

```js
const sticker = await img.toBuffer({
    format: 'webp',
    exif: {
        packname: 'My Sticker Pack',
        author: 'The Author',
        categories: ['😂']
    }
})
```

---

## Supported Formats

| Format | Read | Write |
|--------|:----:|:-----:|
| PNG    | ✅   | ✅    |
| JPEG   | ✅   | ✅    |
| WebP   | ✅ (optional) | ✅ (optional) |

---

## Design Notes

- Internal pixel representation is always raw RGBA (`Uint8Array`), regardless of source or target format.
- Pipeline operations (resize, crop, blur, etc.) run eagerly — no deferred execution graph like sharp's libvips pipeline.
- **Quality-preserving downscaling**: box-averaging (mipmap-style) before the final bilinear pass to avoid aliasing.
- **Exact stroke geometry**: canvas shapes use exact geometric offsets so corners stay consistent even with thick strokes.
- `.metadata().size` reports the original input buffer's byte size, not a recomputed size — matches sharp's behavior.
- `blur`/`sharpen` use simple algorithms (box blur, Laplacian sharpen), not sharp's Gaussian kernels — close enough for typical bot use, not pixel-identical.

---

## License

MIT
