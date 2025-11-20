# 多层叠加图表 (Multi-Layer Chart)

## 图表类型
Vega-Lite 多层叠加折线图

## 用途
通过多个图层的叠加，展示同一数据的不同视角，如趋势线、实际数据点、参考线等，提供更丰富的数据洞察。

## 关键特性
- 使用 `transform.fold` 将宽格式数据转换为长格式
- 通过 `layer` 叠加多个标记类型
- 支持 `strokeDash` 等视觉通道区分不同系列
- 可以灵活组合折线、点、文本等标记

## Vega-Lite 代码

```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": "AI技术成本与能力趋势",
  "width": 450,
  "height": 280,
  "data": {
    "values": [
      {"年份": "2023", "成本指数": 100, "能力指数": 60},
      {"年份": "2024", "成本指数": 55, "能力指数": 80},
      {"年份": "2025", "成本指数": 40, "能力指数": 90},
      {"年份": "2026", "成本指数": 30, "能力指数": 95}
    ]
  },
  "transform": [
    {"fold": ["成本指数", "能力指数"], "as": ["指标", "数值"]}
  ],
  "mark": {
    "type": "line",
    "point": true,
    "strokeWidth": 2
  },
  "encoding": {
    "x": {
      "field": "年份",
      "type": "ordinal",
      "title": "年份"
    },
    "y": {
      "field": "数值",
      "type": "quantitative",
      "title": "指数（2023=100）"
    },
    "color": {
      "field": "指标",
      "type": "nominal",
      "scale": {"range": ["#ef4444", "#10b981"]},
      "legend": {"title": "指标类型"}
    },
    "strokeDash": {
      "field": "指标",
      "type": "nominal",
      "scale": {"range": [[5,5], [0]]},
      "legend": null
    },
    "tooltip": [
      {"field": "年份", "type": "ordinal"},
      {"field": "指标", "type": "nominal"},
      {"field": "数值", "type": "quantitative"}
    ]
  }
}
```

## 建议用处
- **对比分析**：展示多个指标在同一时间轴上的变化趋势
- **趋势预测**：用虚线表示预测数据，实线表示历史数据
- **成本效益分析**：同时展示成本下降和效益提升
- **多维度监控**：在一个图表中监控多个关键指标
- **相关性分析**：观察不同指标之间的关联关系

## 使用技巧
- **数据转换**：使用 `fold` 将多列数据转为长格式，便于分组
- **线条样式**：使用 `strokeDash` 区分不同系列（实线、虚线、点线）
- **颜色语义**：使用有意义的颜色（如红色表示成本，绿色表示收益）
- **点标记**：添加 `point: true` 突出数据点
- **图例优化**：对于重复的视觉编码（如颜色+虚线），可隐藏冗余图例

