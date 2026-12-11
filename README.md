# image-to-editable-svg
Convert PNG/JPG images into layered, editable SVGs in Google Colab using a Fast Hybrid Vectoriser (VTracer + EasyOCR) or an AI Vectoriser (Unlimited-SVG).
# Image to Editable SVG (AI + Hybrid Vectoriser)

Convert raster images (PNG/JPG) into layered, editable SVGs directly in Google Colab—featuring both a **Fast Hybrid Vectoriser** (vector shapes + editable `<text>`) and an **AI Vectoriser** (`Unlimited-SVG`).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/image-to-editable-svg/blob/main/vectoriser.ipynb)


## Included Tools (`vectoriser.ipynb`)

### 1. Hybrid (Non-AI) Vectoriser (~8 seconds, CPU or GPU)
* **Best for:** UI screenshots, maps, diagrams, documents, and multi-color graphics with text.
* **Crisp Graphics (`2× VTracer`):** Upscales 2× before tracing so small icons, borders, and shapes stay sharp without AI hallucinations.
* **Editable Text (`EasyOCR`):** Detects text, masks it cleanly out of the background before tracing, and injects naturally proportioned, color-matched `<text>` elements into `<g id="editable-text">`.
* **Interactive Controls:** `EXTRACT_TEXT`, `UPSCALE_ICONS`, `FONT_SCALE`, `TEXT_CONFIDENCE`, `COLOR_PRECISION`, and `FILTER_SPECKLE`.

### 2. AI Vectoriser (~3–4 minutes, T4 GPU required)
* **Best for:** Clean logos, flat illustrations, icons, and geometric artwork on light backgrounds.
* **Powered by `Unlimited-SVG` (CUDA GGUF):** Reconstructs artwork into clean geometric `<path>` elements using a precompiled `llama.cpp` CUDA backend.
* **Interactive Controls:** `INPUT_SIZE` (`1024` / `2048`), `TEMPERATURE`, and `MAX_TOKENS`, with automatic aspect-ratio `viewBox` cropping.

## How to Use
1. Click the **Open In Colab** badge above to open your own runnable copy of `vectoriser.ipynb`.
2. Pick a cell:
   * For **Hybrid (Non-AI)**, you can run immediately on a standard CPU runtime.
   * For **AI Vectoriser**, switch to **Runtime > Change runtime type > T4 GPU** first.
3. Adjust the form sliders if needed, press **Play**, and upload your PNG or JPG when prompted—your `<filename>_result.svg` will download automatically.
