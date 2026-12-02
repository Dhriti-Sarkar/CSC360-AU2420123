# PNG vs JPEG vs GIF: What Each Is For (explained simply)

The project topic for the second group project. This note covers the "what, where, how they differ, and when to choose" half; the byte-level half is in [image-format-binary-structure](image-format-binary-structure.md). All three are raster formats ([raster-vs-vector](raster-vs-vector.md)).

## One-line summary

| Format | In one line |
|---|---|
| **GIF** | Indexed colour (max 256), lossless for those colours, can hold several frames for simple animation |
| **PNG** | Lossless, full colour, proper alpha channel for transparency |
| **JPEG** | Lossy, built for photographs and other continuous-tone images |

## Side-by-side

| | GIF | PNG | JPEG |
|---|---|---|---|
| Compression | LZW (lossless) | DEFLATE (lossless) | DCT + quantization (lossy) + Huffman |
| Colours | Up to 256 from a palette | Greyscale, palette, or truecolour (up to 16 bits per channel) | 24-bit colour (8 bits per channel), usually as YCbCr |
| Transparency | One palette entry can be fully transparent (on/off) | Full alpha channel (0–255 per pixel) | None |
| Animation | Yes (multiple frames) | Not in the core format | No |
| Byte order | Little-endian | Big-endian | Big-endian |
| Good at | Small graphics, simple animation | Screenshots, logos, UI, text, anything needing exact pixels or transparency | Photos, natural scenes |
| Bad at | Photos (only 256 colours, banding) | Photos (lossless files are large) | Sharp edges and text (ringing/blocky artifacts), repeated re-saving |

## Why the differences exist

- **GIF** was designed when displays had few colours. A palette of 256 entries means each pixel is just an index (1 byte or less), which is small and simple.
- **PNG** was designed as a better, patent-free replacement for GIF: full colour, real alpha, and lossless compression that keeps every pixel exact.
- **JPEG** accepts losing detail the eye barely notices (fine colour detail and high frequencies) in exchange for much smaller photos. Each re-save loses a little more.

Transparency ties back to the Alpha channel from [pixel-storage-rgba-and-indexing](pixel-storage-rgba-and-indexing.md): PNG stores RGBA; GIF can only mark one colour as "invisible"; JPEG has no alpha at all.

## When to choose which

- **Photograph or camera image** → JPEG.
- **Logo, icon, diagram, screenshot, text** → PNG (sharp edges stay sharp, exact colours).
- **Needs smooth or partial transparency** → PNG.
- **Simple, short animation with few colours** → GIF (still widely supported everywhere).
- **Image you will edit and save many times** → keep a PNG working copy; export JPEG at the end.

## Ideas for demos

- Save the same photo and the same screenshot as all three formats; compare file size and zoom in on edges.
- Save a JPEG at several quality levels and show file size vs visible artifacts.
- Reduce a photo to 256 colours (GIF) to show banding.
- Show a hex dump of each file's first bytes (see [image-format-binary-structure](image-format-binary-structure.md)).

## Key takeaway
> GIF = palette and animation, PNG = exact pixels and real transparency, JPEG = small photos at the cost of some detail. The right choice depends on what the image contains, not which format is "best".
