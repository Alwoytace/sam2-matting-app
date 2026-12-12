# 基于 SAM2 的抠图应用 ✂️

**[English](README.md) | 简体中文**

> 基于 Meta **SAM2（Segment Anything Model 2）** 的点击式智能抠图。上传图片，点一下想要的物体，就能得到透明背景的抠图结果，并自动保存为 PNG。

## 功能

- 👆 **点击选取**：在目标上点一次或多次，点得越多分割越精确
- 🖼️ **透明背景 PNG**：分割掩码作为 alpha 通道，结果自动保存到 `output/`
- ↩️ **撤销点击**：点错了可以清除所有点重新选
- 🚀 **GPU 加速**：有 CUDA 时自动使用 GPU，否则用 CPU 运行
- 🪶 **轻量模型**：默认使用 `sam2.1_hiera_tiny` 权重

## 效果示例

`output/` 中的结果（透明背景）：

| | | |
|---|---|---|
| ![](output/segment_result_20241028_010103.png) | ![](output/segment_result_20241028_010123.png) | ![](output/segment_result_20241028_011124.png) |

## 快速开始

环境要求：Python 3.10+、PyTorch 2.4（推荐使用 CUDA GPU）。

```bash
git clone https://github.com/Alwoytace/sam2-matting-app.git
cd sam2-matting-app

pip install -r requirements.txt
pip install -e ./segment-anything-2   # 安装 SAM2 及其依赖

# 下载 SAM2.1 tiny 权重
cd segment-anything-2/checkpoints
wget https://dl.fbaipublicfiles.com/segment_anything_2/092824/sam2.1_hiera_tiny.pt
cd ../..
```

（也可以在 `checkpoints/` 目录下运行 `bash download_ckpts.sh`，下载全部 SAM2.1 权重。）

```bash
python main.py
```

然后打开 `http://127.0.0.1:7860`。程序还会生成一个 Gradio 临时公网链接（`share=True`），不需要的话把 `main.py` 里改成 `share=False`。

## 使用方法

1. 上传图片。
2. 在要抠出的物体上点击（可以点多处），右侧会用绿点标出点击位置。
3. 点错了就按 **清除点击**。
4. 按 **开始分割**，右侧显示抠图结果，同时保存为 `output/segment_result_<时间>.png`。

## 项目结构

```
├── main.py                 # Gradio 应用：点击提示 → SAM2 → 透明 PNG
├── requirements.txt
├── output/                 # 保存的结果
└── segment-anything-2/     # SAM2 源码（Meta，Apache-2.0）
    └── checkpoints/        # 模型权重（需单独下载）
```

## 参考资料

- [SAM2 官方仓库](https://github.com/facebookresearch/sam2)
- [SAM2 技术解析（微信公众号）](https://mp.weixin.qq.com/s/SB9ZdyIT337a6KK0ndPVuw)

## 许可证

应用代码（`main.py`）采用 [MIT](LICENSE) 许可证。附带的 `segment-anything-2/` 目录是 Meta 的 SAM2，沿用其自身的 [Apache-2.0 许可证](segment-anything-2/LICENSE)。
