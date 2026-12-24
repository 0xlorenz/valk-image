
# Documentation

Namespaces: [main](#main)

---

# main

## Aliases for 'main'

```js
// The most pixels an `Image` may hold: a hostile header cannot ask for more memory.
+ value MAX_PIXELS (64 * 1024 * 1024)
```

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

```js
// An 8-bit RGBA color.
+ class Color {
    + a: u8
    + b: u8
    + g: u8
    + r: u8
}
```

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

```js
// One picture of an animation: the whole canvas as it shows at that moment.
+ class Frame {
    // How long the frame shows, in milliseconds.
    + delay_ms: uint
    // The full image at this point of the animation.
    + image: Image
}
```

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
