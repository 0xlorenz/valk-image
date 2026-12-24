
# Documentation

Namespaces: [main](#main)

---

# main

## Aliases for 'main'

```js
// The most pixels an `Image` may hold: a hostile header cannot ask for more memory.
+ value MAX_PIXELS (64 * 1024 * 1024)
```

### MAX_PIXELS

The most pixels an `Image` may hold: a hostile header cannot ask for more memory.

## Enums for 'main'

```js
// Blending mode for `Image.composite`.
+ enum BlendMode { src_over, copy, multiply, screen, overlay, darken, lighten, add, difference }
// How `resize` samples the source.
+ enum Filter { nearest, box, bilinear, bicubic, lanczos }
// A supported image file format.
+ enum Format { png, jpeg, webp, gif, bmp, qoi, pnm, tga, ico }
// Row filtering strategy for `encode_png` and `encode_png_into`.
+ enum PngFilter { adaptive, none, sub, up, average, paeth }
```

### BlendMode

Blending mode for `Image.composite`.

### Filter

How `resize` samples the source.

`nearest` copies pixels, `box` averages them (good for downscaling), `bilinear` blends
the closest ones, `bicubic` (Catmull-Rom) and `lanczos` keep detail sharpest.

### Format

A supported image file format.

### PngFilter

Row filtering strategy for `encode_png` and `encode_png_into`.

`adaptive` evaluates all five PNG filters per row for best compression; fixed strategies
(`none`, `sub`, `up`, `average`, `paeth`) skip the search for faster encoding.

## Functions for 'main'

```js
// Decodes an image, recognizing the format from its bytes: PNG, JPEG, WebP, GIF, BMP, QOI, Netpbm (PBM/PGM/PPM/PAM), TGA or ICO. An animated GIF or WebP gives its first frame; an ICO gives its highest-resolution entry.
+ fn decode(data: local &[u8]) Image !ImageError
// Decodes a Windows bitmap.
+ fn decode_bmp(data: local &[u8]) Image !ImageError
// Decodes a Windows bitmap like `decode_bmp`, enforcing `options`.
+ fn decode_bmp_with(data: local &[u8], options: DecodeOptions) Image !ImageError
// Decodes a GIF: its first frame, over the whole canvas.
+ fn decode_gif(data: local &[u8]) Image !ImageError
// Decodes every frame of a GIF, each composed onto the canvas as a browser shows it, with its delay and the loop count.
+ fn decode_gif_animation(data: local &[u8]) Animation !ImageError
// Decodes every frame of a GIF like `decode_gif_animation`, enforcing `options` (including `max_frames` and `max_pixels`).
+ fn decode_gif_animation_with(data: local &[u8], options: DecodeOptions) Animation !ImageError
// Decodes a GIF's first frame like `decode_gif`, enforcing `options`.
+ fn decode_gif_with(data: local &[u8], options: DecodeOptions) Image !ImageError
// Decodes the highest-resolution entry of a Windows ICO file.
+ fn decode_ico(data: local &[u8]) Image !ImageError
// Decodes every icon entry in a Windows ICO file.
+ fn decode_ico_all(data: local &[u8]) Array[Image] !ImageError
// Decodes every icon entry in a Windows ICO file like `decode_ico_all`, enforcing `options`.
+ fn decode_ico_all_with(data: local &[u8], options: DecodeOptions) Array[Image] !ImageError
// Decodes the highest-resolution entry of a Windows ICO file like `decode_ico`, enforcing `options`.
+ fn decode_ico_with(data: local &[u8], options: DecodeOptions) Image !ImageError
// Decodes a JPEG image.
+ fn decode_jpeg(data: local &[u8]) Image !ImageError
// Decodes a JPEG image like `decode_jpeg`, enforcing `options` (including `auto_orient`).
+ fn decode_jpeg_with(data: local &[u8], options: DecodeOptions) Image !ImageError
// Decodes a PNG image.
+ fn decode_png(data: local &[u8]) Image !ImageError
// Decodes a PNG image like `decode_png`, enforcing `options`.
+ fn decode_png_with(data: local &[u8], options: DecodeOptions) Image !ImageError
// Decodes a Netpbm image (P1–P6 PBM/PGM/PPM or P7 PAM).
+ fn decode_pnm(data: local &[u8]) Image !ImageError
// Decodes a Netpbm image like `decode_pnm`, enforcing `options`.
+ fn decode_pnm_with(data: local &[u8], options: DecodeOptions) Image !ImageError
// Decodes a QOI image into a 3-channel RGB or 4-channel RGBA `Image`.
+ fn decode_qoi(data: local &[u8]) Image !ImageError
// Decodes a QOI image like `decode_qoi`, enforcing `options`.
+ fn decode_qoi_with(data: local &[u8], options: DecodeOptions) Image !ImageError
// Decodes a Truevision TGA image (uncompressed or RLE, 8/15/16/24/32-bit).
+ fn decode_tga(data: local &[u8]) Image !ImageError
// Decodes a Truevision TGA image like `decode_tga`, enforcing `options`.
+ fn decode_tga_with(data: local &[u8], options: DecodeOptions) Image !ImageError
// Decodes a WebP image.
+ fn decode_webp(data: local &[u8]) Image !ImageError
// Decodes every frame of an animated WebP, each composed onto the canvas with its delay and loop count. A still WebP is returned as a one-frame animation.
+ fn decode_webp_animation(data: local &[u8]) Animation !ImageError
// Decodes every frame of a WebP animation like `decode_webp_animation`, enforcing `options` (including `max_frames` and `max_pixels`).
+ fn decode_webp_animation_with(data: local &[u8], options: DecodeOptions) Animation !ImageError
// Decodes a WebP image like `decode_webp`, enforcing `options`.
+ fn decode_webp_with(data: local &[u8], options: DecodeOptions) Image !ImageError
// Decodes an image like `decode`, enforcing `options` (such as stricter dimension/pixel bounds or disabling JPEG EXIF auto-orientation).
+ fn decode_with(data: local &[u8], options: DecodeOptions) Image !ImageError
// Detects the image format from the leading bytes of `data`, or returns `null` if unknown.
+ fn detect_format(data: local &[u8]) ?Format
// Encodes multiple images (e.g. 16x16, 32x32, 256x256) into one multi-resolution Windows ICO file.
+ fn encode_ico_multi(images: local &[Image]) String !ImageError
// Streams multiple images as a multi-resolution Windows ICO file to `out` and returns bytes written.
+ fn encode_ico_multi_into(images: local &[Image], out: Writer) uint !ImageError
// Whether `data` starts like a Windows bitmap.
+ fn is_bmp(data: local &[u8]) bool
// Whether `data` starts with a GIF signature.
+ fn is_gif(data: local &[u8]) bool
// Whether `data` starts with a Windows ICO container header.
+ fn is_ico(data: local &[u8]) bool
// Whether `data` starts with the JPEG marker sequence.
+ fn is_jpeg(data: local &[u8]) bool
// Whether `data` starts with the PNG signature.
+ fn is_png(data: local &[u8]) bool
// Whether `data` starts with a Netpbm header (`P1`..`P7`).
+ fn is_pnm(data: local &[u8]) bool
// Whether `data` starts with the QOI header signature.
+ fn is_qoi(data: local &[u8]) bool
// Whether `data` appears to be a valid TGA image.
+ fn is_tga(data: local &[u8]) bool
// Whether `data` starts like a WebP file.
+ fn is_webp(data: local &[u8]) bool
// Returns the EXIF orientation of a JPEG, 1 to 8, or 1 when the file has none.
+ fn jpeg_orientation(data: local &[u8]) uint
// Inspects the header of `data` and returns its `ImageInfo` without decoding pixels.
+ fn probe(data: local &[u8]) ImageInfo !ImageError
// Inspects the header of the image file at `path` without decoding pixels.
+ fn probe_file(path: String) ImageInfo !ImageError
// Reads and decodes the image file at `path`.
+ fn read(path: String) Image !ImageError
// Reads and decodes the image file at `path`, enforcing `options`.
+ fn read_with(path: String, options: DecodeOptions) Image !ImageError
```

### decode

Decodes an image, recognizing the format from its bytes: PNG, JPEG, WebP, GIF, BMP,
QOI, Netpbm (PBM/PGM/PPM/PAM), TGA or ICO. An animated GIF or WebP gives its first frame;
an ICO gives its highest-resolution entry.

Anything else throws `invalid`.

### decode_bmp

Decodes a Windows bitmap.

Reads uncompressed 1, 4 and 8-bit palette, 16, 24 and 32-bit files, top-down or
bottom-up, with `BI_RGB`, `BI_BITFIELDS` or `BI_ALPHABITFIELDS` layouts. Palette and
24-bit files become RGB; 16 and 32-bit files become RGBA when they carry an alpha mask,
or when a plain 32-bit file has any non-zero alpha byte. Run-length or JPEG/PNG
compressed files and the OS/2 header throw `unsupported`.

### decode_bmp_with

Decodes a Windows bitmap like `decode_bmp`, enforcing `options`.

### decode_gif

Decodes a GIF: its first frame, over the whole canvas.

The result is RGBA when the frame has transparent pixels, RGB otherwise.

### decode_gif_animation

Decodes every frame of a GIF, each composed onto the canvas as a browser shows it, with
its delay and the loop count.

The frames are RGBA when any of them has transparent pixels, RGB otherwise. A file that ends
after its first frame keeps the frames that were complete.

### decode_gif_animation_with

Decodes every frame of a GIF like `decode_gif_animation`, enforcing `options`
(including `max_frames` and `max_pixels`).

### decode_gif_with

Decodes a GIF's first frame like `decode_gif`, enforcing `options`.

### decode_ico

Decodes the highest-resolution entry of a Windows ICO file.

### decode_ico_all

Decodes every icon entry in a Windows ICO file.

### decode_ico_all_with

Decodes every icon entry in a Windows ICO file like `decode_ico_all`, enforcing `options`.

### decode_ico_with

Decodes the highest-resolution entry of a Windows ICO file like `decode_ico`, enforcing `options`.

### decode_jpeg

Decodes a JPEG image.

Reads baseline and progressive Huffman-coded 8-bit files with one component (gray),
three (YCbCr, or RGB when an Adobe marker says so) or four (CMYK / Adobe YCCK,
converted to RGB), any chroma sampling factors and restart intervals. Subsampled
chroma is upsampled bilinearly. A picture stored sideways or mirrored, as phones do,
is turned upright by its EXIF orientation tag. Arithmetic-coded, lossless and 12-bit
files throw `unsupported`; malformed files throw `invalid`.

### decode_jpeg_with

Decodes a JPEG image like `decode_jpeg`, enforcing `options` (including `auto_orient`).

### decode_png

Decodes a PNG image.

Reads every bit depth and color type, palettes and `tRNS` transparency, plain or
interlaced (Adam7); 16-bit samples are reduced to 8 bits. Gray becomes a 1-channel
image, gray with alpha and palettes with transparency become RGBA, the rest RGB or RGBA
as stored. Malformed files throw `invalid` with a message naming the chunk.

### decode_png_with

Decodes a PNG image like `decode_png`, enforcing `options`.

### decode_pnm

Decodes a Netpbm image (P1–P6 PBM/PGM/PPM or P7 PAM).

### decode_pnm_with

Decodes a Netpbm image like `decode_pnm`, enforcing `options`.

### decode_qoi

Decodes a QOI image into a 3-channel RGB or 4-channel RGBA `Image`.

### decode_qoi_with

Decodes a QOI image like `decode_qoi`, enforcing `options`.

### decode_tga

Decodes a Truevision TGA image (uncompressed or RLE, 8/15/16/24/32-bit).

### decode_tga_with

Decodes a Truevision TGA image like `decode_tga`, enforcing `options`.

### decode_webp

Decodes a WebP image.

Lossless files decode exactly; lossy files (VP8) are decoded with their optional
alpha plane; animated files give their first frame. The image has 4 channels when the
file declares an alpha channel, 3 otherwise. Malformed files throw `invalid`.

### decode_webp_animation

Decodes every frame of an animated WebP, each composed onto the canvas with its delay
and loop count. A still WebP is returned as a one-frame animation.

Frames are RGBA when any frame has transparency or the container declares alpha, RGB
otherwise.

### decode_webp_animation_with

Decodes every frame of a WebP animation like `decode_webp_animation`, enforcing `options`
(including `max_frames` and `max_pixels`).

### decode_webp_with

Decodes a WebP image like `decode_webp`, enforcing `options`.

### decode_with

Decodes an image like `decode`, enforcing `options` (such as stricter dimension/pixel
bounds or disabling JPEG EXIF auto-orientation).

### detect_format

Detects the image format from the leading bytes of `data`, or returns `null` if unknown.

### encode_ico_multi

Encodes multiple images (e.g. 16x16, 32x32, 256x256) into one multi-resolution Windows ICO file.

Throws `range` when `images` is empty, has more than 65535 entries, or any image exceeds 256x256.

### encode_ico_multi_into

Streams multiple images as a multi-resolution Windows ICO file to `out` and returns bytes written.

### is_bmp

Whether `data` starts like a Windows bitmap.

### is_gif

Whether `data` starts with a GIF signature.

### is_ico

Whether `data` starts with a Windows ICO container header.

### is_jpeg

Whether `data` starts with the JPEG marker sequence.

### is_png

Whether `data` starts with the PNG signature.

### is_pnm

Whether `data` starts with a Netpbm header (`P1`..`P7`).

### is_qoi

Whether `data` starts with the QOI header signature.

### is_tga

Whether `data` appears to be a valid TGA image.

### is_webp

Whether `data` starts like a WebP file.

### jpeg_orientation

Returns the EXIF orientation of a JPEG, 1 to 8, or 1 when the file has none.

`decode_jpeg` already turns the picture upright; this is for callers that want to
know whether it did. 1 is upright, 3 upside down, 6 and 8 need a quarter turn, 2, 4,
5 and 7 are mirrored.

### probe

Inspects the header of `data` and returns its `ImageInfo` without decoding pixels.

Throws `invalid` for unknown or malformed headers, or `unsupported` for valid files
using unsupported features (such as OS/2 BMP or arithmetic-coded JPEG).

### probe_file

Inspects the header of the image file at `path` without decoding pixels.

For PNG, JPEG, WebP and BMP, only the leading header bytes are read from disk unless
large metadata segments precede the image header. GIF files are scanned across block
headers to determine whether they are animated.

Throws `invalid` when the file cannot be read or is malformed.

### read

Reads and decodes the image file at `path`.

Throws `invalid` when the file cannot be read, with the reason in `message`.

### read_with

Reads and decodes the image file at `path`, enforcing `options`.

Throws `invalid` when the file cannot be read, with the reason in `message`.

## Classes for 'main'

```js
// An animated image: its frames in order and how often it plays.
+ class Animation {
    // The frames, each a whole canvas.
    + frames: Array[Frame]
    // How many times the animation plays; 0 plays it forever. A decoded GIF without a loop count plays once.
    + loops: uint

    // Encodes the animation as a GIF, with the colours of each frame chosen as `encode_gif` does.
    + fn encode_gif(dither: bool (true)) String !ImageError
    // Streams the animation as a GIF to `out` and returns the bytes written; see `encode_gif`.
    + fn encode_gif_into(out: Writer, dither: bool (true)) uint !ImageError
    // Encodes the animation as an animated lossy WebP at `quality` (0..100).
    + fn encode_webp(quality: uint (75)) String !ImageError
    // Writes the animation as an animated lossy WebP to `out` and returns the bytes written; see `encode_webp`.
    + fn encode_webp_into(out: Writer, quality: uint (75)) uint !ImageError
    // Encodes the animation as an animated lossless WebP.
    + fn encode_webp_lossless() String !ImageError
    // Writes the animation as an animated lossless WebP to `out` and returns the bytes written; see `encode_webp_lossless`.
    + fn encode_webp_lossless_into(out: Writer) uint !ImageError
}
```

### Animation

An animated image: its frames in order and how often it plays.

#### frames

The frames, each a whole canvas.

#### loops

How many times the animation plays; 0 plays it forever. A decoded GIF without a loop
count plays once.

#### encode_gif

Encodes the animation as a GIF, with the colours of each frame chosen as `encode_gif`
does.

Every frame must be the size of the first. Delays are stored in hundredths of a second.
Only what changed since the previous frame is stored, or, when a frame has transparent
pixels, what is not transparent. Throws `range` for an animation without frames, frames
of different sizes, or a side over 65535 pixels.

#### encode_gif_into

Streams the animation as a GIF to `out` and returns the bytes written; see `encode_gif`.

#### encode_webp

Encodes the animation as an animated lossy WebP at `quality` (0..100).

Alpha channels are preserved losslessly alongside the lossy color frames.
Every frame must have the same dimensions (at most 16383 pixels per side).
Throws `range` for an animation without frames, mismatched frame sizes, or a side
over 16383 pixels.

#### encode_webp_into

Writes the animation as an animated lossy WebP to `out` and returns the bytes written;
see `encode_webp`.

#### encode_webp_lossless

Encodes the animation as an animated lossless WebP.

Every frame must have the same dimensions (at most 16384 pixels per side).
Throws `range` for an animation without frames, mismatched frame sizes, or a side
over 16384 pixels.

#### encode_webp_lossless_into

Writes the animation as an animated lossless WebP to `out` and returns the bytes
written; see `encode_webp_lossless`.

```js
// An 8-bit RGBA color.
+ class Color {
    + a: u8
    + b: u8
    + g: u8
    + r: u8
}
```

### Color

An 8-bit RGBA color.

```js
// Limits and behaviour options for `decode_with`, `decode_*_with`, and `read_with`.
+ class DecodeOptions {
    // Whether JPEG decoding rotates/flips the image according to its EXIF orientation tag.
    + auto_orient: bool
    // Maximum allowed animation frames; 0 means unlimited within `max_pixels`.
    + max_frames: uint
    // Maximum allowed image height in pixels; 0 means unlimited within `max_pixels`.
    + max_height: uint
    // Maximum total pixels allowed (`width * height`, and total across frames for animations). Values of 0 or above `MAX_PIXELS` are capped at `MAX_PIXELS`.
    + max_pixels: uint
    // Maximum allowed image width in pixels; 0 means unlimited within `max_pixels`.
    + max_width: uint
}
```

### DecodeOptions

Limits and behaviour options for `decode_with`, `decode_*_with`, and `read_with`.

Any zero limit means no extra bound beyond `MAX_PIXELS`.

#### auto_orient

Whether JPEG decoding rotates/flips the image according to its EXIF orientation tag.

#### max_frames

Maximum allowed animation frames; 0 means unlimited within `max_pixels`.

#### max_height

Maximum allowed image height in pixels; 0 means unlimited within `max_pixels`.

#### max_pixels

Maximum total pixels allowed (`width * height`, and total across frames for animations).
Values of 0 or above `MAX_PIXELS` are capped at `MAX_PIXELS`.

#### max_width

Maximum allowed image width in pixels; 0 means unlimited within `max_pixels`.

```js
// One picture of an animation: the whole canvas as it shows at that moment.
+ class Frame {
    // How long the frame shows, in milliseconds.
    + delay_ms: uint
    // The full image at this point of the animation.
    + image: Image
}
```

### Frame

One picture of an animation: the whole canvas as it shows at that moment.

#### delay_ms

How long the frame shows, in milliseconds.

#### image

The full image at this point of the animation.

```js
// Per-channel 256-bin histograms returned by `Image.histogram`.
+ class Histogram {
    // Alpha channel counts (all in bin 255 for opaque formats), 256 bins.
    + a: &[uint]
    // Blue channel counts (or gray for 1-channel images), 256 bins.
    + b: &[uint]
    // Green channel counts (or gray for 1-channel images), 256 bins.
    + g: &[uint]
    // Rec. 601 luminance counts, 256 bins.
    + luma: &[uint]
    // Red channel counts (or gray for 1-channel images), 256 bins.
    + r: &[uint]
}
```

### Histogram

Per-channel 256-bin histograms returned by `Image.histogram`.

#### a

Alpha channel counts (all in bin 255 for opaque formats), 256 bins.

#### b

Blue channel counts (or gray for 1-channel images), 256 bins.

#### g

Green channel counts (or gray for 1-channel images), 256 bins.

#### luma

Rec. 601 luminance counts, 256 bins.

#### r

Red channel counts (or gray for 1-channel images), 256 bins.

```js
// An 8-bit image: `width` by `height` pixels of `channels` bytes each, row by row.
+ class Image {
    // Bytes per pixel: 1, 3 or 4.
    ~ channels: u8
    // Rows.
    ~ height: uint
    // The pixel bytes, `width * height * channels` of them, top row first.
    ~ pixels: mut &[u8]
    // Pixels per row.
    ~ width: uint

    // Returns the mean RGBA color of all pixels in the image.
    + fn average_color() Color
    // Draws `src` onto this image at `(x, y)` in place, clipping to the image bounds.
    + fn blit(src: Image, x: int, y: int, blend: bool (true)) void
    // Returns a copy blurred with a separable Gaussian filter of standard deviation `sigma`.
    + fn blur(sigma: float) Image
    // Returns a copy blurred with a fast separable O(W * H) box filter of `radius` pixels.
    + fn blur_box(radius: uint) Image
    // Blurs this image into `dst` (matching dimensions and channels) with a fast separable O(W * H) box filter of `radius` pixels.
    + fn blur_box_into(radius: uint, dst: Image) void !ImageError
    // Blurs this image into `dst` (matching dimensions and channels) with a separable Gaussian filter of standard deviation `sigma`.
    + fn blur_into(sigma: float, dst: Image) void !ImageError
    // Returns a copy with `delta` (`-255..255`) added to each color channel. Alpha is preserved.
    + fn brightness(delta: int) Image
    // Adds `delta` (`-255..255`) to each color channel in place without allocating. Alpha is preserved.
    + fn brightness_in_place(delta: int) void
    // Returns a copy.
    + fn clone() Image
    // Composites `src` onto this image at `(x, y)` in place using `mode` and `opacity` (`0.0..1.0`), clipping to the image bounds.
    + fn composite(src: Image, x: int, y: int, mode: BlendMode (BlendMode.src_over), opacity: f32 (1.0)) void
    // Returns exactly `width` by `height`: the image is scaled to fit inside that size while preserving proportions and centered on a `background`-filled canvas.
    + fn contain(width: uint, height: uint, background: local &[u8] ("\x00\x00\x00\x00"), filter: Filter (Filter.lanczos)) Image !ImageError
    // Returns a copy with contrast scaled by `factor` around mid-gray (`1.0` is unchanged). Alpha is preserved.
    + fn contrast(factor: float) Image
    // Scales contrast by `factor` around mid-gray in place without allocating. Alpha is preserved.
    + fn contrast_in_place(factor: float) void
    // Converts the image's channels into `dst` (which must have the same width and height) without allocating.
    + fn convert_into(dst: Image) void !ImageError
    // Returns a copy convolved with the `kernel_w` by `kernel_h` 2D `kernel` (row-major).
    + fn convolve(kernel: local &[float], kernel_w: uint, kernel_h: uint) Image !ImageError
    // Returns exactly `width` by `height`: the image is scaled to cover that size and the overflow is cropped away evenly on both sides.
    + fn cover(width: uint, height: uint, filter: Filter (Filter.lanczos)) Image !ImageError
    // Returns the `width` by `height` rectangle whose top-left corner is (`x`, `y`).
    + fn crop(x: uint, y: uint, width: uint, height: uint) Image !ImageError
    // Copies the `width` by `height` rectangle at (`x`, `y`) into `dst` without allocating.
    + fn crop_into(x: uint, y: uint, width: uint, height: uint, dst: Image) void !ImageError
    // Returns an image containing the absolute per-channel difference `|this - other|`.
    + fn diff(other: Image) Image !ImageError
    // Returns the most prominent non-transparent color using a 15-bit color histogram.
    + fn dominant_color() Color
    // Draws a circle outline centered at `(cx, cy)` with `radius` in place, clipped to the image.
    + fn draw_circle(cx: int, cy: int, radius: uint, color: local &[u8], blend: bool (true)) void
    // Draws a 1-pixel line from `(x0, y0)` to `(x1, y1)` in place, clipped to the image bounds.
    + fn draw_line(x0: int, y0: int, x1: int, y1: int, color: local &[u8], blend: bool (true)) void
    // Plots a single pixel at `(x, y)` with `color`, safely ignoring out-of-bounds coordinates.
    + fn draw_pixel(x: int, y: int, color: local &[u8], blend: bool (true)) void
    // Draws the outline of rectangle `(x, y, width, height)` with stroke `thickness` in place, clipping to the image bounds.
    + fn draw_rect(x: int, y: int, width: uint, height: uint, color: local &[u8], thickness: uint (1), blend: bool (true)) void
    // Encodes the image as a Windows bitmap: 8-bit with a gray palette, 24-bit RGB, or 32-bit RGBA with a V4 header so readers know where the alpha is.
    + fn encode_bmp() String
    // Streams the image as a bitmap to `out` one row at a time and returns the bytes written; see `encode_bmp`.
    + fn encode_bmp_into(out: Writer) uint !io:IoError
    // Encodes the image as a GIF, with more than 256 colours reduced to a palette of 256.
    + fn encode_gif(dither: bool (true)) String !ImageError
    // Streams the image as a GIF to `out` and returns the bytes written; see `encode_gif`.
    + fn encode_gif_into(out: Writer, dither: bool (true)) uint !ImageError
    // Encodes the image as a single-entry Windows ICO file (PNG payload).
    + fn encode_ico() String !ImageError
    // Streams the image as a single-entry Windows ICO file to `out` and returns bytes written.
    + fn encode_ico_into(out: Writer) uint !ImageError
    // Encodes the image as a baseline JPEG at `quality` (1..100).
    + fn encode_jpeg(quality: uint (85), subsample_chroma: bool (true)) String
    // Streams the image as JPEG to `out` one MCU row at a time and returns the bytes written; see `encode_jpeg`.
    + fn encode_jpeg_into(out: Writer, quality: uint (85), subsample_chroma: bool (true)) uint !io:IoError
    // Encodes the image as PNG: 8-bit gray, RGB or RGBA.
    + fn encode_png(level: uint (6), filter: PngFilter (PngFilter.adaptive)) String
    // Streams the image as PNG to `out` and returns the bytes written; see `encode_png`.
    + fn encode_png_into(out: Writer, level: uint (6), filter: PngFilter (PngFilter.adaptive)) uint !io:IoError
    // Encodes the image as binary Netpbm: P5 (PGM) for gray, P6 (PPM) for RGB, or P7 (PAM) for RGBA.
    + fn encode_pnm() String
    // Streams the image as binary Netpbm (P5/P6/P7) to `out` and returns the bytes written.
    + fn encode_pnm_into(out: Writer) uint !io:IoError
    // Encodes the image as a lossless QOI file. Gray images are stored as RGB.
    + fn encode_qoi() String
    // Streams the image as a lossless QOI file to `out` and returns the bytes written.
    + fn encode_qoi_into(out: Writer) uint !io:IoError
    // Encodes the image as a Truevision TGA file (with RLE compression by default).
    + fn encode_tga(rle: bool (true)) String !ImageError
    // Streams the image as a Truevision TGA file to `out` and returns the bytes written.
    + fn encode_tga_into(out: Writer, rle: bool (true)) uint !ImageError
    // Encodes the image as a lossy WebP at `quality`, from 0 (smallest) to 100 (best).
    + fn encode_webp(quality: uint (75)) String !ImageError
    // Writes the image as a lossy WebP to `out` and returns the bytes written; see `encode_webp`.
    + fn encode_webp_into(out: Writer, quality: uint (75)) uint !ImageError
    // Encodes the image as a lossless WebP: every pixel, and the alpha of an RGBA image, is kept exactly.
    + fn encode_webp_lossless() String !ImageError
    // Writes the image as a lossless WebP to `out` and returns the bytes written; see `encode_webp_lossless`.
    + fn encode_webp_lossless_into(out: Writer) uint !ImageError
    // Returns whether `other` has the same dimensions, channels, and pixel values within `tolerance`.
    + fn equals(other: Image, tolerance: u8 (0)) bool
    // Fills the entire image with `color` in place.
    + fn fill(color: local &[u8]) void
    // Draws a filled circle centered at `(cx, cy)` with `radius` in place, clipped to the image.
    + fn fill_circle(cx: int, cy: int, radius: uint, color: local &[u8], blend: bool (true)) void
    // Fills the rectangle `(x, y, width, height)` with `color` in place, clipping to the image.
    + fn fill_rect(x: uint, y: uint, width: uint, height: uint, color: local &[u8]) void
    // Returns the largest image that fits inside `width` by `height` with the same proportions; an image that already fits is returned unchanged.
    + fn fit(width: uint, height: uint, filter: Filter (Filter.lanczos)) Image !ImageError
    // Composites a transparent image onto `background` and returns an opaque RGB image.
    + fn flatten(background: local &[u8] ("\xff\xff\xff")) Image
    // Returns the image mirrored left to right.
    + fn flip_horizontal() Image
    // Mirrors the image left to right in place without allocating.
    + fn flip_horizontal_in_place() void
    // Returns the image mirrored top to bottom.
    + fn flip_vertical() Image
    // Mirrors the image top to bottom in place without allocating.
    + fn flip_vertical_in_place() void
    // Wraps existing pixel bytes; `pixels` must hold exactly `width * height * channels`.
    + static fn from_pixels(width: uint, height: uint, channels: u8, pixels: mut &[u8]) Image !ImageError
    // Returns a copy with gamma correction (`255 * (v / 255) ^ (1 / value)`). Values `<= 0` leave the image unchanged. Alpha is preserved.
    + fn gamma(value: float) Image
    // Applies gamma correction in place without allocating. Values `<= 0` are a no-op. Alpha is preserved.
    + fn gamma_in_place(value: float) void
    // Returns channel `channel` of pixel (`x`, `y`); panics outside the image or channel range.
    + fn get(x: uint, y: uint, channel: u8 (0)) u8
    // Returns a read-only view of all channels of pixel (`x`, `y`); panics outside the image.
    + fn get_pixel(x: uint, y: uint) &[u8]
    // Returns a copy desaturated to Rec. 601 luminance while keeping the channel count and alpha.
    + fn grayscale() Image
    // Desaturates RGB channels to Rec. 601 luminance in place without allocating. Preserves alpha on RGBA; no-op on 1-channel images.
    + fn grayscale_in_place() void
    // Computes 256-bin histograms for R, G, B, A, and Rec. 601 luminance.
    + fn histogram() Histogram
    // Returns a copy with hue rotated by `degrees`. Alpha is preserved.
    + fn hue_rotate(degrees: float) Image
    // Rotates hue by `degrees` in place without allocating. Alpha is preserved; no-op on 1-channel images.
    + fn hue_rotate_in_place(degrees: float) void
    // Returns a copy with color channels inverted (`255 - v`). Alpha is preserved.
    + fn invert() Image
    // Inverts color channels in place without allocating. Alpha is preserved.
    + fn invert_in_place() void
    // Returns the Mean Squared Error between this image and `other`.
    + fn mse(other: Image) f64 !ImageError
    // Creates a black, fully transparent image. `channels` must be 1, 3 or 4.
    + static fn new(width: uint, height: uint, channels: u8 (4)) Image !ImageError
    // The byte offset of pixel (`x`, `y`).
    + fn offset(x: uint, y: uint) uint
    // Returns a copy extended by `top`, `right`, `bottom`, and `left` pixels filled with `color`.
    + fn pad(top: uint, right: uint, bottom: uint, left: uint, color: local &[u8] ("\x00\x00\x00\x00")) Image !ImageError
    // Returns a copy with RGB channels premultiplied by alpha. Non-RGBA images are cloned unchanged.
    + fn premultiply_alpha() Image
    // Premultiplies RGB channels by alpha in place without allocating. No-op on non-RGBA images.
    + fn premultiply_alpha_in_place() void
    // Returns the Peak Signal-to-Noise Ratio (in dB) between this image and `other`.
    + fn psnr(other: Image) f64 !ImageError
    // Returns the image scaled to `width` by `height` with `filter`.
    + fn resize(width: uint, height: uint, filter: Filter (Filter.lanczos)) Image !ImageError
    // Scales the image into `dst` using `filter`, avoiding an output allocation.
    + fn resize_into(dst: Image, filter: Filter (Filter.lanczos)) void !ImageError
    // Returns the image turned upside down.
    + fn rotate_180() Image
    // Turns the image upside down in place without allocating.
    + fn rotate_180_in_place() void
    // Returns the image turned a quarter turn counter-clockwise.
    + fn rotate_270() Image
    // Returns the image turned a quarter turn clockwise.
    + fn rotate_90() Image
    // The bytes of row `y`, writable.
    + fn row(y: uint) mut &[u8]
    // The bytes of row `y`, read-only.
    + fn row_view(y: uint) &[u8]
    // Returns a copy with color saturation scaled by `factor` (`0.0` = grayscale, `1.0` = unchanged). Alpha is preserved.
    + fn saturate(factor: float) Image
    // Scales color saturation by `factor` in place without allocating. Alpha is preserved; no-op on 1-channel images.
    + fn saturate_in_place(factor: float) void
    // Returns a sepia-toned copy blended by `amount` (`0.0..1.0`). Alpha is preserved.
    + fn sepia(amount: float (1.0)) Image
    // Applies a sepia tone blended by `amount` (`0.0..1.0`) in place without allocating. Alpha is preserved; no-op on 1-channel images.
    + fn sepia_in_place(amount: float (1.0)) void
    // Sets channel `channel` of pixel (`x`, `y`); panics outside the image or channel range.
    + fn set(x: uint, y: uint, value: u8, channel: u8 (0)) void
    // Sets every channel of pixel (`x`, `y`) from `values`, one byte per channel.
    + fn set_pixel(x: uint, y: uint, values: local &[u8]) void
    // Returns a sharpened copy using an unsharp mask (`orig + amount * (orig - blurred)`).
    + fn sharpen(amount: float (1.0), sigma: float (1.0), threshold: u8 (0)) Image
    // Bytes per row.
    + get stride: uint
    // Returns a copy binarized by luminance against `cutoff`: pixels `>= cutoff` become 255, others become 0. Alpha is preserved.
    + fn threshold(cutoff: u8 (128)) Image
    // Binarizes pixels by luminance against `cutoff` in place without allocating. Alpha is preserved.
    + fn threshold_in_place(cutoff: u8 (128)) void
    // Returns a one-channel copy, weighting the channels as the eye does (Rec. 601).
    + fn to_gray() Image
    // Returns a three-channel copy; the alpha of an RGBA image is dropped.
    + fn to_rgb() Image
    // Returns a four-channel copy; the added alpha is opaque.
    + fn to_rgba() Image
    // Returns the image transposed across its main diagonal (swaps width and height).
    + fn transpose() Image
    // Returns a copy with premultiplied RGB channels converted back to straight alpha. Non-RGBA images are cloned unchanged.
    + fn unpremultiply_alpha() Image
    // Converts premultiplied RGB channels back to straight alpha in place without allocating. No-op on non-RGBA images.
    + fn unpremultiply_alpha_in_place() void
    // Encodes the image by the extension of `path` (`.png`, `.jpg`/`.jpeg`, `.webp`, `.gif`, `.bmp`, `.qoi`, `.pnm`/`.ppm`/`.pgm`/`.pbm`/`.pam`, `.tga` or `.ico`) and writes it there, with each encoder's defaults; WebP is lossy.
    + fn write(path: String) void !ImageError
    // Encodes the image as `format` (with each encoder's defaults; WebP is lossy) and streams the bytes directly to `out`, returning the bytes written.
    + fn write_to(out: Writer, format: Format) uint !ImageError
}
```

### Image

An 8-bit image: `width` by `height` pixels of `channels` bytes each, row by row.

`channels` is 1 (gray), 3 (RGB) or 4 (RGBA). Every operation returns a new image and
leaves the receiver as it was. An image holds only plain data, so it converts to
`atomic` for other threads without ceremony.

#### channels

Bytes per pixel: 1, 3 or 4.

#### height

Rows.

#### pixels

The pixel bytes, `width * height * channels` of them, top row first.

#### width

Pixels per row.

#### average_color

Returns the mean RGBA color of all pixels in the image.

#### blit

Draws `src` onto this image at `(x, y)` in place, clipping to the image bounds.

When `blend` is true (default) and `src` has an alpha channel, pixels are composited
using Porter-Duff source-over blending; otherwise source pixels overwrite the destination.

#### blur

Returns a copy blurred with a separable Gaussian filter of standard deviation `sigma`.

RGBA images are blurred with premultiplied alpha so transparent edges do not bleed.
Values `<= 0` return a copy unchanged.

#### blur_box

Returns a copy blurred with a fast separable O(W * H) box filter of `radius` pixels.

RGBA images are blurred with premultiplied alpha so transparent edges do not bleed.

#### blur_box_into

Blurs this image into `dst` (matching dimensions and channels) with a fast separable
O(W * H) box filter of `radius` pixels.

#### blur_into

Blurs this image into `dst` (matching dimensions and channels) with a separable Gaussian
filter of standard deviation `sigma`.

#### brightness

Returns a copy with `delta` (`-255..255`) added to each color channel. Alpha is preserved.

#### brightness_in_place

Adds `delta` (`-255..255`) to each color channel in place without allocating. Alpha is preserved.

#### clone

Returns a copy.

#### composite

Composites `src` onto this image at `(x, y)` in place using `mode` and `opacity` (`0.0..1.0`),
clipping to the image bounds.

#### contain

Returns exactly `width` by `height`: the image is scaled to fit inside that size
while preserving proportions and centered on a `background`-filled canvas.

Throws `range` for an empty size or `too_large` when the target exceeds `MAX_PIXELS`.

#### contrast

Returns a copy with contrast scaled by `factor` around mid-gray (`1.0` is unchanged).
Alpha is preserved.

#### contrast_in_place

Scales contrast by `factor` around mid-gray in place without allocating. Alpha is preserved.

#### convert_into

Converts the image's channels into `dst` (which must have the same width and height)
without allocating.

#### convolve

Returns a copy convolved with the `kernel_w` by `kernel_h` 2D `kernel` (row-major).

Edge pixels are clamped. Alpha is preserved on RGBA images. Throws `range` when
`kernel_w` or `kernel_h` is 0 or `kernel.length != kernel_w * kernel_h`.

#### cover

Returns exactly `width` by `height`: the image is scaled to cover that size and the
overflow is cropped away evenly on both sides.

Throws `range` for an empty size or `too_large` when the target exceeds `MAX_PIXELS`.

#### crop

Returns the `width` by `height` rectangle whose top-left corner is (`x`, `y`).

Throws `range` when the rectangle leaves the image or is empty.

#### crop_into

Copies the `width` by `height` rectangle at (`x`, `y`) into `dst` without allocating.

`dst` must match `width`, `height` and `channels`. Throws `range` otherwise or when
the rectangle leaves the image.

#### diff

Returns an image containing the absolute per-channel difference `|this - other|`.

On RGBA images, the output alpha channel is set to 255 so differences remain visible.
Throws `range` when dimensions or channels differ.

#### dominant_color

Returns the most prominent non-transparent color using a 15-bit color histogram.

Returns transparent black when every pixel has alpha `< 128`.

#### draw_circle

Draws a circle outline centered at `(cx, cy)` with `radius` in place, clipped to the image.

#### draw_line

Draws a 1-pixel line from `(x0, y0)` to `(x1, y1)` in place, clipped to the image bounds.

#### draw_pixel

Plots a single pixel at `(x, y)` with `color`, safely ignoring out-of-bounds coordinates.

When `blend` is true (default) and `color` has alpha `< 255`, composites using source-over.

#### draw_rect

Draws the outline of rectangle `(x, y, width, height)` with stroke `thickness` in place,
clipping to the image bounds.

#### encode_bmp

Encodes the image as a Windows bitmap: 8-bit with a gray palette, 24-bit RGB, or
32-bit RGBA with a V4 header so readers know where the alpha is.

#### encode_bmp_into

Streams the image as a bitmap to `out` one row at a time and returns the bytes written;
see `encode_bmp`.

#### encode_gif

Encodes the image as a GIF, with more than 256 colours reduced to a palette of 256.

An image with at most 256 colours keeps them exactly. One with more gets a palette
chosen for it, with Floyd–Steinberg dithering unless `dither` is false. Pixels with
alpha below 128 become transparent. Throws `range` when a side exceeds 65535 pixels,
the format's limit.

#### encode_gif_into

Streams the image as a GIF to `out` and returns the bytes written; see `encode_gif`.

#### encode_ico

Encodes the image as a single-entry Windows ICO file (PNG payload).

Throws `range` when width or height exceeds 256 pixels, the ICO directory limit.

#### encode_ico_into

Streams the image as a single-entry Windows ICO file to `out` and returns bytes written.

#### encode_jpeg

Encodes the image as a baseline JPEG at `quality` (1..100).

Gray images are stored as one component, RGB and RGBA (alpha dropped) as YCbCr with
4:2:0 chroma subsampling, or 4:4:4 when `subsample_chroma` is false. Panics when a
side exceeds 65535 pixels, the format's limit.

#### encode_jpeg_into

Streams the image as JPEG to `out` one MCU row at a time and returns the bytes written;
see `encode_jpeg`.

#### encode_png

Encodes the image as PNG: 8-bit gray, RGB or RGBA.

Uses `filter` (default `adaptive` when `level > 0`, or `none` when `level == 0`).

#### encode_png_into

Streams the image as PNG to `out` and returns the bytes written; see `encode_png`.

#### encode_pnm

Encodes the image as binary Netpbm: P5 (PGM) for gray, P6 (PPM) for RGB,
or P7 (PAM) for RGBA.

#### encode_pnm_into

Streams the image as binary Netpbm (P5/P6/P7) to `out` and returns the bytes written.

#### encode_qoi

Encodes the image as a lossless QOI file. Gray images are stored as RGB.

#### encode_qoi_into

Streams the image as a lossless QOI file to `out` and returns the bytes written.

#### encode_tga

Encodes the image as a Truevision TGA file (with RLE compression by default).

Throws `range` when a side exceeds 65535 pixels, the format's limit.

#### encode_tga_into

Streams the image as a Truevision TGA file to `out` and returns the bytes written.

#### encode_webp

Encodes the image as a lossy WebP at `quality`, from 0 (smallest) to 100 (best).

The alpha of an RGBA image is kept exactly, in an alpha chunk beside the lossy color.
Throws `range` when a side exceeds 16383 pixels, the format's limit.

#### encode_webp_into

Writes the image as a lossy WebP to `out` and returns the bytes written; see
`encode_webp`.

#### encode_webp_lossless

Encodes the image as a lossless WebP: every pixel, and the alpha of an RGBA image, is
kept exactly.

Throws `range` when a side exceeds 16384 pixels, the format's limit.

#### encode_webp_lossless_into

Writes the image as a lossless WebP to `out` and returns the bytes written; see
`encode_webp_lossless`.

#### equals

Returns whether `other` has the same dimensions, channels, and pixel values within `tolerance`.

#### fill

Fills the entire image with `color` in place.

#### fill_circle

Draws a filled circle centered at `(cx, cy)` with `radius` in place, clipped to the image.

#### fill_rect

Fills the rectangle `(x, y, width, height)` with `color` in place, clipping to the image.

#### fit

Returns the largest image that fits inside `width` by `height` with the same
proportions; an image that already fits is returned unchanged.

Throws `range` for an empty size.

#### flatten

Composites a transparent image onto `background` and returns an opaque RGB image.

For non-RGBA images this returns `to_rgb()`. Defaults to white (`{ 255, 255, 255 }`).

#### flip_horizontal

Returns the image mirrored left to right.

#### flip_horizontal_in_place

Mirrors the image left to right in place without allocating.

#### flip_vertical

Returns the image mirrored top to bottom.

#### flip_vertical_in_place

Mirrors the image top to bottom in place without allocating.

#### from_pixels

Wraps existing pixel bytes; `pixels` must hold exactly `width * height * channels`.

#### gamma

Returns a copy with gamma correction (`255 * (v / 255) ^ (1 / value)`).
Values `<= 0` leave the image unchanged. Alpha is preserved.

#### gamma_in_place

Applies gamma correction in place without allocating. Values `<= 0` are a no-op.
Alpha is preserved.

#### get

Returns channel `channel` of pixel (`x`, `y`); panics outside the image or channel range.

#### get_pixel

Returns a read-only view of all channels of pixel (`x`, `y`); panics outside the image.

#### grayscale

Returns a copy desaturated to Rec. 601 luminance while keeping the channel count and alpha.

#### grayscale_in_place

Desaturates RGB channels to Rec. 601 luminance in place without allocating.
Preserves alpha on RGBA; no-op on 1-channel images.

#### histogram

Computes 256-bin histograms for R, G, B, A, and Rec. 601 luminance.

#### hue_rotate

Returns a copy with hue rotated by `degrees`. Alpha is preserved.

#### hue_rotate_in_place

Rotates hue by `degrees` in place without allocating.
Alpha is preserved; no-op on 1-channel images.

#### invert

Returns a copy with color channels inverted (`255 - v`). Alpha is preserved.

#### invert_in_place

Inverts color channels in place without allocating. Alpha is preserved.

#### mse

Returns the Mean Squared Error between this image and `other`.

Throws `range` when dimensions or channels differ.

#### new

Creates a black, fully transparent image. `channels` must be 1, 3 or 4.

#### offset

The byte offset of pixel (`x`, `y`).

#### pad

Returns a copy extended by `top`, `right`, `bottom`, and `left` pixels filled with `color`.

Throws `too_large` when the padded dimensions exceed `MAX_PIXELS`.

#### premultiply_alpha

Returns a copy with RGB channels premultiplied by alpha. Non-RGBA images are cloned unchanged.

#### premultiply_alpha_in_place

Premultiplies RGB channels by alpha in place without allocating. No-op on non-RGBA images.

#### psnr

Returns the Peak Signal-to-Noise Ratio (in dB) between this image and `other`.

Returns positive infinity when the images are identical. Throws `range` when dimensions
or channels differ.

#### resize

Returns the image scaled to `width` by `height` with `filter`.

Scaling works in two passes along the axes, picking the order with the smaller
intermediate image. RGBA images are resampled with premultiplied alpha so
transparent edges do not bleed dark fringes. Throws `range` for an empty size or
`too_large` when the target exceeds `MAX_PIXELS`.

#### resize_into

Scales the image into `dst` using `filter`, avoiding an output allocation.

`dst` must have the same `channels` as the receiver. Throws `range` when channels
differ.

#### rotate_180

Returns the image turned upside down.

#### rotate_180_in_place

Turns the image upside down in place without allocating.

#### rotate_270

Returns the image turned a quarter turn counter-clockwise.

#### rotate_90

Returns the image turned a quarter turn clockwise.

#### row

The bytes of row `y`, writable.

#### row_view

The bytes of row `y`, read-only.

#### saturate

Returns a copy with color saturation scaled by `factor` (`0.0` = grayscale, `1.0` = unchanged).
Alpha is preserved.

#### saturate_in_place

Scales color saturation by `factor` in place without allocating.
Alpha is preserved; no-op on 1-channel images.

#### sepia

Returns a sepia-toned copy blended by `amount` (`0.0..1.0`). Alpha is preserved.

#### sepia_in_place

Applies a sepia tone blended by `amount` (`0.0..1.0`) in place without allocating.
Alpha is preserved; no-op on 1-channel images.

#### set

Sets channel `channel` of pixel (`x`, `y`); panics outside the image or channel range.

#### set_pixel

Sets every channel of pixel (`x`, `y`) from `values`, one byte per channel.

#### sharpen

Returns a sharpened copy using an unsharp mask (`orig + amount * (orig - blurred)`).

Differences smaller than `threshold` are left untouched to avoid amplifying noise.
Alpha is preserved on RGBA images.

#### stride

Bytes per row.

#### threshold

Returns a copy binarized by luminance against `cutoff`: pixels `>= cutoff` become 255,
others become 0. Alpha is preserved.

#### threshold_in_place

Binarizes pixels by luminance against `cutoff` in place without allocating.
Alpha is preserved.

#### to_gray

Returns a one-channel copy, weighting the channels as the eye does (Rec. 601).

#### to_rgb

Returns a three-channel copy; the alpha of an RGBA image is dropped.

#### to_rgba

Returns a four-channel copy; the added alpha is opaque.

#### transpose

Returns the image transposed across its main diagonal (swaps width and height).

#### unpremultiply_alpha

Returns a copy with premultiplied RGB channels converted back to straight alpha.
Non-RGBA images are cloned unchanged.

#### unpremultiply_alpha_in_place

Converts premultiplied RGB channels back to straight alpha in place without allocating.
No-op on non-RGBA images.

#### write

Encodes the image by the extension of `path` (`.png`, `.jpg`/`.jpeg`, `.webp`, `.gif`,
`.bmp`, `.qoi`, `.pnm`/`.ppm`/`.pgm`/`.pbm`/`.pam`, `.tga` or `.ico`) and writes it there,
with each encoder's defaults; WebP is lossy.

#### write_to

Encodes the image as `format` (with each encoder's defaults; WebP is lossy) and
streams the bytes directly to `out`, returning the bytes written.

```js
// Thrown by the decoders, encoders and the operations that take coordinates.
+ union ImageError {
    invalid(String)
    unsupported(String)
    too_large(String)
    range(String)

    + get message: String
    + fn to_string() String
}
```

### ImageError

Thrown by the decoders, encoders and the operations that take coordinates.

- `invalid(message)`: the data is not a well-formed image of its format.
- `unsupported(message)`: a valid image uses a feature this library does not read yet.
- `too_large(message)`: the image has more than `MAX_PIXELS` pixels.
- `range(message)`: a coordinate or size lies outside the image.

```js
// Header metadata returned by `probe` and `probe_file` without decoding pixels.
+ class ImageInfo {
    // Whether the file is an animated GIF or animated WebP.
    + animated: bool
    // Number of channels the decoder produces: 1 (gray), 3 (RGB) or 4 (RGBA).
    + channels: u8
    // The detected image format.
    + format: Format
    // Number of frames (for animated GIF/WebP) or icon entries (for ICO); 1 for still images.
    + frame_count: uint
    // Whether the image has an alpha channel or transparency.
    + has_alpha: bool
    // Image height in pixels as stored in the file header.
    + height: uint
    // EXIF orientation tag (1..8) for JPEG; 1 for other formats or when absent.
    + orientation: uint
    // Image width in pixels as stored in the file header.
    + width: uint
}
```

### ImageInfo

Header metadata returned by `probe` and `probe_file` without decoding pixels.

#### animated

Whether the file is an animated GIF or animated WebP.

#### channels

Number of channels the decoder produces: 1 (gray), 3 (RGB) or 4 (RGBA).

#### format

The detected image format.

#### frame_count

Number of frames (for animated GIF/WebP) or icon entries (for ICO); 1 for still images.

#### has_alpha

Whether the image has an alpha channel or transparency.

#### height

Image height in pixels as stored in the file header.

#### orientation

EXIF orientation tag (1..8) for JPEG; 1 for other formats or when absent.

#### width

Image width in pixels as stored in the file header.

For a JPEG with `orientation` 5..8, auto-oriented decoding swaps width and height.

```js
// Reusable resizer that caches filter weights and scratch buffers across calls.
+ class Resizer {
    // Creates a new reusable resizer.
    + static fn new() Resizer
    // Clears cached filter weights and releases scratch buffers.
    + fn reset() void
    // Scales `src` to `width` by `height` using `filter`, reusing cached weights and scratch buffers.
    + fn resize(src: Image, width: uint, height: uint, filter: Filter (Filter.lanczos)) Image !ImageError
    // Scales `src` directly into `dst` using `filter`, reusing cached weights and scratch buffers.
    + fn resize_into(src: Image, dst: Image, filter: Filter (Filter.lanczos)) void !ImageError
}
```

### Resizer

Reusable resizer that caches filter weights and scratch buffers across calls.

Use in servers, thumbnailers, or animation loops to avoid recomputing kernel weights
and reallocating intermediate buffers on every frame.

#### new

Creates a new reusable resizer.

#### reset

Clears cached filter weights and releases scratch buffers.

#### resize

Scales `src` to `width` by `height` using `filter`, reusing cached weights and scratch buffers.

#### resize_into

Scales `src` directly into `dst` using `filter`, reusing cached weights and scratch buffers.
