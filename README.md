# valk-image

Image decoding, encoding and processing for [Valk](https://valk-lang.dev), written in
pure Valk. Reads and writes PNG, JPEG, WebP (lossy, lossless and animated), GIF (still
and animated) and BMP; probes headers without decoding pixels; resizes, crops, composites,
flips and rotates.

## Install

```sh
vman install github.com/0xlorenz/valk-image
```

## Basic usage

Read a file, make a thumbnail, write it back. The format follows the file extension.

```valk
use image

fn main() {
    let photo = image.read("photo.jpg") ! panic("Cannot read photo: " + E.message)
    let thumb = photo.cover(300, 200) ! panic("Cannot resize: " + E.message)
    thumb.write("thumb.png") ! panic("Cannot write thumbnail: " + E.message)
}
```

Images in memory are plain bytes: `width` by `height` pixels of 1 (gray), 3 (RGB) or
4 (RGBA) channels.

```valk
use image

fn main() {
    let img = image.Image.new(64, 64, 3) ! panic("Cannot create image")
    img.set_pixel(10, 10, .{ 255, 0, 0 })      // one red pixel
    let red = img.get(10, 10, 0)               // channel 0 of that pixel: 255
    let gray = img.to_gray()                   // a 1-channel copy
    let bytes = gray.encode_png()              // the file contents as a String
    println(red.to(String) + " " + bytes.bytes.to(String))
}
```

Functions that can fail throw `ImageError`, with the reason in `E.message`.

## High-performance & streaming APIs

Alongside the simple allocating APIs, `valk-image` provides zero-copy, buffer-reusing,
and streaming variants for servers and hot loops:

- **Header-only probing**: `image.probe(data)` and `image.probe_file(path)` inspect format,
  dimensions, channel count, alpha, EXIF orientation, and animation without decoding pixels.
- **Configurable DoS limits**: `image.decode_with(data, options)` (and `decode_*_with`,
  `read_with`) enforce custom `DecodeOptions` (`max_pixels`, `max_width`, `max_height`,
  `max_frames`, `auto_orient`) before allocating pixel buffers.
- **Zero-copy decode & streaming encode**: Decoders read directly from `local &[u8]` slices.
  Every encoder has a streaming `encode_*_into(writer)` twin, and `img.write_to(writer, format)`
  streams directly to any `io.Writer` (including files and sockets) without buffering the
  entire output file.
- **In-place & buffer-reusing transforms**: `flip_horizontal_in_place`, `flip_vertical_in_place`,
  and `rotate_180_in_place` allocate nothing; `crop_into`, `convert_into`, and `resize_into`
  write directly into a caller-provided `Image`.

```valk
use image

fn make_avatar(data: local &[u8], out: io.Writer) !image.ImageError {
    let info = image.probe(data) !>
    if info.width > 8192 || info.height > 8192 : throw .too_large("Image too large")
    let opts = image.DecodeOptions { max_pixels: 16 * 1024 * 1024, max_width: 8192, max_height: 8192 }
    let img = image.decode_with(data, opts) !>
    let thumb = img.cover(256, 256) !>
    thumb.flatten().write_to(out, image.Format.jpeg) !>
}
```

## API

### Files, probing and formats

| Function | Does |
|---|---|
| `image.probe(data)`, `image.probe_file(path)` | Reads header metadata (`ImageInfo`) without decoding pixels |
| `image.detect_format(data)` | Returns `?Format` (`png`, `jpeg`, `webp`, `gif`, `bmp`) |
| `image.is_png(data)`, `is_jpeg`, `is_webp`, `is_gif`, `is_bmp` | Check what the leading bytes are |
| `image.jpeg_orientation(data)` | The EXIF orientation tag, 1 to 8 |
| `image.read(path)`, `image.read_with(path, options)` | Reads and decodes a file, any supported format |
| `image.decode(data)`, `image.decode_with(data, options)` | Decodes bytes, auto-detecting the format |
| `image.decode_png(data)`, `decode_jpeg`, `decode_webp`, `decode_gif`, `decode_bmp` | Decode one format (plus `decode_*_with` variants); animations give frame 0 |
| `image.decode_gif_animation(data)`, `decode_webp_animation(data)` | Every frame composed onto the canvas (plus `*_with` variants) |
| `img.write(path)` | Encodes by extension (`.png`, `.jpg`/`.jpeg`, `.webp`, `.gif`, `.bmp`) and streams to disk |
| `img.write_to(writer, format)` | Encodes as `format` and streams directly to any `io.Writer` |
| `img.encode_png(level (6))` | PNG bytes with adaptive row filtering; `level` 0-9 |
| `img.encode_jpeg(quality (85), subsample_chroma (true))` | Baseline JPEG bytes; quality 1-100 |
| `img.encode_webp(quality (75))` | Lossy WebP bytes; quality 0-100, alpha kept losslessly |
| `img.encode_webp_lossless()` | Lossless WebP bytes, alpha included |
| `img.encode_gif(dither (true))` | GIF bytes; more than 256 colours are reduced to 256 |
| `img.encode_bmp()` | BMP bytes |
| `anim.encode_gif(dither (true))` | Animated GIF |
| `anim.encode_webp(quality (75))`, `anim.encode_webp_lossless()` | Animated lossy or lossless WebP |

Every encoder (`Image` and `Animation`) has an `encode_*_into(writer, ...)` twin that
writes to any `io.Writer` and returns the bytes written.

| Format | Reads | Writes |
|---|---|---|
| PNG | all bit depths and color types, palettes, transparency (`tRNS`), interlaced (Adam7) | 8-bit gray, RGB, RGBA with adaptive per-row filtering |
| JPEG | baseline and progressive, gray/YCbCr/RGB/CMYK/YCCK, any chroma sampling, EXIF orientation | baseline gray or YCbCr (4:2:0 or 4:4:4) |
| WebP | lossless, lossy with alpha, and animated (`ANIM`/`ANMF`) | lossless, lossy with alpha, and animated |
| GIF | still and animated, interlaced, transparency, local color tables | still and animated, transparency |
| BMP | uncompressed 1 to 32-bit, `BI_RGB`, `BI_BITFIELDS`, `BI_ALPHABITFIELDS` | 8-bit gray, 24-bit RGB, 32-bit RGBA (V4) |

An `Animation` holds `frames` and `loops`, how often it plays (0 for forever). Each
`Frame` holds a full-size `image` and its `delay_ms`.

```valk
let anim = image.decode_gif_animation(data) ! panic("Not a GIF: " + E.message)
each anim.frames as frame, i {
    frame.image.write("frame-" + i + ".png") ! panic("Cannot write frame")
}

let blink = image.Animation { frames: .{ image.Frame { image: on, delay_ms: 500 }, image.Frame { image: off, delay_ms: 500 } } }
let gif = blink.encode_gif() ! panic("Cannot encode: " + E.message)
let webp = blink.encode_webp_lossless() ! panic("Cannot encode: " + E.message)
```

### Image

| Member | Does |
|---|---|
| `Image.new(width, height, channels (4))` | A black, transparent image |
| `Image.from_pixels(width, height, channels, pixels)` | Wraps existing bytes |
| `width`, `height`, `channels`, `pixels`, `stride` | Dimensions and raw bytes |
| `get(x, y, channel (0))`, `set(x, y, value, channel (0))` | One byte of one pixel |
| `get_pixel(x, y)`, `set_pixel(x, y, values)` | Read-only view / write all channels of one pixel |
| `row(y)`, `row_view(y)` | Writable / read-only slice of one row |
| `clone()`, `to_gray()`, `to_rgb()`, `to_rgba()` | Copies, converted when asked |
| `convert_into(dst)` | Converts channels directly into an existing `Image` |
| `flatten(background ("\xff\xff\xff"))` | Composites RGBA onto a solid background and returns RGB |
| `fill(color)`, `fill_rect(x, y, w, h, color)` | Fills the image or a clipped rectangle in place |
| `blit(src, x, y, blend (true))` | Draws `src` onto the image with optional Porter-Duff source-over blending |

### Transforms

| Method | Does |
|---|---|
| `resize(width, height, filter (lanczos))` | Scales to exactly that size (premultiplied alpha for RGBA) |
| `resize_into(dst, filter (lanczos))` | Scales directly into an existing `Image` |
| `fit(width, height, filter (lanczos))` | Largest size that fits, same proportions |
| `cover(width, height, filter (lanczos))` | Fills the size and crops the overflow evenly |
| `contain(width, height, background, filter)` | Fits inside the size and centers on a `background`-filled canvas |
| `crop(x, y, width, height)`, `crop_into(..., dst)` | A rectangle of the image |
| `flip_horizontal()`, `flip_horizontal_in_place()` | Mirrors left to right |
| `flip_vertical()`, `flip_vertical_in_place()` | Mirrors top to bottom |
| `rotate_90()`, `rotate_180()`, `rotate_180_in_place()`, `rotate_270()` | Turns clockwise |

The resize filters are `image.Filter.nearest`, `box`, `bilinear`, `bicubic` and
`lanczos`. `nearest` is fastest and blocky, `lanczos` is slowest and sharpest.

### Errors

`ImageError` is a tagged union with four variants, each carrying a message: `invalid(String)`
(the data is not that format, or I/O failed), `unsupported(String)` (a valid file using a
feature this library does not read), `too_large(String)` (exceeds `MAX_PIXELS` or a
`DecodeOptions` limit) and `range(String)` (a coordinate, size or frame list outside allowed
bounds). Read `E.message` or convert `E` directly to a `String`.

## Example: a thumbnail service

An HTTP handler that enforces a pixel budget and answers with a JPEG thumbnail.

```valk
use image
use valk.http

fn main() {
    http.serve("127.0.0.1", 8080, thumbnail) ! panic("Cannot start the server")
}

fn thumbnail(req: http.Request) http.Response {
    let opts = image.DecodeOptions { max_pixels: 16 * 1024 * 1024 }
    let photo = image.decode_with(req.body, opts) ! return http.Response.text("Not an image: " + E.message, 400)
    let thumb = photo.cover(300, 200) ! return http.Response.text("Cannot resize: " + E.message, 400)
    return http.Response.new(thumb.flatten().encode_jpeg(85), 200, "image/jpeg")
}
```

```sh
curl --data-binary @photo.png http://127.0.0.1:8080/ -o thumb.jpg
```

## Development

```sh
make test   # runs tests/ against the reference images in tests/assets
make lint   # builds ./src with --lint --deny-warnings
make docs   # regenerates docs/api.md and docs/api-full.md
```

## License

[MIT](LICENSE).
