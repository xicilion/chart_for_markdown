# 折线图 (Line Chart)

## 图表类型
Vega-Lite 折线图（含面积填充）

## 用途
展示数据随时间或顺序的变化趋势，强调连续性和演变过程。

## 关键特性
- 使用 `line` 标记显示趋势线
- 叠加 `area` 标记增强视觉效果
- 叠加 `point` 标记突出数据点
- 可添加 `text` 标记显示数值标签
- 支持时间序列和顺序数据

## Vega-Lite 代码

```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": {
    "text": "用户增长趋势分析",
    "fontSize": 16,
    "fontWeight": "bold"
  },
  "width": 600,
  "height": 350,
  "data": {
    "values": [
      {"time": "Q1", "users": 10000, "revenue": 500000},
      {"time": "Q2", "users": 15000, "revenue": 800000},
      {"time": "Q3", "users": 22000, "revenue": 1200000},
      {"time": "Q4", "users": 30000, "revenue": 1800000}
    ]
  },
  "layer": [
    {
      "mark": {"type": "area", "opacity": 0.3, "color": "#4c78a8"},
      "encoding": {
        "x": {"field": "time", "type": "ordinal", "axis": {"title": "季度", "labelAngle": 0}},
        "y": {"field": "users", "type": "quantitative", "axis": {"title": "用户数", "format": ","}, "scale": {"domain": [0, 600000]}},
        "y2": {"datum": 0}
      }
    },
    {
      "mark": {"type": "line", "point": {"size": 80}, "color": "#4c78a8", "strokeWidth": 3},
      "encoding": {
        "x": {"field": "time", "type": "ordinal"},
        "y": {"field": "users", "type": "quantitative"},
        "tooltip": [
          {"field": "time", "type": "ordinal", "title": "时间"},
          {"field": "users", "type": "quantitative", "title": "用户数", "format": ","},
          {"field": "revenue", "type": "quantitative", "title": "营收", "format": ","}
        ]
      }
    },
    {
      "mark": {"type": "text", "dy": -10, "fontSize": 11, "fontWeight": "bold"},
      "encoding": {
        "x": {"field": "time", "type": "ordinal"},
        "y": {"field": "users", "type": "quantitative"},
        "text": {"field": "users", "type": "quantitative", "format": ".2s"}
      }
    }
  ]
}
```

## 建议用处
- **用户增长分析**: 展示 DAU/MAU 等用户指标的变化
- **销售趋势分析**: 显示月度、季度销售额的走势
- **性能监控**: 监控系统响应时间、吞吐量等指标
- **股价走势**: 展示股票、基金等金融产品的价格变化
- **气温变化**: 显示温度、湿度等环境数据的波动

## 使用技巧
- **时间粒度**: 根据数据量选择合适的时间粒度（日/周/月）
- **Y 轴起点**: 考虑是否从 0 开始，避免误导读者
- **平滑处理**: 数据波动大时可考虑添加移动平均线
- **关键点标注**: 在重要拐点添加标注说明原因
- **多线对比**: 同时显示多条线时，使用不同颜色和样式区分
