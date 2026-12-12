# SAM2 Matting App ✂️

**English | [简体中文](README.zh-CN.md)**

> Click-to-segment image matting built on Meta's **SAM2 (Segment Anything Model 2)**. Upload an image, click the object you want, and get a cut-out with a transparent background, saved as PNG.

## Features

- 👆 **Point prompts**: click once or several times on the object; more clicks give a more precise mask
- 🖼️ **Transparent PNG output**: the mask becomes the alpha channel, saved automatically to `output/`
- ↩️ **Undo clicks**: clear all points and pick again
- 🚀 **GPU acceleration**: uses CUDA when available, otherwise runs on CPU
- 🪶 **Lightweight model**: uses the `sam2.1_hiera_tiny` checkpoint by default

## Examples

Results from `output/` (transparent background):

| | | |
|---|---|---|
| ![](output/segment_result_20241028_010103.png) | ![](output/segment_result_20241028_010123.png) | ![](output/segment_result_20241028_011124.png) |

## Quick start

Requirements: Python 3.10+, PyTorch 2.4 (a CUDA GPU is recommended).

```bash
git clone https://github.com/Alwoytace/sam2-matting-app.git
cd sam2-matting-app

pip install -r requirements.txt
pip install -e ./segment-anything-2   # installs SAM2 and its dependencies

# download the SAM2.1 tiny checkpoint
cd segment-anything-2/checkpoints
wget https://dl.fbaipublicfiles.com/segment_anything_2/092824/sam2.1_hiera_tiny.pt
cd ../..
```

(Or run `bash download_ckpts.sh` inside `checkpoints/` to download all SAM2.1 checkpoints.)

```bash
python main.py
```

Then open `http://127.0.0.1:7860`. The app also creates a temporary public Gradio link (`share=True`); set `share=False` in `main.py` to turn it off.

## How to use

1. Upload an image.
2. Click on the object you want to cut out (you can click several points). Clicked points are shown in green on the right.
3. Clicked the wrong place? Press **清除点击** (Clear clicks).
4. Press **开始分割** (Segment). The cut-out appears on the right and is saved to `output/segment_result_<time>.png`.

## Project structure

```
├── main.py                 # Gradio app: point prompts → SAM2 → transparent PNG
├── requirements.txt
├── output/                 # saved results
└── segment-anything-2/     # SAM2 source code (Meta, Apache-2.0)
    └── checkpoints/        # model weights (downloaded separately)
```

## References

- [SAM2 official repository](https://github.com/facebookresearch/sam2)

## License

The app code (`main.py`) is released under the [MIT](LICENSE) licence. The bundled `segment-anything-2/` directory is Meta's SAM2 and keeps its own [Apache-2.0 licence](segment-anything-2/LICENSE).
