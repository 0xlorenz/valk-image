# valk-image

Decode, encode, filter, composite, and analyze images in pure Valk across 9 formats with zero external dependencies.

**[Documentation](https://0xlorenz.github.io/valk-image/) · [Step-by-Step Guide](https://0xlorenz.github.io/valk-image/tutorial.html) · [Operations Gallery](https://0xlorenz.github.io/valk-image/gallery.html) · [API Reference](docs/api.md)**

![valk-image processing pipeline preview](site/images/hero-pipeline.png)

## Install

Requires Valk 0.12.0 or newer.

```sh
vman install github.com/0xlorenz/valk-image
```

## Quick start

Read any supported format, resize cleanly, apply filters, and write by extension:

```valk
use image

fn main() {
    let photo = image.read("photo.jpg") ! panic("Cannot read photo: " + E.message)
    let thumb = photo.cover(300, 200) ! panic("Cannot resize: " + E.message)
    let crisp = thumb.sharpen(1.5, 1.0).contrast(1.15)
    crisp.write("thumb.webp") ! panic("Cannot write thumbnail: " + E.message)
}
```

Want to walk through canvas drawing, resizing, filters, watermarks, and streaming thumbnail pipelines? Follow the **[Step-by-Step Guide](https://0xlorenz.github.io/valk-image/tutorial.html)**.

## Highlights

- **9 formats in pure Valk** — Read & write PNG, JPEG (baseline & progressive decode, EXIF auto-orient), WebP (lossy, lossless & animated), GIF (still & animated), BMP, QOI, Netpbm (P1–P7), TGA, and ICO.
- **High-quality resizing & geometry** — `resize`, `fit`, `cover`, `contain`, `crop`, `pad`, `flip_*`, `rotate_90/180/270`, and `transpose` with premultiplied alpha and 5 kernels (`nearest`, `box`, `bilinear`, `bicubic`, `lanczos`).
- **Color, blur & convolution filters** — `grayscale`, `sepia`, `invert`, `brightness`, `contrast`, `gamma`, `threshold`, `saturate`, `hue_rotate`, separable Gaussian `blur`, O(W×H) `blur_box`, unsharp-mask `sharpen`, and 2D `convolve`.
- **2D drawing & blend modes** — Clipped, alpha-aware `draw_pixel`, `draw_line`, `draw_rect`, `draw_circle`, `fill_circle`, `blit`, and 9 `BlendMode`s (`src_over`, `multiply`, `screen`, `overlay`, `darken`, `lighten`, `add`, `difference`, `copy`).
- **Analysis & perceptual diff** — 256-bin R/G/B/A/luma `histogram()`, `average_color()`, 15-bit `dominant_color()`, `equals(other, tolerance)`, `mse()`, `psnr()`, and pixelwise `diff()`.
- **DoS-safe & streaming ready** — Header-only `probe()` / `probe_file()`, configurable `DecodeOptions` limits, reusable `Resizer`, zero-alloc `*_in_place` / `*_into` APIs, and `io.Writer` streaming encoders. See the **[Operations Gallery](https://0xlorenz.github.io/valk-image/gallery.html)**.

<details>
<summary><strong>High-performance, streaming &amp; zero-allocation APIs</strong></summary>

Alongside the simple allocating APIs, `valk-image` provides zero-copy, buffer-reusing, and streaming variants for servers and hot loops:

| Task | Ergonomic API | Streaming / Zero-Alloc API |
| :--- | :--- | :--- |
| Header probing | `image.detect_format(data)` | `image.probe(data)`, `image.probe_file(path)` |
| Bounded decode | `image.decode(data)`, `image.read(path)` | `image.decode_with(data, opts)`, `image.read_with(path, opts)` |
| Streaming encode | `img.encode_png()`, `img.encode_jpeg(85)`, `img.write(path)` | `img.encode_*_into(writer)`, `img.write_to(writer, format)` |
| Cached resampling | `img.resize(w, h, filter)` | `resizer.resize(src, w, h)`, `resizer.resize_into(src, dst)` |
| Buffer-reusing ops | `img.crop(...)`, `img.to_rgba()`, `img.blur(sigma)` | `crop_into`, `convert_into`, `resize_into`, `blur_into`, `blur_box_into` |
| In-place transforms | `img.flip_horizontal()`, `img.grayscale()`, `img.contrast(1.2)` | `flip_*_in_place`, `rotate_180_in_place`, `*_in_place` on all color &amp; alpha ops |

```valk
use image
use valk.io

fn make_avatar(data: local &[u8], out: io.Writer) !image.ImageError {
    let info = image.probe(data) !>
    if info.width > 8192 || info.height > 8192 : throw .too_large("Image too large")
    let opts = image.DecodeOptions { max_pixels: 16 * 1024 * 1024, max_width: 8192, max_height: 8192 }
    let img = image.decode_with(data, opts) !>
    let thumb = img.cover(256, 256) !>
    thumb.flatten().write_to(out, image.Format.jpeg) !>
}
```

</details>

<details>
<summary><strong>Supported format matrix &amp; animations</strong></summary>

| Format | Reads | Writes |
| :--- | :--- | :--- |
| **PNG** | All bit depths &amp; color types, palettes, `tRNS`, Adam7 interlaced | 8-bit gray, RGB, RGBA with adaptive or fixed row filtering |
| **JPEG** | Baseline &amp; progressive, gray/YCbCr/RGB/CMYK/YCCK, EXIF orientation | Baseline gray or YCbCr (4:2:0 or 4:4:4) |
| **WebP** | Lossless, lossy with alpha, and animated (`ANIM`/`ANMF`) | Lossless, lossy with alpha, and animated |
| **GIF** | Still and animated, interlaced, transparency, local color tables | Still and animated, transparency (256-color quantized) |
| **BMP** | Uncompressed 1–32-bit, `BI_RGB`, `BI_BITFIELDS`, `BI_ALPHABITFIELDS` | 8-bit gray, 24-bit RGB, 32-bit RGBA (V4) |
| **QOI** | 3-channel RGB and 4-channel RGBA | 3-channel RGB and 4-channel RGBA |
| **Netpbm** | P1–P6 (PBM/PGM/PPM ASCII &amp; binary) and P7 (PAM, 1–4ch, 8/16-bit) | Binary P5 (gray), P6 (RGB), P7 PAM (RGBA) |
| **TGA** | Uncompressed &amp; RLE (types 1/2/3/9/10/11), 8/15/16/24/32-bit | 8-bit gray, 24-bit RGB, 32-bit RGBA (RLE or raw) |
| **ICO** | PNG entries and 1/4/8/24/32-bit DIB entries with AND masks | Single or multi-resolution PNG-in-ICO (up to 256×256) |

</details>

## Development

```sh
make test         # Run the test suite against tests/assets
make lint         # Lint ./src with --deny-warnings
make docs         # Regenerate docs/api.md and docs/api-full.md
make site-images  # Regenerate documentation PNG outputs
make site-serve   # Preview docs locally at http://localhost:8000
```

## License

[MIT](LICENSE).
