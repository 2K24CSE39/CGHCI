# Computer Graphics & Human-Computer Interaction (`CGHCI`)

Coursework and weekly lab notebooks for **Perceptual Computing / Computer Graphics & Human-Computer Interaction**, Department of Computer Science, University of Sindh.

---

## Lab Index

| Week | Notebook | Topics Covered |
|---|---|---|
| Week 02 | [`week02/week02-lab 39.ipynb`](./week02/week02-lab%2039.ipynb) | Four-step image processing pipeline: RGB to grayscale, brightness & contrast adjustment, thresholding, image memory calculation, `3×3` mean filtering, contrast stretching, and Sobel edge detection |

### Week 02 Lab Breakdown
- **Worked Samples**
  1. `rgb_to_grayscale(r, g, b)` — RGB to rounded grayscale luminosity conversion
  2. `adjust_brightness_contrast(image, alpha, beta)` — Linear brightness and contrast adjustment
- **Lab Problems**
  1. **Thresholding** (`threshold_image`) — Convert grayscale values into binary black (`0`) or white (`255`)
  2. **Image Memory** (`display_memory_bytes`) — Calculate uncompressed image size in bytes
  3. **Average 9 Pixels** (`mean_filter_3x3`) — Compute rounded mean of a `3×3` neighborhood
  4. **Change Image Contrast** (`contrast_stretch`) — Linearly rescale pixel intensities to a target range
  5. **Sobel Edge Detection** (`sobel_response`) — Compute `gx`, `gy`, and edge response on a `3×3` block

---

## Running the Notebook

```bash
pip install numpy jupyter
jupyter notebook "week02/week02-lab 39.ipynb"
```

---

## Author

**Asif Ali Jamali** (`2K24CSE39`) — Department of Computer Science, University of Sindh  
[GitHub](https://github.com/2K24CSE39) • [LinkedIn](https://www.linkedin.com/in/asifalijamali1107)
