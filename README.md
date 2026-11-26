# lab9
# Tire Stud Detector (MATLAB)

A simple MATLAB script that decides whether a tire is **studded** or **non-studded** from a single photo, using classic image processing: grayscale conversion, masking, top-hat filtering, morphology and connected-component analysis (`regionprops`).

<!-- Add your own screenshot here, e.g.:
![Example result](images/result_studded.png)
-->

## How it works

```
Image ──► Resize ──► Grayscale ──► Tire mask ──► Bright spots ──► Clean-up ──► Components ──► Shape filter ──► Decision
```

| Step | What happens | Main functions |
|---|---|---|
| 1. Read & resize | Every image is scaled to a fixed width (600 px) so size limits work for all photos | `imread`, `imresize` |
| 2. Grayscale | RGB is converted to grayscale (values 0–1) | `rgb2gray`, `im2double` |
| 3. Tire mask | The dark tire is separated from the light background with Otsu's threshold, holes are filled, small objects removed, and the largest object kept. The mask is eroded slightly to ignore reflections on the tire edge | `graythresh`, `imfill`, `bwareaopen`, `bwareafilt`, `imerode` |
| 4. Candidate studs | Small bright spots inside the tire are found with a Gaussian blur + top-hat filter and an adaptive threshold (mean + 3·std inside the tire) | `imgaussfilt`, `imtophat` |
| 5. Clean-up | Remove 1–2 px noise, close small gaps, fill holes | `bwareaopen`, `imclose`, `imfill` |
| 6. Components | Each blob is measured | `bwconncomp`, `regionprops` |
| 7. Shape filter | A blob counts as a stud if it is small, round and not elongated | Area, circularity `4πA/P²`, eccentricity |
| 8. Decision | **STUDDED** if ≥ 10 studs (or ≥ 5 studs with a high density per tire area), otherwise **NON-STUDDED** | — |
| 9. Display | Input image · candidate mask with tire outline · final result with studs marked | `imshow`, `visboundaries` |

## Requirements

- MATLAB R2019b or newer
- Image Processing Toolbox

## Getting started

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/tire-stud-detector.git
   ```
2. Put your images in the same folder as the script and name them:
   ```
   studded_tire.jpg
   summer_tire.jpg
   ```
   Or change the file names at the top of the script:
   ```matlab
   imageFiles = {'studded_tire.jpg', 'summer_tire.jpg'};
   ```
3. Open MATLAB, set the **Current Folder** to the project folder and run:
   ```matlab
   tire_stud_detector
   ```
   If an image is not found, a file dialog opens so you can select it.

## Output

For each image the script opens a figure with three panels:

1. **Input** – the resized original image
2. **Candidate studs** – binary mask of bright spots, with the tire outline in green
3. **Result** – detected studs outlined in red and marked with yellow circles, with the decision in the title

It also prints a summary to the Command Window, for example:

```
studded_tire.jpg      studs:  NN   density:  N.NN /1e5 px   -> STUDDED TIRE
summer_tire.jpg       studs:   N   density:  N.NN /1e5 px   -> NON-STUDDED TIRE
```

## Parameters

All tunable values are at the top of the script:

| Parameter | Default | Meaning |
|---|---|---|
| `targetWidth` | 600 | Width (px) every image is resized to |
| `tireThrScale` | 1.0 | Multiplier for the Otsu threshold of the tire mask |
| `minTireArea` | 5000 | Smallest dark object kept as tire (px) |
| `edgeMargin` | 4 | Erosion (px) to ignore glints on the tire edge |
| `tophatRadius` | 6 | Top-hat disk radius, slightly larger than a stud (px) |
| `brightK` | 3.0 | Bright threshold = mean + `brightK` × std of top-hat inside tire |
| `minBrightAbs` | 0.10 | Minimum top-hat contrast |
| `minA`, `maxA` | 4, 120 | Allowed stud area (px) |
| `minCirc` | 0.6 | Minimum circularity |
| `maxEcc` | 0.85 | Maximum eccentricity |
| `minStudCount` | 10 | Studs needed for STUDDED |
| `minStudDensity` | 2 | Studs per 100,000 tire pixels for STUDDED |

### Tuning tips

| Problem | Try |
|---|---|
| Summer tire is detected as studded (reflections counted) | Increase `brightK` (3.5–4) or `minCirc` |
| Real studs are missed | Decrease `brightK` (2–2.5) or increase `maxA` |
| Tire mask includes background / misses parts of the tire | Change `tireThrScale` (0.8–1.2) |
| Studs at the tire edge are ignored | Decrease `edgeMargin` |

## Limitations

- Works best with a tire photographed on a light, even background.
- Strong reflections, wet surfaces or snow can look like studs.
- Thresholds depend on image resolution and lighting; tune them for your own photos.

## Project structure


```

## Author

Leslie Foncham Mbunda, Savonia University of Applied Sciences

## License

This project is released under the MIT License.
