---
name: data-visualization
display_name: "图表工坊"
display_name_en: "Chart Studio"
description: "把数据自动匹配到最合适的图表类型，并产出可运行代码骨架（matplotlib / Plotly / ECharts）。支持四语与多版本方案，覆盖图表选型、坐标轴、配色、标注与可读性评审，适用于把「看不懂的数字」变成「一眼就懂的图」。"
description_zh: "把数据自动匹配到最合适的图表类型，并产出可运行代码骨架（matplotlib / Plotly / ECharts）。支持四语与多版本方案，覆盖图表选型、坐标轴、配色、标注与可读性评审，适用于把“看不懂的数字”变成“一眼就懂的图”的场景。"
description_en: "Turns raw data into the best-fit chart type and emits runnable code skeletons (matplotlib / Plotly / ECharts). Four-language, multi-version plans covering chart selection, axes, palette, annotations and a readability review. For turning unreadable numbers into instantly clear visuals."
category: data
version: 1.0.0
author: 汪老师
---

# 图表工坊（data-visualization）

把用户给的数据字段与目标，自动匹配到最合适的图表类型，并产出可运行的代码骨架与图表规范。本 Skill 只产出「方案 + 代码骨架」，不直接执行绘图库——运行骨架需要用户侧安装对应运行时（已在代码中标注）。

## 六步工作流
1. **收简报**：读 `assets/chart_brief.md`，拿到数据字段、目标（对比/趋势/占比/分布/关系）、语言、数量级。
2. **选图**：依据数据形状（连续/类别/时序/占比）与目标，从 bar / line / pie / scatter / histogram / heatmap 中选型，给出「为什么选它」。
3. **定规范**：坐标轴、标题、图例、配色（无障碍友好）、标注（数据标签/参考线）。
4. **出三版**：minimal（快速出图）/ standard（带标注规范）/ rich（交互+多子图）。
5. **五维评审**：图表匹配 25 + 清晰度 25 + 数据准确 20 + 美观 15 + 标注 15，自动推荐最优版本。
6. **出代码骨架**：按语言选 matplotlib / Plotly（Python）或 ECharts（JS），英文注释，中性示例数据。

## 核心交付
- 图表选型理由 + 三版方案（中文脚手架按语言切换）
- 代码骨架（runnable，标注所需运行时）
- 五维评分与推荐版本

## 合规底线
- 不伪造数据；示例用占位/中性数据，真实数据由用户提供。
- 配色避免红绿对比（色盲友好），标注单位与来源。
- 不替用户做未授权的数据呈现（如敏感 PII 可视化需授权）。
- 代码骨架仅作模板，运行结果与数据质量由用户负责。
