# Lecture 26 — Nov 17, 2026

## TODO / Topics covered (revision checklist)

- [ ] Know that this was the last session of the course: end-sem group presentations, no lecture
- [ ] Know the format: Groups 1–8 presented in class; Groups 9–12 presented in the professor's cabin (time limit)
- [ ] Be able to name the 12 end-sem projects and group them into categories (finding things in photos, changing how images look, files and formats, tools)
- [ ] Be able to link projects back to course topics (SVG → raster, contrast and histograms, filters, byte storage and byte order)
- [ ] Know how a median filter differs from a convolution filter
- [ ] Know what thresholding does and why several projects relied on it
- [ ] Know our project's results: the 16 × 16 image as raw RGB, PNG, JPEG, and GIF, and why the sizes differ
- [ ] Understand why a clear README lets someone follow a project without seeing the presentation

## Questions discussed in class

- What did each group build for the end-sem project, and how does it work?
- Why did each group make the design choices it did? (same presentation and Q&A format as Lectures 16–19)

## Key takeaways

- Last session of the course, used entirely for end-sem presentations. Only Groups 1–8 fit in class time; Groups 9–12 presented in the professor's cabin, so for those I only have their READMEs.
- The 12 projects (full list with repo links in [end-sem-image-projects-overview](../study-notes/end-sem-image-projects-overview.md)): wall crack detector, image edit detector, SVG renderer/rasterizer, median filter, ImageJ guide, grayscale contrast filter, **our PNG/JPEG/GIF byte-level inspector (Group 7)**, ImageLite compressor, classroom student counter, garden bird counter, image-to-PDF converter, JavaFX image annotator.
- Categories: finding things in photos (1, 2, 9, 10), changing how images look (4, 6), image files and formats (3, 7, 8, 11), tools for working with images (5, 12).
- Different from Lectures 16–19: that round was mostly JavaFX apps (tree editor, library browser, shape styler); this round was almost all image processing, matching the second half of the course.
- **Course connections:**
  - Group 3's SVG → raster = raster vs vector (Lecture 2).
  - Group 6's contrast filter = contrast and histograms (Lecture 22).
  - Group 4's median filter uses a pixel's neighbourhood like convolution (Lecture 22), but sorts the neighbours and takes the middle value instead of a weighted sum.
  - Thresholding appears in Groups 1, 9, and 10 (grayscale → binary foreground/background).
  - Group 8's JPEG quality slider = the lossy trade-off from Lecture 24.
- **Our project (Group 7):** final commit "Final Presentation" pushed Nov 16. The 16 × 16 image is 768 bytes as raw RGB (Lecture 23). As files: PNG 352 bytes, JPEG 659, GIF 1,087. Only PNG beat the raw data. In the JPEG only 34 bytes are image data; the rest are markers, headers, and tables. The GIF palette alone is 768 bytes. PNG and JPEG are big-endian, GIF little-endian.
- File size depends on the overhead a format carries (tables, palettes), not just the pixels. On a tiny image the overhead dominates.
- Lecture 20's repository standards showed up: Group 2 has a CI badge, Group 10's README shows 32 JUnit tests passing, ours has a results table and build/run instructions.
- A clear README is what let me follow the cabin presentations at all, but a README shows *what* a project does, not *why* it was built that way.
- Challenging part: taking in eight projects in one sitting.
- Insight: every project, whether counting birds, finding cracks, or compressing a photo, treats an image as a grid of numbers (Lectures 4 and 23). Twelve different problems on the same foundation.
- Sources consulted: MDN "Image File Type and Format Guide", ImageJ User Guide (Ferreira & Rasband), HIPR2 "Thresholding".
