# Image Format Inspector: Project Skeleton (explained simply)

How our PNG/JPEG/GIF project is set up to show the bytes inside each file. Builds on [image-format-binary-structure](image-format-binary-structure.md) and [pixel-storage-rgba-and-indexing](pixel-storage-rgba-and-indexing.md).

## The idea

1. Generate **one** small test image in Java.
2. Save it as PNG, JPEG, and GIF.
3. Read each file byte by byte with a format-specific **inspector** and label every part.
4. Print the result as a hex dump table: real bytes next to what they mean.

Using the same image for all three keeps the comparison fair: any difference in size or structure comes from the format, not the picture.

## The test image (16 × 16)

- Red grows left → right, green grows top → bottom, blue fixed at 128.
- Every pixel is different and predictable, so you can check decoded values by hand.
- Raw size: 16 × 16 × 3 = **768 bytes** (RGB), 16 × 16 × 4 = **1,024 bytes** (RGBA).

Worked example with the Lecture 23 formula, pixel at column 5, row 3:
```
index = (row * width + col) * 3 = (3 * 16 + 5) * 3 = 159
bytes 159..161 = 55 33 80  →  R = 85, G = 51, B = 128
```

## Why two copies of the image

The image is built as `BufferedImage.TYPE_INT_ARGB`. A second copy is kept **without alpha** because ImageIO's JPEG and GIF writers want an image with no alpha channel (JPEG has no alpha at all; GIF only has a single transparent palette entry). This is the RGB vs RGBA difference in practice.

## The core rule: segments cover every byte

A **segment** = start offset + length + name + meaning.

> Every byte of the file belongs to exactly one segment. No gaps, no overlaps.

| Format | Typical segments |
|---|---|
| PNG | signature, then per chunk: length, type, data, CRC |
| GIF | header, logical screen descriptor, colour table, extensions, image descriptor, LZW sub-blocks, trailer |
| JPEG | SOI, each marker + length + payload, compressed scan data, EOI |

Why the rule is useful: it is checkable. Sort the segments by offset; each one must start exactly where the previous one ended, and the last must end at the file length. If not, the inspector has missed or double-counted something.

## Reading binary values in Java

From the Oracle "Data Streams" tutorial:

- `DataInputStream` reads primitive values (`readInt`, `readShort`, `readUnsignedByte`, ...) from a byte stream.
- A binary stream carries no type information: it doesn't say what each value is or where it starts. That knowledge has to come from the format specification, which is exactly what each inspector encodes.
- `DataInputStream` always reads **big-endian**. That fits PNG and JPEG, but GIF is little-endian, so for GIF use `ByteBuffer.order(ByteOrder.LITTLE_ENDIAN)` or swap the bytes ([byte-order-and-endianness](byte-order-and-endianness.md)).

## Final results (from the project README, presented Nov 17)

| Version | Size | Notes |
|---|---|---|
| Raw RGB | 768 bytes | 16 × 16 × 3 |
| PNG | 352 bytes | Only format smaller than the raw data (lossless DEFLATE on a smooth gradient) |
| JPEG | 659 bytes | Only 34 bytes are image data; the rest are markers, headers, and tables |
| GIF | 1,087 bytes | The colour palette alone is 768 bytes (256 entries × 3) |

On a tiny image, the fixed overhead of a format (tables, palettes, headers) dominates. File size depends on what a format carries, not only on the pixels. Byte order: PNG and JPEG big-endian, GIF little-endian.

## Key takeaway
> One shared test image, one inspector per format, and a strict "every byte in exactly one segment" rule turn three opaque files into tables you can read and check by hand.
