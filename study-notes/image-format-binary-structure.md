# PNG, GIF & JPEG at the Byte Level (explained simply)

What is actually inside each file. Every format starts with a recognisable **signature** ("magic bytes"), then a structured sequence of blocks, and each one picks a byte order for its numbers ([byte-order-and-endianness](byte-order-and-endianness.md)). Overview and comparison: [png-jpeg-gif-comparison](png-jpeg-gif-comparison.md).

## PNG (big-endian) — source: RFC 2083

**Signature (8 bytes):**
```
89 50 4E 47 0D 0A 1A 0A
    P  N  G  \r \n ^Z \n
```
Each byte has a reason: `89` (high bit set) catches transfers that strip the 8th bit; `0D 0A` vs `0A` catches line-ending conversion; `1A` stops the file being printed by DOS `type`.

**Then a sequence of chunks**, each laid out the same way:

| Field | Size | Notes |
|---|---|---|
| Length | 4 bytes | Big-endian, length of the data only |
| Type | 4 bytes | ASCII, e.g. `IHDR`, `PLTE`, `IDAT`, `IEND` |
| Data | Length bytes | |
| CRC | 4 bytes | Checksum over type + data |

- **IHDR** (always first, 13 bytes): width (4), height (4), bit depth (1), colour type (1), compression (1), filter (1), interlace (1).
- Colour types: 0 greyscale, 2 RGB, 3 palette, 4 greyscale + alpha, 6 RGBA.
- **IDAT**: the pixels, row by row, each row prefixed by a filter byte (None, Sub, Up, Average, Paeth), then all compressed with zlib/DEFLATE.
- **IEND**: empty chunk that marks the end.
- Chunk name case carries meaning: uppercase first letter = critical chunk, lowercase = optional (ancillary).

## GIF (little-endian) — source: GIFLIB "What's In A GIF"

| Part | Bytes | Contents |
|---|---|---|
| Header | 6 | `GIF87a` or `GIF89a` in ASCII |
| Logical Screen Descriptor | 7 | width (2, LE), height (2, LE), packed flags, background colour index, aspect ratio |
| Global Colour Table | 3 × 2^(N+1) | R, G, B per entry, up to 256 entries; N comes from the packed byte |
| Extensions (optional) | | start with `21`; `21 F9` = Graphic Control (frame delay, transparent index) |
| Image Descriptor | 10 | starts with `2C`; position, size, local colour table flag |
| Image data | | LZW-compressed palette indices, in sub-blocks of ≤ 255 bytes |
| Trailer | 1 | `3B` |

Example: a 10 × 10 GIF has width bytes `0A 00`, not `00 0A`, because the low byte comes first (little-endian). Animation = several Graphic Control + Image Descriptor pairs in one file; looping uses the `NETSCAPE2.0` application extension.

## JPEG (big-endian) — source: File Format Docs

A JPEG is a sequence of **markers**, each `FF` followed by a code. Most are followed by a 2-byte big-endian length (which includes the 2 length bytes themselves).

| Marker | Bytes | Meaning |
|---|---|---|
| SOI | `FF D8` | Start of image (first two bytes of every JPEG) |
| APP0 / APP1 | `FF E0` / `FF E1` | JFIF info / Exif metadata (camera, date, orientation) |
| DQT | `FF DB` | Quantization tables |
| SOF0 | `FF C0` | Start of frame: precision, height, width, components |
| DHT | `FF C4` | Huffman tables |
| SOS | `FF DA` | Start of scan: the compressed image data follows |
| EOI | `FF D9` | End of image |

Inside the compressed data, a real `FF` byte is written as `FF 00` ("byte stuffing") so it is not mistaken for a marker.

**The pipeline that produces that data** (why JPEG is the hardest of the three):
1. Convert RGB → YCbCr (brightness + two colour-difference channels).
2. Optionally subsample the colour channels (the eye is less sensitive to colour detail).
3. Split into 8 × 8 blocks and apply the **DCT** (discrete cosine transform): pixels → frequencies.
4. **Quantize**: divide by the DQT table and round. *This is the lossy step*; the quality setting controls it.
5. Zigzag order, run-length encode the zeros, then **Huffman** code (lossless).

## Identifying a file from its first bytes

```
xxd -l 16 photo.jpg    # ff d8 ff ...
xxd -l 16 icon.png     # 89 50 4e 47 0d 0a 1a 0a ...
xxd -l 16 anim.gif     # 47 49 46 38 39 61 ...   (GIF89a)
```

A file's extension can lie; the signature does not. A minimal Java check:

```java
byte[] b = Files.readAllBytes(path);
if ((b[0] & 0xFF) == 0x89 && b[1] == 'P' && b[2] == 'N' && b[3] == 'G') return "PNG";
if ((b[0] & 0xFF) == 0xFF && (b[1] & 0xFF) == 0xD8) return "JPEG";
if (b[0] == 'G' && b[1] == 'I' && b[2] == 'F') return "GIF";
```

Reading a multi-byte field needs the right byte order: `ByteBuffer.wrap(b).order(ByteOrder.BIG_ENDIAN).getInt(16)` gives a PNG's width (offset 16 = 8 signature + 4 length + 4 `IHDR`), while a GIF's width is `ByteBuffer.wrap(b).order(ByteOrder.LITTLE_ENDIAN).getShort(6)`.

## Key takeaway
> Each format = signature + structured blocks + a byte-order choice. PNG: chunks with length/type/data/CRC, big-endian. GIF: header, screen descriptor, colour table, LZW blocks, little-endian. JPEG: `FF`-markers around DCT-quantized, Huffman-coded data, big-endian.
