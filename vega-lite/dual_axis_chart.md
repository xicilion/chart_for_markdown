# 双轴图 (Dual-Axis Chart)

## 图表类型
Vega-Lite 双 Y 轴组合图

## 用途
在同一图表中展示两个不同量纲或数量级的指标，便于观察两者之间的关联关系。

## 关键特性
- 使用 `layer` 组合多个图层
- `resolve: {scale: {y: "independent"}}` 实现独立 Y 轴
- 左侧 Y 轴通常用面积图/柱状图，右侧用折线图
- 支持不同颜色区分不同指标

## Vega-Lite 代码

```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "description": "销售额与增长率双轴图",
  "width": 700,
  "height": 400,
  "data": {
    "values": [
      {"quarter": "Q1", "revenue": 100, "growth": 12},
      {"quarter": "Q2", "revenue": 135, "growth": 35},
      {"quarter": "Q3", "revenue": 170, "growth": 26},
      {"quarter": "Q4", "revenue": 210, "growth": 24},
      {"quarter": "Q5", "revenue": 250, "growth": 19},
      {"quarter": "Q6", "revenue": 285, "growth": 14},
      {"quarter": "Q7", "revenue": 310, "growth": 9},
      {"quarter": "Q8", "revenue": 330, "growth": 6}
    ]
  },
  "encoding": {
    "x": {
      "field": "quarter",
      "type": "ordinal",
      "axis": {"title": "季度"}
    }
  },
  "layer": [
    {
      "mark": {
        "type": "area",
        "opacity": 0.3,
        "color": "#4c78a8"
      },
      "encoding": {
        "y": {
          "field": "revenue",
          "type": "quantitative",
          "axis": {
            "title": "销售额（万元）",
            "titleColor": "#4c78a8"
          }
        }
      }
    },
    {
      "mark": {
        "type": "line",
        "strokeWidth": 3,
        "color": "#4c78a8"
      },
      "encoding": {
        "y": {
          "field": "revenue",
          "type": "quantitative"
        },
        "tooltip": [
          {"field": "quarter", "type": "ordinal", "title": "季度"},
          {"field": "revenue", "type": "quantitative", "title": "销售额（万元）"}
        ]
      }
    },
    {
      "mark": {
        "type": "line",
        "strokeWidth": 2,
        "color": "#e45756",
        "strokeDash": [5, 5]
      },
      "encoding": {
        "y": {
          "field": "growth",
          "type": "quantitative",
          "axis": {
            "title": "增长率（%）",
            "titleColor": "#e45756",
            "orient": "right"
          }
        }
      }
    },
    {
      "mark": {
        "type": "point",
        "filled": true,
        "size": 100,
        "color": "#e45756"
      },
      "encoding": {
        "y": {
          "field": "growth",
          "type": "quantitative"
        },
        "tooltip": [
          {"field": "quarter", "type": "ordinal", "title": "季度"},
          {"field": "growth", "type": "quantitative", "title": "增长率（%）"}
        ]
      }
    }
  ],
  "resolve": {
    "scale": {
      "y": "independent"
    }
  }
}
```

## 建议用处
- **销售分析**: 销售额（绝对值）vs 增长率（百分比）
- **成本收益**: 成本支出（万元）vs 利润率（%）
- **流量转化**: 访问量（次）vs 转化率（%）
- **库存周转**: 库存量（件）vs 周转率（次/月）
- **经济指标**: GDP（亿元）vs 通胀率（%）

## 使用技巧
- **数量级差异**: 当两个指标相差 10 倍以上时使用双轴图
- **量纲不同**: 绝对值 vs 百分比、金额 vs 比率等场景
- **颜色对应**: 左轴用蓝色系，右轴用红色系，保持视觉一致性
- **轴标题**: 明确标注单位和颜色，避免混淆
- **避免误导**: 双轴图容易误导，确保两个指标确有关联性
