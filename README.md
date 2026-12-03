# Phi AI - Phigros Chart Difficulty Predictor
# Phi AI - Phigros 谱面难度预测器

A super lightweight pure Python MoE model designed for offline prediction of Phigros custom chart difficulty.
一个纯 Python 手搓的极简 MoE 模型，专为离线预测 Phigros 自制谱面定数而生。

## Features / 核心亮点

- **Extreme Lightweight / 极致轻量**: A dual-expert Mixture of Experts (MoE) architecture hand-coded in pure Python, with only **695 parameters**（0.7k）.
  - 纯 Python 手搓双专家 MoE 架构，仅 **695 个参数**（0.7k）.
- **High Accuracy / 高精度**: Utilizes L2 regularization and high-difficulty weighting, achieving a validation set **MAE of 1.1366**（±0.6 levels）.
  - 引入 L2 正则化与高难度加权，验证集 **MAE 低至 1.1366**（±0.6级）。
- **Pure Offline Single File / 纯离线单文件**: Model weights, Saira font, and jacket artworks are all hard-coded into a single HTML file. No internet required.
  - 模型、字体、曲绘全部打包进单个 HTML 文件，断网也能流畅运行。（字体需要联网）

## Usage / 怎么使用？

1. Download `index_final_v20.html` from this repository.
   - 下载本仓库的 `index_final_v20.html` 文件。
2. Open it with any web browser (PC, tablet, or phone).
   - 双击用浏览器打开（手机、电脑、平板完美适配）。
3. Import a Phi（phira/rpe） chart .json file and get the predicted difficulty instantly.
   - 导入你的 Phi（phira/rpe） 自制谱谱面 .json 文件，一键预测难度。

## Tech Stack / 技术栈
- Core / 核心: Pure Python (No heavy DL frameworks required / 无庞大深度学习框架依赖)
- Frontend / 前端: Native HTML/CSS/JS (Single file / 单文件封装)

## License
MIT License

At last , hope you have fun !
