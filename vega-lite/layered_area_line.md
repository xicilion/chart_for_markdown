# 分层面积折线图 (Layered Area and Line Chart)

## 图表类型
Vega-Lite 面积图 + 折线图 + 点标记组合

## 用途
通过多个图层的组合，在一个图表中展示数据的填充区域、趋势线和关键数据点，提供丰富的视觉信息。

## 关键特性
- 使用 `layer` 数组组合多种标记类型
- 底层使用 `area` 标记增强视觉效果
- 中层使用 `line` 标记显示趋势
- 顶层使用 `point` 标记突出数据点
- 可选添加 `text` 标记显示数值

## Vega-Lite 代码

```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": "用户留存曲线",
  "width": 500,
  "height": 300,
  "data": {
    "values": [
      {"天数": 1, "留存率": 100},
      {"天数": 7, "留存率": 65},
      {"天数": 14, "留存率": 48},
      {"天数": 30, "留存率": 35},
      {"天数": 60, "留存率": 28},
      {"天数": 90, "留存率": 25}
    ]
  },
  "layer": [
    {
      "mark": {
        "type": "area",
        "opacity": 0.2,
        "color": "#3b82f6"
      },
      "encoding": {
        "x": {
          "field": "天数",
          "type": "quantitative",
          "title": "注册后天数"
        },
        "y": {
          "field": "留存率",
          "type": "quantitative",
          "title": "留存率（%）",
          "scale": {"domain": [0, 100]}
        }
      }
    },
    {
      "mark": {
        "type": "line",
        "color": "#3b82f6",
        "strokeWidth": 2
      },
      "encoding": {
        "x": {"field": "天数", "type": "quantitative"},
        "y": {"field": "留存率", "type": "quantitative"}
      }
    },
    {
      "mark": {
        "type": "point",
        "filled": true,
        "size": 100,
        "color": "#3b82f6"
      },
      "encoding": {
        "x": {"field": "天数", "type": "quantitative"},
        "y": {"field": "留存率", "type": "quantitative"},
        "tooltip": [
          {"field": "天数", "type": "quantitative"},
          {"field": "留存率", "type": "quantitative", "format": ".1f"}
        ]
      }
    }
  ]
}
```

## 建议用处
- **留存分析**：展示用户留存率随时间的衰减趋势
- **转化漏斗**：展示各阶段的转化率变化
- **增长曲线**：展示用户、营收等指标的增长趋势
- **性能监控**：展示系统性能指标的变化
- **健康指标**：展示健康数据的变化趋势

## 使用技巧
- **图层顺序**：从下到上依次为 area → line → point，确保点标记在最上层
- **透明度控制**：area 使用低透明度（0.2-0.3），避免遮挡下层内容
- **颜色一致性**：所有图层使用相同颜色系，保持视觉统一
- **点标记大小**：适中的点标记（size: 80-120）便于识别但不过于突兀
- **Y轴起点**：留存率、百分比等从0开始，避免视觉误导

