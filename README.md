# SAM2 智能抠图工具

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Pytorch](https://img.shields.io/badge/pytorch-stable-blue)](https://pytorch.org/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

基于Meta最新发布的SAM2（Segment Anything Model 2）模型开发的智能抠图应用。该工具提供简单直观的交互界面，只需点击目标区域即可实现精确的图像分割和背景去除。

## ✨ 功能特点

- 🎯 支持点击交互的智能选区
- 🖼️ 自动导出透明背景的PNG结果
- 🚀 支持GPU加速处理
- 👆 支持多点选择提升精度
- 🔄 批量处理多张图片

## 🛠️ 安装步骤

1. 克隆项目
```bash
git clone https://github.com/your-username/sam2-matting.git
cd sam2-matting
```

2. 安装依赖
```bash
pip install -r requirements.txt
```

3. 下载SAM2模型
```bash
mkdir -p segment-anything-2/checkpoints
# 下载sam2.1_hiera_tiny.pt到checkpoints目录
```

## 📦 项目结构
```
sam2-matting/
├── main.py               # 主程序入口
├── requirements.txt      # 项目依赖
├── output/              # 输出结果目录
└── segment-anything-2/  # SAM2模型目录
    └── checkpoints/     # 模型权重文件
```

## 🚀 使用说明

1. 启动应用
```bash
python main.py
```

2. 打开浏览器访问 `http://127.0.0.1:7860`

3. 操作流程：
   - 上传需要处理的图片
   - 点击图片上要分割的目标位置（可多次点击）
   - 点击"开始分割"按钮
   - 结果自动保存在output目录

## 💻 环境要求

- Python 3.8+
- PyTorch
- CUDA支持（可选，用于GPU加速）
- 8GB+ RAM
- 足够的存储空间

## 📝 依赖列表

```
torch>=2.0.0
opencv-python>=4.8.0
numpy>=1.24.0
Pillow>=10.0.0
gradio>=4.0.0
```

## 🔍 示例
放置处理前后的示例图片

## 📚 参考资源

- [SAM2官方仓库](https://github.com/facebookresearch/sam2)
- [SAM2技术解析](https://mp.weixin.qq.com/s/SB9ZdyIT337a6KK0ndPVuw)

## 📌 注意事项

- 首次运行需要下载模型文件
- GPU版本能显著提升处理速度
- 建议使用较新版本的Python和PyTorch
- 确保有足够的存储空间保存结果

## 📄 开源协议

本项目采用 [MIT](LICENSE) 协议开源。

## 🤝 贡献指南

欢迎提交问题和改进建议！提交PR前请确保：

1. 更新测试用例
2. 更新相关文档
3. 遵循现有代码风格