# Artist-Directed NPR for 3D Gaussian Splatting

**Artist-Directed Non-Photorealistic Rendering for 3D Gaussian Splatting Through a Parameterized Style Space**

Katelyn A. Clark · Advisor: Dr. Joe Geigel · MS Computer Science Project, Rochester Institute of Technology, Fall 2026

![Pipeline overview: a 3DGS scene, user style controls, the modified renderer, and the stylized output](pipeline.jpg)

<sub>Pipeline photograph by J Cruikshank on [Unsplash](https://unsplash.com/photos/_cLSVP7ZsbA).</sub>

This repository contains a browser-based 3D Gaussian Splatting (3DGS) viewer that stylizes pretrained scenes at render time. Most 3DGS stylization methods define a style with a reference image. Here, a style is instead a set of six interpretable controls: **palette, stroke scale, abstraction, directionality, elongation, and density**. Each control maps to a specific Gaussian rendering parameter. Changes take effect immediately and are fully reversible: the scene is never retrained, and the stored Gaussian data is never modified.

> **Research question:** Can artists define a coherent 3D style directly through interpretable parameters?

---

## Contents

- [Style controls](#style-controls)
- [Results](#results)
- [System architecture](#system-architecture)
- [Getting started](#getting-started)
- [Using the viewer](#using-the-viewer)
- [Preparing your own scenes](#preparing-your-own-scenes)
- [Evaluation](#evaluation)
- [Repository structure](#repository-structure)
- [Limitations](#limitations)
- [Acknowledgments](#acknowledgments)

---

## Style controls

<img src="style-controls.png" alt="The six style controls: palette, stroke scale, abstraction, directionality, elongation, and density" width="420" align="right">

Every scalar control is a 0–100% slider normalized to $[0, 1]$. All of them act on the *projected* (screen-space) Gaussian, so the stored 3D scene is never changed.

| Control | What it changes | Mapping |
| --- | --- | --- |
| **Palette** | Gaussian color | Each Gaussian's base (DC) color snaps to the nearest of five chosen swatches by RGB distance. Mapping turns on once all five swatches are set. |
| **Stroke scale** | Size of both projected axes | Multiplier $1 + 2s$ (up to 3×); aspect ratio unchanged |
| **Abstraction** | Visibility and size | Deterministically hides Gaussians, keeping about 35% at 100%. Survivors are enlarged by up to 1.8×. |
| **Directionality** | Mark orientation | Rotates each major axis toward horizontal screen space; fully aligned at 100% |
| **Elongation** | Major-axis length only | Multiplier $1 + 2e$ on the major axis (up to 3×) |
| **Density** | Number of rendered Gaussians | Keeps 10–100% of Gaussians, sampled evenly per cell of a 16×16 screen-space grid. Depth order is preserved, and opacity is not modified. |

Density runs on the CPU, filtering the depth-sorted render list. The other five controls run in the GPU vertex shader through shader uniforms.

<br clear="right">

## Results

The same scene rendered with the built-in presets, and with one preset plus a custom palette:

![Original scene alongside Impressionism, Watercolor, Oil Paint, Woodblock, and Watercolor + palette renderings](stylization-results.jpg)

## System architecture

![Architecture: browser application, modified GaussianSplats3D renderer, vertex shader modifications, and WebGL output](architecture.png)

The viewer is built with Vite, JavaScript, and Three.js on top of a modified copy of [GaussianSplats3D](https://github.com/mkkellogg/GaussianSplats3D) v0.4.7. The original renderer still handles covariance projection, depth sorting, rasterization, and alpha blending. The changes hook in at two points:

1. **CPU (Web Worker):** after depth sorting, spatial density selection filters the render-index list.
2. **GPU (vertex shader):** palette mapping, abstraction, and the projected-basis changes (stroke scale, elongation, directionality) are applied per Gaussian before rasterization.

Most of the renderer changes live in `external/gaussian-splats-3d-web/src/splatmesh/` (`SplatMesh.js`, `SplatMaterial.js`, `SplatMaterial3D.js`). The control API is exposed as `setNprStrokeScale`, `setNprDirectionality`, `setNprElongation`, `setNprDensity`, and `setNprAbstraction` on the `SplatMesh`.

---

## Getting started

### Prerequisites

- **Node.js** 20.19+ or 22.12+ (required by Vite 8)
- A desktop browser with WebGL 2
- **Python 3** (optional), only for scene conversion and the evaluation scripts

### 1. Clone

```bash
git clone https://github.com/kaclark219/controllable-npr-3dgs.git
cd controllable-npr-3dgs
```

The sample scenes in `viewer/public/models/` are committed directly to the repository, so the clone is about 220 MB.

### 2. Build the modified renderer

The viewer depends on the local copy of GaussianSplats3D, which must be built once before the viewer will run (and rebuilt after any change to its `src/`):

```bash
cd external/gaussian-splats-3d-web
npm install
npm run build-library            # macOS / Linux
# npm run build-library-windows  # Windows (cmd)
cd ../..
```

### 3. Run the viewer

```bash
cd viewer
npm install
npm run dev
```

Then open the local URL Vite prints (usually `http://localhost:5173`). The kitchen scene loads by default.

> If the console shows *"The custom DC-palette uniforms were not found. Rebuild the local renderer."*, the viewer is using a stale build. Re-run step 2.

For a production build, run `npm run build` and serve `viewer/dist/` (or use `npm run preview`).

---

## Using the viewer

The right-hand panel holds all controls:

- **Style Preset**: applies a starting configuration. You can still adjust any slider afterward.
- **Color Palette**: click each of the five swatches to choose a color. The palette is applied once all five are set.
- **Sliders**: Abstraction, Stroke Scale, Directionality, Density, and Elongation. You can drag them or type a percentage.
- **Select File**: loads a `.ksplat`, `.splat`, or `.ply` scene from disk.
- **Reset Scene**: reloads the default scene and clears the palette, sliders, and preset.

### Presets

Presets set slider values only. Choose the palette separately.

| Preset | Abstraction | Stroke scale | Directionality | Density | Elongation |
| --- | ---: | ---: | ---: | ---: | ---: |
| Impressionism | 20 | 20 | 50 | 60 | 60 |
| Watercolor | 10 | 20 | 10 | 15 | 15 |
| Oil Paint | 80 | 50 | 25 | 65 | 0 |
| Woodblock | 55 | 35 | 75 | 0 | 45 |

Presets are defined in `viewer/src/main.js` (`stylePresets`). Add an entry there, and an option in the dropdown list above it, to create your own.

### Included scenes

`viewer/public/models/` contains `kitchen.ksplat` (the default), `garden.ksplat`, `bicycle.ksplat`, `bonsai_high.ksplat`, `bonsai_trimmed.ksplat`, and `person.ksplat`. To change the default scene, edit `originalScenePath` in `viewer/src/main.js`.

---

## Preparing your own scenes

Any pretrained 3DGS scene in standard PLY format will work. For faster loading, convert it to `.ksplat`.

**Checkpoint → PLY.** `viewer/public/convert_checkpoint.py` converts a `.safetensors` checkpoint with `mean`, `scale`, `rotation`, `opacity`, `sh_coeffs_dc`, and `sh_coeffs_rest` tensors into a standard 3DGS PLY file:

```bash
pip install numpy safetensors
python viewer/public/convert_checkpoint.py scene.safetensors scene.ply
```

**PLY → KSPLAT.** Use GaussianSplats3D's converter (after building the library in step 2):

```bash
cd external/gaussian-splats-3d-web
node util/create-ksplat.js path/to/scene.ply path/to/scene.ksplat
```

Run the script with no arguments to see optional settings such as compression level and alpha threshold. The viewer renders with spherical-harmonics degree 0, so view-dependent color is not used.

---

## Evaluation

The evaluation asked two questions: *Does each control behave predictably?* and *Does the output match a requested style?*

### Control fidelity

Stroke scale, elongation, directionality, abstraction, and density were each swept from 0–100% in 10-point steps. The sweeps covered three scenes (garden, kitchen, bicycle), three fixed viewpoints each, at 1280×720, for 540 conditions in total. An instrumented vertex shader measured 4,096 sampled Gaussians per scene.

![Measured control responses across scenes and viewpoints](evaluation/control-fidelity-plots/control-response-plots.png)

| Control | Measured response |
| --- | --- |
| Stroke scale | Both axes increase to 3×; aspect ratio unchanged (ρ = 1.0) |
| Elongation | Major axis and aspect ratio increase to 3×; minor axis unchanged (ρ = 1.0) |
| Directionality | Mean deviation from horizontal falls from 40.7–55.3° to ≈0° (ρ = −1.0) |
| Abstraction | Axes grow to 1.8×; retained samples fall to 34.9–37.6% |
| Density | On-screen retention rises monotonically from ≈10% to 100% (ρ = 1.0) |

- **Harness:** `viewer/src/control-fidelity.js` (seeded trial plan, shader instrumentation, and ZIP export of results)
- **Raw results:** `evaluation/<scene>-view<n>-merged/` (`trials.csv`, `summary.csv`, `manifest.json`, captured images, and GPU sample data)
- **Plots:** regenerate the figure above from the per-view CSVs:

  ```bash
  pip install pandas matplotlib
  cd evaluation/control-fidelity-plots
  python plot_results.py
  ```

- **Merging density reruns:** `evaluation/merge_density_results.py <original_folder> <density_zip> <output_folder>` merges a density-only rerun ZIP into an existing results folder.

### Specification adherence

Three vision-language models (`gpt-5.6-luna`, Sonnet 5.5, Gemini Flash) compared 12 image pairs against written style descriptions: 6 targets in each of 2 views. In each pair, the two renderings differed only in the control being tested. The judges did not know the parameter values or which image was the target.

<p align="center"><img src="style-adherence.png" alt="34 of 36 judgments selected the intended target: 30/30 for non-density targets and 4/6 for density" width="560"></p>

<table>
  <tr>
    <td align="center"><img src="evaluation/specification-adherence/imgs/01_A.png" width="380"><br><sub>Image A: designated target</sub></td>
    <td align="center"><img src="evaluation/specification-adherence/imgs/01_B.png" width="380"><br><sub>Image B: comparison</sub></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><sub><i>"Large, elongated strokes aligned horizontally."</i> All three judges chose Image A.</sub></td>
  </tr>
</table>

Judges picked the designated target in **34 of 36 judgments (94.4%)**. Palette, stroke scale, abstraction, and directionality were identified every time. Density was the least consistently recognized (4 of 6).

The prompt template, image pairs, and every recorded judgment are in `evaluation/specification-adherence/` (`specification-adherence-script.txt`, `imgs/`, `target-keys.csv`, `specification-adherence-values.json`).

---

## Repository structure

```
controllable-npr-3dgs/
├── viewer/                          # Vite web app
│   ├── src/
│   │   ├── main.js                  # UI, presets, scene loading, control wiring
│   │   ├── control-fidelity.js      # automated control-fidelity harness
│   │   └── style.css
│   └── public/
│       ├── models/                  # sample .ksplat scenes
│       └── convert_checkpoint.py    # .safetensors -> .ply converter
├── external/
│   ├── gaussian-splats-3d-web/      # modified GaussianSplats3D v0.4.7 (renderer + shaders)
│   └── gaussian-splatting/          # git submodule: original Inria 3DGS (not needed to run the viewer)
├── evaluation/
│   ├── <scene>-view<n>-merged/      # control-fidelity results per scene/view
│   ├── control-fidelity-plots/      # per-view CSVs, plotting scripts, figures
│   ├── specification-adherence/     # VLM prompt, image pairs, judgments
│   └── merge_density_results.py
└── requirements.txt                 # Python environment for 3DGS training and analysis
```

The `gaussian-splatting` submodule and the full `requirements.txt` (PyTorch and related packages) are only needed if you want to train your own scenes with the original 3DGS pipeline. If you need the submodule, run `git submodule update --init`.

---

## Limitations

- **Global controls only.** The same parameters apply everywhere in the scene. There is no way to use broad strokes in the background while keeping fine detail on a focal object.
- **No structure awareness.** Marks do not follow object edges, silhouettes, or contours.
- **Screen-space orientation.** Directionality targets the horizontal screen axis and is recalculated for each viewpoint, so it is not an orientation field fixed to the scene.
- **Density cost.** Density reduces the number of Gaussians rasterized, but not the cost of the renderer's depth sort, which runs before selection.

Possible next steps include localized style parameters, contour-aligned strokes guided by segmentation or edge detection, and directionality driven by surface orientation or flow fields.

---

## Acknowledgments

Thanks to Dr. Joe Geigel for advising this project.

- [GaussianSplats3D](https://github.com/mkkellogg/GaussianSplats3D) by Mark Kellogg (MIT License): the base renderer, modified in `external/gaussian-splats-3d-web/`
- [3D Gaussian Splatting for Real-Time Radiance Field Rendering](https://github.com/graphdeco-inria/gaussian-splatting) by Kerbl et al. (Inria): included as a submodule under its own license
- Aquarium photograph in the pipeline figure by J Cruikshank on [Unsplash](https://unsplash.com/photos/_cLSVP7ZsbA)

### Citation

```bibtex
@misc{clark2026artistdirectednpr3dgs,
  author       = {Clark, Katelyn A.},
  title        = {Artist-Directed Non-Photorealistic Rendering for 3D Gaussian Splatting Through a Parameterized Style Space},
  year         = {2026},
  howpublished = {MS Computer Science Capstone Report, Rochester Institute of Technology},
  url          = {https://github.com/kaclark219/controllable-npr-3dgs}
}
```
