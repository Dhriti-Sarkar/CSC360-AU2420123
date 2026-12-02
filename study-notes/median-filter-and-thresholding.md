# Median Filter & Thresholding (explained simply)

Two techniques that kept coming up in the end-sem projects ([end-sem-image-projects-overview](end-sem-image-projects-overview.md)). Both build on [convolution-and-spatial-filtering](convolution-and-spatial-filtering.md) and [image-contrast-histograms-and-equalization](image-contrast-histograms-and-equalization.md).

## Median filter (Group 4)

For each pixel, look at its neighbourhood (e.g. 3 × 3), **sort** the values, and replace the pixel with the **middle** one.

```
Neighbourhood:  12  15  14
                13 255  16     sorted: 0 12 13 14 15 16 16 17 255
                 0  17  16     median = 15  → the 255 "salt" dot disappears
```

| | Convolution (mean/blur) | Median |
|---|---|---|
| How | Weighted sum of neighbours | Sort neighbours, take middle |
| Linear? | Yes | No |
| Effect of one extreme value | Pulls the average toward it, smears it | Ignored (it ends up at the end of the sorted list) |
| Edges | Blurred | Mostly kept sharp |
| Best for | Gaussian-like noise | Salt-and-pepper noise (random black and white dots) |

Cost: sorting each neighbourhood is slower than a weighted sum, but for small windows it doesn't matter.

## Thresholding (Groups 1, 9, 10)

Turns a **grayscale** image into a **binary** image: each pixel becomes foreground or background.

```
output(x, y) = 255 if input(x, y) > T else 0
```

- Used to separate objects from the background before counting or measuring them: cracks (dark lines on a wall), heads in a classroom, birds in a garden.
- After thresholding, connected groups of foreground pixels can be counted and measured (bounding boxes, sizes in pixels).
- **Choosing T:** look at the histogram. If it has two clear peaks (object and background), a threshold between them works well. If not, simple global thresholding struggles (HIPR2).
- **Otsu's method** (Lecture 22) picks T automatically by finding the split that best separates the two groups.
- Uneven lighting breaks a single global T; **adaptive** thresholding uses a different T for each region.

## Key takeaway
> A median filter sorts neighbours and keeps the middle, so isolated noise dots vanish while edges stay sharp. Thresholding splits a grayscale image into foreground and background, which is the first step before counting or measuring objects.
