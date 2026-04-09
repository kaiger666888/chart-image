# Chart Image Generator

基于 Vega-Lite 的图表图片生成工具，专为无头服务器环境设计。

## ✨ 特性

- **无需原生编译** — 使用 Sharp 预编译二进制，不像 `canvas` 需要构建工具
- **无需浏览器** — 纯 Node.js 实现，不需要 Puppeteer/Chrome
- **轻量级** — 总依赖约 15MB，远小于 Puppeteer 方案的 400MB+
- **快速冷启动** — 无浏览器启动延迟，500ms 内生成图表
- **离线可用** — 无外部 API 调用

## 📊 支持的图表类型

| 类型 | 说明 |
|------|------|
| `line` | 折线图（默认） |
| `bar` | 柱状图 |
| `area` | 面积图 |
| `point` | 散点图 |
| `pie` | 饼图 |
| `donut` | 环形图 |
| `candlestick` | K 线图（OHLC） |
| `heatmap` | 热力图 |

### 高级功能

- 多系列折线图（`--series-field`）
- 堆叠柱状图（`--stacked`）
- 双 Y 轴（价格 + 成交量）
- 迷你趋势线（`--sparkline`）
- 暗色主题（`--dark`）
- 时间轴注解（`--annotations`）
- 变化率标注（`--show-change`）

## 🚀 快速开始

### 安装依赖

```bash
cd scripts && npm install
```

### 基本用法

```bash
node scripts/chart.mjs \
  --type line \
  --data '[{"x":"10:00","y":25},{"x":"10:30","y":27}]' \
  --title "价格走势" \
  --output chart.png
```

### 管道输入

```bash
echo '[{"x":"A","y":1},{"x":"B","y":2}]' | node scripts/chart.mjs --output out.png
```

### 自定义 Vega-Lite 规范

```bash
node scripts/chart.mjs --spec my-spec.json --output custom.png
```

## 📁 目录结构

```
chart-image/
├── SKILL.md          # 技能定义（Agent 指令源）
├── README.md         # 本文件
├── CHANGELOG.md      # 版本变更记录
├── scripts/
│   ├── chart.mjs     # 主脚本（图表生成引擎）
│   └── package.json  # Node.js 依赖
```

## 🔧 系统要求

- Node.js 18+
- 支持 Sharp 预编译二进制的平台（Linux x64、macOS、Windows）

## 📄 License

MIT
