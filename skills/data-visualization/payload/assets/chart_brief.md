# 图表简报（chart_brief）

把下面 JSON 填好，交给生成器 `scripts/generate_chart.py`。

```json
{
  "data": "类别（活动类型）× 数值（参与人数），约 6 类",
  "goal": "compare",
  "scale": "small",
  "language": "zh-CN",
  "fields": ["活动类型", "参与人数", "季度"]
}
```

字段说明：
- `data`：数据字段描述（类别/时序/数值/矩阵），中性示例。
- `goal`：compare（对比）/ trend（趋势）/ share（占比）/ distribution（分布）/ relation（关系）。
- `scale`：small（<1k 行）/ medium / large。
- `language`：zh-CN / zh-TW / en / ja。
- `fields`：可选，列明字段名。

运行：
```
python scripts/generate_chart.py --brief chart_brief.json --all
```
