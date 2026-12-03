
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
// How `resize` samples the source.
+ enum Filter { nearest, box, bilinear, bicubic, lanczos }
// A supported image file format.
+ enum Format { png, jpeg, webp, gif, bmp }
```

## Functions for 'main'

```js
// Decodes an image, recognizing the format from its first bytes: PNG, JPEG, WebP, GIF or BMP. An animated GIF or WebP gives its first frame.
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
// Decodes a JPEG image.
+ fn decode_jpeg(data: local &[u8]) Image !ImageError
// Decodes a JPEG image like `decode_jpeg`, enforcing `options` (including `auto_orient`).
+ fn decode_jpeg_with(data: local &[u8], options: DecodeOptions) Image !ImageError
// Decodes a PNG image.
+ fn decode_png(data: local &[u8]) Image !ImageError
// Decodes a PNG image like `decode_png`, enforcing `options`.
+ fn decode_png_with(data: local &[u8], options: DecodeOptions) Image !ImageError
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
// Whether `data` starts like a Windows bitmap.
+ fn is_bmp(data: local &[u8]) bool
// Whether `data` starts with a GIF signature.
+ fn is_gif(data: local &[u8]) bool
// Whether `data` starts with the JPEG marker sequence.
+ fn is_jpeg(data: local &[u8]) bool
// Whether `data` starts with the PNG signature.
+ fn is_png(data: local &[u8]) bool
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

    // Draws `src` onto this image at `(x, y)` in place, clipping to the image bounds.
    + fn blit(src: Image, x: int, y: int, blend: bool (true)) void
    // Returns a copy.
    + fn clone() Image
    // Returns exactly `width` by `height`: the image is scaled to fit inside that size while preserving proportions and centered on a `background`-filled canvas.
    + fn contain(width: uint, height: uint, background: local &[u8] ("\x00\x00\x00\x00"), filter: Filter (Filter.lanczos)) Image !ImageError
    // Converts the image's channels into `dst` (which must have the same width and height) without allocating.
    + fn convert_into(dst: Image) void !ImageError
    // Returns exactly `width` by `height`: the image is scaled to cover that size and the overflow is cropped away evenly on both sides.
    + fn cover(width: uint, height: uint, filter: Filter (Filter.lanczos)) Image !ImageError
    // Returns the `width` by `height` rectangle whose top-left corner is (`x`, `y`).
    + fn crop(x: uint, y: uint, width: uint, height: uint) Image !ImageError
    // Copies the `width` by `height` rectangle at (`x`, `y`) into `dst` without allocating.
    + fn crop_into(x: uint, y: uint, width: uint, height: uint, dst: Image) void !ImageError
    // Encodes the image as a Windows bitmap: 8-bit with a gray palette, 24-bit RGB, or 32-bit RGBA with a V4 header so readers know where the alpha is.
    + fn encode_bmp() String
    // Streams the image as a bitmap to `out` one row at a time and returns the bytes written; see `encode_bmp`.
    + fn encode_bmp_into(out: Writer) uint !io:IoError
    // Encodes the image as a GIF, with more than 256 colours reduced to a palette of 256.
    + fn encode_gif(dither: bool (true)) String !ImageError
    // Streams the image as a GIF to `out` and returns the bytes written; see `encode_gif`.
    + fn encode_gif_into(out: Writer, dither: bool (true)) uint !ImageError
    // Encodes the image as a baseline JPEG at `quality` (1..100).
    + fn encode_jpeg(quality: uint (85), subsample_chroma: bool (true)) String
    // Streams the image as JPEG to `out` one MCU row at a time and returns the bytes written; see `encode_jpeg`.
    + fn encode_jpeg_into(out: Writer, quality: uint (85), subsample_chroma: bool (true)) uint !io:IoError
    // Encodes the image as PNG: 8-bit gray, RGB or RGBA.
    + fn encode_png(level: uint (6)) String
    // Streams the image as PNG to `out` and returns the bytes written; see `encode_png`.
    + fn encode_png_into(out: Writer, level: uint (6)) uint !io:IoError
    // Encodes the image as a lossy WebP at `quality`, from 0 (smallest) to 100 (best).
    + fn encode_webp(quality: uint (75)) String !ImageError
    // Writes the image as a lossy WebP to `out` and returns the bytes written; see `encode_webp`.
    + fn encode_webp_into(out: Writer, quality: uint (75)) uint !ImageError
    // Encodes the image as a lossless WebP: every pixel, and the alpha of an RGBA image, is kept exactly.
    + fn encode_webp_lossless() String !ImageError
    // Writes the image as a lossless WebP to `out` and returns the bytes written; see `encode_webp_lossless`.
    + fn encode_webp_lossless_into(out: Writer) uint !ImageError
    // Fills the entire image with `color` in place.
    + fn fill(color: local &[u8]) void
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
    // Returns channel `channel` of pixel (`x`, `y`); panics outside the image or channel range.
    + fn get(x: uint, y: uint, channel: u8 (0)) u8
    // Returns a read-only view of all channels of pixel (`x`, `y`); panics outside the image.
    + fn get_pixel(x: uint, y: uint) &[u8]
    // Creates a black, fully transparent image. `channels` must be 1, 3 or 4.
    + static fn new(width: uint, height: uint, channels: u8 (4)) Image !ImageError
    // The byte offset of pixel (`x`, `y`).
    + fn offset(x: uint, y: uint) uint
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
    // Sets channel `channel` of pixel (`x`, `y`); panics outside the image or channel range.
    + fn set(x: uint, y: uint, value: u8, channel: u8 (0)) void
    // Sets every channel of pixel (`x`, `y`) from `values`, one byte per channel.
    + fn set_pixel(x: uint, y: uint, values: local &[u8]) void
    // Bytes per row.
    + get stride: uint
    // Returns a one-channel copy, weighting the channels as the eye does (Rec. 601).
    + fn to_gray() Image
    // Returns a three-channel copy; the alpha of an RGBA image is dropped.
    + fn to_rgb() Image
    // Returns a four-channel copy; the added alpha is opaque.
    + fn to_rgba() Image
    // Encodes the image by the extension of `path` (`.png`, `.jpg`/`.jpeg`, `.webp`, `.gif` or `.bmp`) and writes it there, with each encoder's defaults; WebP is lossy.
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
