<div align="center">

# Smart Image Enhancement System

**All-in-one desktop Digital Image Processing workstation built with Python, OpenCV, NumPy, Pillow, and an 8-tab Tkinter GUI featuring spatial filters, 2D FFT frequency filtering, noise simulation, custom multi-step pipelines, and live histogram/CDF analytics.**

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](project.ipynb)
[![OpenCV](https://img.shields.io/badge/OpenCV-cv2-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)](project.ipynb)
[![GUI](https://img.shields.io/badge/Tkinter-8--Tab%20Studio-10b981?style=for-the-badge)](project.ipynb)
[![FFT](https://img.shields.io/badge/Frequency%20Domain-2D%20FFT-38bdf8?style=for-the-badge)](project.ipynb)

[Open Notebook (`project.ipynb`)](project.ipynb)

</div>

---

## Overview

The **Smart Image Enhancement System** (`Complete Image Processing Studio`) provides an interactive visual workbench for spatial-domain, intensity-transformation, frequency-domain, morphological, and noise-removal experiments with side-by-side `ORIGINAL` and `RESULT` previews (`320×320`) plus per-tab side-by-side comparison exports.

### Processing Architecture (`project.ipynb`)

```mermaid
flowchart LR
  Input["Load Image<br/>PNG · JPG · BMP · TIFF"] --> CV["OpenCV BGR / Grayscale"]
  CV --> Mode["8-Tab Processing Engine<br/>Spatial · Point · Edge · Noise · FFT · Pipelines · Custom · Arithmetic"]
  Mode --> Hist["Histogram & CDF Analysis Modal<br/>256-Bin Histograms & Mean/Std/Min/Max"]
  Mode --> Compare["Compare-All Grid Modal<br/>One-Click 'Use This' & Composite Export"]
  Mode --> PIL["NumPy -> PIL Image -> ImageTk -> Tkinter Preview & Save"]
```

---

## Implemented Modules Across All 8 Tabs

| Tab / Tool | Capabilities Implemented |
|---|---|
| **1. Spatial Filters** | Mean (`cv2.blur`), Median (`cv2.medianBlur`), Gaussian (`cv2.GaussianBlur`), Geometric Mean, Harmonic Mean, Min (`cv2.erode`), Max (`cv2.dilate`), Midpoint, Contraharmonic (`Q`), Alpha-Trimmed Mean (`d`), Histogram Equalization, Weighted `[[1,2,1],[2,4,2],[1,2,1]]/16` Smoothing *(plus Adaptive Median slot — see note below)* |
| **2. Point Processing** | Negative (`255 - src`), Binary Threshold (`T=128`), Log Transform (`c`), Power-Law / Gamma (`γ, c`), Bit-Plane Slicing (`0–7`), Gray-Level Slicing (`[100, 200]`), Contrast Stretching |
| **3. Edge Detection & Sharpening** | Sobel Gradient Magnitude (`cv2.Sobel`), Laplacian Kernel `[0,1,0; 1,-4,1; 0,1,0]`, Laplacian Sharpening (`f - ∇²f`) |
| **4. Noise Generator** | 8 noise models: Gaussian (`σ=25`), Salt & Pepper (`p=0.05`), Uniform (`[-30, 30]`), Rayleigh, Exponential, Speckle, Erlang/Gamma, and Periodic Sinusoidal noise — chainable with `"Apply Filter on Noise"` |
| **5. Frequency Domain (2D FFT)** | Ideal, Butterworth (`n=2`), and Gaussian Low-Pass & High-Pass Filters (`D0=30`), Band-Reject & Band-Pass (`W=10`), and Frequency Laplacian (`-4π²D²`) via `np.fft.fft2` / `fftshift` / `ifft2` |
| **6. Preset Multi-Step Pipelines (10)** | `Basic`, `Denoise`, `Sharpen`, `Medical` (CLAHE + sharpening), `Edge Enhance`, `Frequency` (BLPF + GHPF), `Night Vision` (`fastNlMeansDenoising` + CLAHE + Gamma), `Photo Enhance`, `Document` (Otsu + Morphological Close), `ALL-IN-ONE` |
| **7. Custom Pipeline Builder** | Chain up to 33 mapped filter/noise steps with selectable sources (`Previous`, `Original`, `F1..Fn`), reordering (`Up/Down/Remove/Clear`), intermediate `Combine`, and step-by-step output inspection (`view_pipeline_steps`) |
| **8. Image Arithmetic & Slots** | Save snapshots into 4 memory slots (`A`, `B`, `C`, `D`) and compute `Add`, `Subtract`, `Multiply`, `Divide`, `Blend`, `Difference`, `Max`, or `Min` |
| **Analytics & Modes** | Smart Color YCrCb contrast mode (`Grayscale Mode` toggle), 256-bin Histogram + overlaid CDF transfer modal, and stitched Comparison Window export |

> **Implementation Notes:** Inside `project.ipynb`, the `Adaptive Median` button calls `adaptive_median_at_point` (helper not yet defined in the notebook), and `"Prewitt"` appears in the Custom Pipeline UI combobox without a corresponding key in `get_filter_map()`. All other 33 filters, noise generators, FFT transforms, and preset pipelines execute end-to-end.

---

## Repository Structure

```text
Smart-Image-Enhancement-System/
├── project.ipynb    # Full Python implementation (32 cells: core algorithms, 8-tab Tkinter GUI & modals)
└── README.md
```

---

## Getting Started

### Prerequisites
- Python 3.8+ with **Tkinter** support (`tkinter` comes with standard Windows/macOS Python installers; on Debian/Ubuntu install `python3-tk`)
- Jupyter Notebook, JupyterLab, or VS Code Jupyter extension

### Run
```bash
pip install opencv-python numpy pillow notebook
jupyter notebook project.ipynb
```

Execute all cells in order (`Run All`) to launch the **Complete Image Processing Studio** desktop window (`root.mainloop()`).

---

## Author

**Mohamed Emad Fawzy**  
GitHub: [@Mo-3mad](https://github.com/Mo-3mad) · LinkedIn: [moo-emad](https://linkedin.com/in/moo-emad)
