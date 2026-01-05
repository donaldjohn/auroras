# Interactive WebGL Aurora (流动极光交互特效)

这是一个使用 HTML5 Canvas 和 WebGL 原生着色器实现的高拟真流动极光特效。该特效经过多次迭代优化，旨在还原真实极光的帘幕状波动、丝状纹理以及绚丽的色彩演变。

## 特性

- **高度拟真**：模拟真实极光的垂直帘幕结构（Vertical Curtains）和丝状纹理（Streaks）。
- **色彩模型**：基于物理发光规律的青绿至紫红垂直渐变。
- **有机流动**：结合领域扭曲（Domain Warping）和多层 FBM 噪声，实现自然无规则的波动路径。
- **极致平滑**：通过高频抖动（Dithering）消除色彩断层（Banding），确保背景过渡极度柔和。
- **鼠标交互**：极光会随鼠标移动产生自然的物理推开/吸引反馈。
- **高性能**：全部计算在 GPU 上运行，支持全屏平滑 60fps。

## 版本演进记录

在 `aurora_versions/` 目录下保存了该项目的演进过程：

1. `v1_initial_smoke.html`: 初步实现的烟雾流体版。
2. `v2_starry_smoke.html`: 加入星空背景的烟雾版。
3. `v4_fluid_fog.html`: 增强领域扭曲的流体彩云版。
4. `v5_top_left_silk.html`: 丝绸拉丝质感的动感版本。
5. `v6_before_smoothing.html`: 引入帘幕结构但尚未完全消除边界的版本。
6. `v6_final_realistic.html`: 目前的稳定写实版（即根目录下的 `aurora.html`）。

## 使用方法

1. 直接在任何现代浏览器中打开 `aurora.html`。
2. 或者在本地通过静态服务器运行：
   ```bash
   # Python 3
   python3 -m http.server 8000
   ```
   然后访问 `http://localhost:8000/aurora.html`。

## 许可证

MIT License
