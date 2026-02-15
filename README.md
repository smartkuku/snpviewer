# snpviewer

你当前系统的 `Python 3.9 + Tk 8.5` 会在 GUI 初始化时崩溃，所以改为纯网页 UI 方案。

## 功能

- 支持同时加载多个 `.snp/.sNp` 文件
- 支持多条曲线叠加显示
- 支持选择 S 参数（`S11/S21/...`）
- 支持显示模式：`dB / Magnitude / Phase / Real / Imag`
- 支持 Marker：点击曲线自动吸附到最近点并标记
- 支持 Marker 管理：重命名、删除、锁定到曲线/自动跟随
- 支持 Marker 拖动：直接拖拽图中 marker 沿曲线移动
- 支持 Delta Marker：选择 A/B 两个 Marker 自动计算 `Δf`、`Δy`
- 支持缩放：`Zoom In / Zoom Out / 重置缩放`
- 支持鼠标滚轮缩放和左键拖拽平移
- 支持框选缩放：`Shift + 左键拖拽` 或 `右键拖拽`
- 支持双击图表重置缩放
- 支持自动测量：峰值、谷值、-3dB 带宽、SWR 最小值（笛卡尔视图）
- 支持对比模式（Compare）：同一 S 参数多文件差值曲线
- 支持 Smith 图视图（Smith，等比例坐标与标准网格）
- 支持时域近似变换（TDR，基于频域采样近似反变换）
- 支持按文件开关显示、清空文件、清空 Marker

## 启动方式

直接用浏览器打开：

- `/Users/pengqi/Documents/New project/snpviewer.html`

如果你更习惯命令行，也可以在目录里启动一个本地服务后打开：

```bash
cd "/Users/pengqi/Documents/New project"
python3 -m http.server 8000
```

然后访问：

- `http://127.0.0.1:8000/snpviewer.html`

## 说明

- 解析支持 Touchstone 常见 `RI / MA / DB` 三种格式。
- 参数顺序按 Touchstone v1 常见顺序解析：`S11, S21, ..., SN1, S12, ...`。
- 不依赖 `tkinter`，避免了当前系统环境中的 `Tk` 崩溃问题。
