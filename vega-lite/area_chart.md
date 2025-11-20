# 面积图 (Area Chart)

## 图表类型
Vega-Lite 面积图（带折线和标注）

## 用途
展示数值随时间的变化趋势，强调数量的累积效果和波动幅度。

## 关键特性
- 使用 `area` 标记类型填充区域
- 叠加 `line` 标记显示趋势线
- 叠加 `point` 标记突出数据点
- 可添加 `text` 标记作为数据标签
- 支持时间序列数据的自动格式化

## Vega-Lite 代码

```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "description": "月度活跃用户趋势",
  "width": 700,
  "height": 400,
  "data": {
    "values": [
      {"month": "2025-01", "users": 10000},
      {"month": "2025-02", "users": 12000},
      {"month": "2025-03", "users": 15000},
      {"month": "2025-04", "users": 18000},
      {"month": "2025-05", "users": 22000},
      {"month": "2025-06", "users": 27000},
      {"month": "2025-07", "users": 32000},
      {"month": "2025-08", "users": 35000},
      {"month": "2025-09", "users": 38000},
      {"month": "2025-10", "users": 42000},
      {"month": "2025-11", "users": 45000},
      {"month": "2025-12", "users": 50000}
    ]
  },
  "layer": [
    {
      "mark": {
        "type": "area",
        "opacity": 0.3,
        "color": "#4c78a8"
      },
      "encoding": {
        "x": {
          "field": "month",
          "type": "temporal",
          "timeUnit": "yearmonth",
          "axis": {
            "title": "月份",
            "format": "%Y-%m",
            "labelAngle": -45
          }
        },
        "y": {
          "field": "users",
          "type": "quantitative",
          "axis": {
            "title": "活跃用户数"
          }
        }
      }
    },
    {
      "mark": {
        "type": "line",
        "color": "#4c78a8",
        "strokeWidth": 2
      },
      "encoding": {
        "x": {"field": "month", "type": "temporal", "timeUnit": "yearmonth"},
        "y": {"field": "users", "type": "quantitative"}
      }
    },
    {
      "mark": {
        "type": "point",
        "color": "#4c78a8",
        "filled": true,
        "size": 80
      },
      "encoding": {
        "x": {"field": "month", "type": "temporal", "timeUnit": "yearmonth"},
        "y": {"field": "users", "type": "quantitative"},
        "tooltip": [
          {"field": "month", "type": "temporal", "timeUnit": "yearmonth", "title": "月份"},
          {"field": "users", "type": "quantitative", "title": "用户数", "format": ","}
        ]
      }
    },
    {
      "mark": {
        "type": "text",
        "dy": -10,
        "fontSize": 10,
        "color": "#333"
      },
      "encoding": {
        "x": {"field": "month", "type": "temporal", "timeUnit": "yearmonth"},
        "y": {"field": "users", "type": "quantitative"},
        "text": {"field": "users", "type": "quantitative", "format": ".2s"}
      }
    }
  ]
}
```

## 建议用处
- **用户增长**: 展示DAU/MAU随时间的增长趋势
- **销售业绩**: 显示月度/季度销售额变化
- **流量统计**: 网站访问量、PV/UV趋势
- **库存水平**: 仓储物资的出入库变化
- **温度变化**: 气温、湿度等环境数据监测

## 使用技巧
- **多层叠加**: 组合 area + line + point + text 层获得最佳效果
- **透明度设置**: area 的 opacity 建议 0.2-0.4，避免遮挡
- **数据标签**: text 层可选择性显示（如只显示最大/最小值）
- **时间格式化**: 使用 `timeUnit` 和 `format` 控制时间显示
- **趋势线**: 可以添加移动平均线或趋势线辅助分析
