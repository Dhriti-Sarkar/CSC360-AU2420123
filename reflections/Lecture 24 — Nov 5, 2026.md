# Lecture 24 — Nov 5, 2026

## TODO / Topics covered (revision checklist)

- [ ] Know that this was a project session (no lecture, no slides, group-by-group check-ins), run like Lectures 12–14
- [ ] Know the new project topic: explain PNG, JPEG, and GIF with binary-level details, backed by code and demos
- [ ] For each format, be able to say what it is, where it is used, how it differs from the other two, and when it is the better choice
- [ ] Know the one-line summary of each format from the textbook: GIF = indexed, 256 colours, simple animation; PNG = lossless, full alpha channel; JPEG = lossy, built for photographs
- [ ] Know what "binary-level details" means: the actual bytes inside the file and how they are laid out (signatures, headers, chunks/blocks/markers)
- [ ] Know the byte order of each format: PNG and JPEG are big-endian, GIF is little-endian
- [ ] Know the outline of the JPEG pipeline: colour conversion → cosine transform (DCT) → quantization → lossless entropy coding
- [ ] Understand the AI rule for the project: AI is allowed, as long as we know what we have worked on

## Questions discussed in class

- How is each group progressing, and what doubts does the group have?
- How should we actually start working on the topic we were assigned?
- Where should the research start before any code is written?
- What is the rule on using AI for this project?

## Key takeaways

- Project session with no lecture. The professor walked around and met each group about progress, doubts, and how to approach the assigned topic. The check-ins pointed each group in the right direction; actually getting started was left to us.
- The earlier project (Lectures 12–19) was building an application. This one is research plus demos: explain PNG, JPEG, and GIF at the byte level, compare them, and write code that demonstrates it.
- My group started with the prescribed textbook. Chapter 1 of Burger & Burge covers GIF, PNG, and JPEG in one section, so all three can be read side by side, and a later part of the same section covers bits, bytes, and byte order. Shared knowledge first, code and demos after.
- **GIF:** indexed colour, at most 256 colours from a colour table, can store several images in one file for simple animations.
- **PNG:** lossless, supports a proper alpha channel for transparency, recommended by the textbook for new web software.
- **JPEG:** lossy, designed for continuous-tone images like photographs. It is a combination of steps: colour conversion, cosine transform, and a final lossless compression.
- **Byte order (from Lecture 23):** every format has to decide how numbers are written into bytes. PNG stores integers big-endian (network byte order); GIF stores them little-endian. All three are raster formats (Lecture 2), so each stores a grid of pixels in some form.
- **AI rule:** AI is allowed as long as we know what we have worked on. The rule is about ownership, not about avoiding AI. Same idea as Lecture 21 (AI makes producing code easy; understanding it is still the hard part) and Lecture 18 (you have to be able to defend your own design decisions). If someone asks why a PNG begins the way it does, a copied answer is not enough.
- To use AI well we have to know what we want from it: the methodology and principles (networking, database design, security protocols) are defined by us first, then AI helps put it together.
- Challenging part: the binary-level side, especially JPEG, which is the most complex of the three. Covering three formats with research, comparison, and a demo each means planning our time carefully.
- Sources consulted: RFC 2083 (PNG spec), GIFLIB "What's In A GIF: Bits and Bytes", File Format Docs "What is a JPEG file?".
