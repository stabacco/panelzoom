# PanelZoom

A single-file, zero-dependency comic book reader web app with automatic panel detection, smooth damped zoom animations, touch support, and keyboard navigation.

## Features

- **Panels Mode (Guided View)**: Automatic client-side grid/gutter detection using recursive XY-Cut on a downscaled offscreen `<canvas>` (supports white, cream, dark/noir, and colored gutters). Click or tap any panel to smoothly center and zoom with spotlight focus.
- **Full Zoom & Lens Modes**: Click/tap to toggle zoom and move/drag smoothly without holding a button down. Scroll the wheel while zoomed to adjust magnification (`1.5×`–`5.0×`). On touch devices, **Lens** mode offsets above your finger.
- **Load Comics Locally or by URL**:
  - Drag & drop or open **image files** (JPG, PNG, WebP, GIF, AVIF, SVG)
  - Open a **folder of images** (natural filename sort)
  - Open **`.cbz` / `.zip` archives** directly in the browser (pure JS using `DecompressionStream`)
  - Load a **URL list** or **URL range** (`{num}` placeholder or inline `{01..24}` shorthand)
  - Built-in 4-page original SVG demo comic (*Midnight Frequency #1*)
- **Reader Controls**: Single-page / two-page spread (`1` / `2`) with optional cover-alone offset, `LTR` / `RTL` reading direction, Fit Height / Fit Width, collapsible thumbnail strip (`T`), fullscreen (`F`), and persistent `localStorage` preferences.

## Controls & Shortcuts

| Input | Action |
| --- | --- |
| Click / Tap | Frame a comic panel (`Panels` mode) or toggle zoom |
| `I` / `J` / `K` / `L` | Move spatially between panels (Up / Left / Down / Right) |
| `←` / `→` / `Space` | Step panel-by-panel when framed, or flip pages |
| `G` | Show/hide detected panel grid overlay |
| `M` | Cycle `Panels` / `Full Zoom` / `Lens` modes |
| Scroll (zoomed) | Adjust zoom magnification (`1.5×`–`5.0×`) |
| `1` / `2` | Single page / Two-page spread |
| `Z` | Cycle default zoom level (`2×` / `2.5×` / `3×` / `4×`) |
| `T` | Toggle thumbnail strip |
| `F` | Toggle fullscreen |
| `Home` / `End` | Jump to first / last page |
| `Esc` / Right-click | Exit zoom |

## Local Usage

Open `index.html` directly in any modern browser—no build step required.
