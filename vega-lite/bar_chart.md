# 柱状图 (Bar Chart)

## 图表类型
Vega-Lite 柱状图（含双 Y 轴）

## 用途
比较不同类别的数值大小，展示实际值与目标值的对比关系。

## 关键特性
- 使用 `bar` 标记显示柱状数据
- 叠加 `line` 标记显示对比线
- `resolve: {scale: {y: "independent"}}` 实现双 Y 轴独立缩放
- 左右两侧 Y 轴可使用不同颜色标识
- 支持交互式 tooltip

## Vega-Lite 代码

```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": {
    "text": "年度销售数据对比",
    "fontSize": 16,
    "fontWeight": "bold"
  },
  "width": 650,
  "height": 380,
  "data": {
    "values": [
      {"年份": "2020", "销售额": 3000, "目标": 3500},
      {"年份": "2021", "销售额": 4500, "目标": 4200},
      {"年份": "2022", "销售额": 4200, "目标": 5000},
      {"年份": "2023", "销售额": 5800, "目标": 6000},
      {"年份": "2024", "销售额": 7200, "目标": 7000},
      {"年份": "2025", "销售额": 8500, "目标": 9000}
    ]
  },
  "encoding": {
    "x": {
      "field": "年份",
      "type": "ordinal",
      "axis": {"title": "年份", "labelAngle": 0, "labelFontSize": 11}
    }
  },
  "layer": [
    {
      "mark": {"type": "bar", "color": "#4c78a8", "opacity": 0.7},
      "encoding": {
        "y": {
          "field": "销售额",
          "type": "quantitative",
          "axis": {"title": "销售额 (万元)", "titleColor": "#4c78a8", "labelFontSize": 10},
          "scale": {"domain": [0, 9000]}
        },
        "tooltip": [
          {"field": "年份", "type": "ordinal", "title": "年份"},
          {"field": "销售额", "type": "quantitative", "title": "销售额 (万元)", "format": ","},
          {"field": "目标", "type": "quantitative", "title": "目标 (万元)", "format": ","}
        ]
      }
    },
    {
      "mark": {"type": "line", "color": "#f58518", "strokeWidth": 3, "point": {"size": 80, "filled": true, "color": "#f58518"}},
      "encoding": {
        "y": {
          "field": "目标",
          "type": "quantitative",
          "axis": {
            "title": "目标 (万元)",
            "orient": "right",
            "titleColor": "#f58518",
            "labelFontSize": 10
          },
          "scale": {"domain": [0, 36000]}
        },
        "tooltip": [
          {"field": "年份", "type": "ordinal", "title": "年份"},
          {"field": "目标", "type": "quantitative", "title": "目标 (万元)", "format": ","}
        ]
      }
    }
  ],
  "resolve": {"scale": {"y": "independent"}}
}
```

## 建议用处
- **目标达成分析**: 展示实际销售额与目标的对比
- **部门绩效对比**: 比较各部门的业绩完成情况
- **产品销量排名**: 显示各产品的销售排行
- **年度数据对比**: 展示逐年增长趋势与目标差距
- **区域业绩分析**: 对比不同区域的业务表现

## 使用技巧
- **双轴量级**: 两个 Y 轴的数值应有明显差异，否则无需双轴
- **颜色区分**: 使用不同颜色标识左右轴，便于快速识别
- **轴标题位置**: 左轴标题在左侧，右轴标题用 `orient: "right"`
- **柱宽控制**: 类别过多时考虑使用水平柱状图
- **数据排序**: 建议按数值大小排序，便于比较
