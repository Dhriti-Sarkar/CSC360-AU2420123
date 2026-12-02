# End-Sem Image Projects: All 12 Groups (explained simply)

The final round of presentations. Descriptions come from each repository's README. Groups 9–12 presented in the professor's cabin, so for those the README is the only source. Compare with the first round of projects in [project-presentation-and-technical-qa](project-presentation-and-technical-qa.md).

## The projects

| Group | Project | What it does | Repository |
|---|---|---|---|
| 1 | Wall Crack Detector | Finds cracks in wall photos, highlights them, reports size and location in pixels | [CSC360-Group-01](https://github.com/Devang280904/CSC360-Group-01) |
| 2 | Simple-Image-Proof | Desktop app that points out areas of an image that may have been edited | [CSC360-Group2](https://github.com/satvikp-coder/CSC360-Group2) |
| 3 | RRR-SVGs | Reads SVG files, draws the shapes, converts vector graphics to raster images | [CSC360-Group3](https://github.com/bhavya1975/CSC360-Group3) |
| 4 | Median Filter | Removes salt-and-pepper noise with a median filter; uses ImageJ to open and show images | [CSC360-Group4_End](https://github.com/AI-AgentBuildr/CSC360-Group4_End) |
| 5 | ImageJ Guide | Installation (Windows, WSL), UI tour, and plugins for ImageJ | [CSC360-Group5-EndSem](https://github.com/Dhriti-Sarkar/CSC360-Group5-EndSem) |
| 6 | Grayscale Contrast Filter | Improves grayscale contrast with a slider window | [CSC360-Group-06-Endsem](https://github.com/KesarThakkar1410/CSC360-Group-06-Endsem) |
| **7** | **PNG, JPEG and GIF at Byte Level (ours)** | One 16 × 16 test image saved in all three formats, every byte labelled | [CSC360-Group7](https://github.com/Jawal23/CSC360-Group7) |
| 8 | ImageLite | GUI compressor: adjustable JPEG quality, aspect-preserving resize, preview, save | [CSC360-Group8-EndSem](https://github.com/Denim-Ahir/CSC360-Group8-EndSem) |
| 9 | Classroom Student Counter | JavaFX app that counts students in a photo with classical image processing, boxing each head candidate | [CSC360-GROUP9-ENDSEM](https://github.com/Quack-Duck12/CSC360-GROUP9-ENDSEM) |
| 10 | Counting Birds in Garden Photos | Uses ImageJ to count birds; README shows 32 JUnit tests passing | [CSC360-Group10](https://github.com/aneri-k/CSC360-Group10) |
| 11 | Image to PDF Converter | Python + Pillow command-line tool, one or many images → PDF | [CSC360-Group-11](https://github.com/Sneha8125/CSC360-Group-11) |
| 12 | JavaFX Image Editor | Draw translucent coloured rectangle markers on an image, save as PNG | [CSC360-JavaFX-Image-Editor-Group-12](https://github.com/Monsoon-2026/CSC360-JavaFX-Image-Editor-Group-12) |

## Four categories

| Category | Groups |
|---|---|
| Finding things in a photo | 1 (cracks), 2 (edits), 9 (students), 10 (birds) |
| Changing how an image looks | 4 (noise removal), 6 (contrast) |
| Image files and formats | 3 (SVG → raster), 7 (byte level), 8 (compression), 11 (→ PDF) |
| Tools for working with images | 5 (ImageJ guide), 12 (annotation) |

## Links back to the course

| Course topic | Projects |
|---|---|
| Raster vs vector ([raster-vs-vector](raster-vs-vector.md)) | 3 |
| Contrast and histograms ([image-contrast-histograms-and-equalization](image-contrast-histograms-and-equalization.md)) | 6 |
| Neighbourhood filters ([convolution-and-spatial-filtering](convolution-and-spatial-filtering.md), [median-filter-and-thresholding](median-filter-and-thresholding.md)) | 4 |
| Thresholding ([median-filter-and-thresholding](median-filter-and-thresholding.md)) | 1, 9, 10 |
| Pixel storage, byte order, formats ([image-format-binary-structure](image-format-binary-structure.md)) | 7, 8 |
| Repository standards ([github-repository-grading-criteria](github-repository-grading-criteria.md)) | 2 (CI badge), 10 (JUnit results), 7 (results table, build/run steps) |

## Real-world versions

- Crack detection → inspecting buildings and bridges without climbing them.
- Edit detection → checking photos used as proof in journalism and insurance.
- Counting students or birds → people counting in buildings, wildlife surveys.
- Compression → faster web pages; image → PDF → document scanning apps.
- Rectangle annotation → labelling objects to train machine learning models.
- SVG → raster → every time a vector icon is drawn on a screen.

## Key takeaway
> Twelve different problems, one foundation: every project treats an image as a grid of pixel values. A clear README is what makes a project understandable to someone who did not see it presented.
