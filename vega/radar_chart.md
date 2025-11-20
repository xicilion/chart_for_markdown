# 雷达图 (Radar Chart)

## 图表类型
Vega - Radar Chart

## 使用场景
多维度对比分析，在一个图表中同时展示多个指标的表现，适合产品对比、能力评估、绩效考核等场景。

## 主要特色
- 使用极坐标系统，直观展示多个维度
- 支持多组数据对比（不同产品、不同时间段）
- 自动生成径向网格线和轴标签
- 填充半透明区域便于对比

## 代码示例

### 示例 1: 产品能力对比

```vega
{
  "$schema": "https://vega.github.io/schema/vega/v6.json",
  "description": "产品能力雷达图对比",
  "width": 400,
  "height": 400,
  "padding": 40,
  "autosize": {"type": "none", "contains": "padding"},

  "signals": [
    {"name": "radius", "update": "width / 2"}
  ],

  "data": [
    {
      "name": "table",
      "values": [
        {"维度": "性能", "分数": 85, "产品": "产品A"},
        {"维度": "易用性", "分数": 72, "产品": "产品A"},
        {"维度": "稳定性", "分数": 90, "产品": "产品A"},
        {"维度": "扩展性", "分数": 65, "产品": "产品A"},
        {"维度": "安全性", "分数": 88, "产品": "产品A"},
        {"维度": "成本", "分数": 60, "产品": "产品A"},
        
        {"维度": "性能", "分数": 70, "产品": "产品B"},
        {"维度": "易用性", "分数": 88, "产品": "产品B"},
        {"维度": "稳定性", "分数": 75, "产品": "产品B"},
        {"维度": "扩展性", "分数": 82, "产品": "产品B"},
        {"维度": "安全性", "分数": 68, "产品": "产品B"},
        {"维度": "成本", "分数": 85, "产品": "产品B"}
      ]
    },
    {
      "name": "keys",
      "source": "table",
      "transform": [
        {"type": "aggregate", "groupby": ["维度"]}
      ]
    }
  ],

  "scales": [
    {
      "name": "angular",
      "type": "point",
      "range": {"signal": "[-PI, PI]"},
      "padding": 0.5,
      "domain": {"data": "table", "field": "维度"}
    },
    {
      "name": "radial",
      "type": "linear",
      "range": {"signal": "[0, radius]"},
      "zero": true,
      "nice": false,
      "domain": [0, 100],
      "domainMin": 0
    },
    {
      "name": "color",
      "type": "ordinal",
      "domain": {"data": "table", "field": "产品"},
      "range": ["#3b82f6", "#f59e0b"]
    }
  ],

  "encode": {
    "enter": {
      "x": {"signal": "radius"},
      "y": {"signal": "radius"}
    }
  },

  "marks": [
    {
      "type": "group",
      "name": "categories",
      "zindex": 1,
      "from": {
        "facet": {"data": "table", "name": "facet", "groupby": ["产品"]}
      },
      "marks": [
        {
          "type": "line",
          "name": "category-line",
          "from": {"data": "facet"},
          "encode": {
            "enter": {
              "interpolate": {"value": "linear-closed"},
              "x": {"signal": "scale('radial', datum.分数) * cos(scale('angular', datum.维度))"},
              "y": {"signal": "scale('radial', datum.分数) * sin(scale('angular', datum.维度))"},
              "stroke": {"scale": "color", "field": "产品"},
              "strokeWidth": {"value": 2},
              "fill": {"scale": "color", "field": "产品"},
              "fillOpacity": {"value": 0.1}
            }
          }
        },
        {
          "type": "symbol",
          "name": "category-point",
          "from": {"data": "facet"},
          "encode": {
            "enter": {
              "x": {"signal": "scale('radial', datum.分数) * cos(scale('angular', datum.维度))"},
              "y": {"signal": "scale('radial', datum.分数) * sin(scale('angular', datum.维度))"},
              "fill": {"scale": "color", "field": "产品"},
              "size": {"value": 50}
            }
          }
        }
      ]
    },
    {
      "type": "rule",
      "name": "radial-grid",
      "from": {"data": "keys"},
      "zindex": 0,
      "encode": {
        "enter": {
          "x": {"value": 0},
          "y": {"value": 0},
          "x2": {"signal": "radius * cos(scale('angular', datum.维度))"},
          "y2": {"signal": "radius * sin(scale('angular', datum.维度))"},
          "stroke": {"value": "lightgray"},
          "strokeWidth": {"value": 1}
        }
      }
    },
    {
      "type": "text",
      "name": "key-label",
      "from": {"data": "keys"},
      "zindex": 1,
      "encode": {
        "enter": {
          "x": {"signal": "(radius + 15) * cos(scale('angular', datum.维度))"},
          "y": {"signal": "(radius + 15) * sin(scale('angular', datum.维度))"},
          "text": {"field": "维度"},
          "align": [
            {"test": "abs(scale('angular', datum.维度)) > PI / 2", "value": "right"},
            {"value": "left"}
          ],
          "baseline": [
            {"test": "scale('angular', datum.维度) > 0", "value": "top"},
            {"test": "scale('angular', datum.维度) == 0", "value": "middle"},
            {"value": "bottom"}
          ],
          "fill": {"value": "black"},
          "fontWeight": {"value": "bold"}
        }
      }
    },
    {
      "type": "line",
      "name": "outer-line",
      "from": {"data": "radial-grid"},
      "encode": {
        "enter": {
          "interpolate": {"value": "linear-closed"},
          "x": {"field": "x2"},
          "y": {"field": "y2"},
          "stroke": {"value": "lightgray"},
          "strokeWidth": {"value": 1}
        }
      }
    }
  ]
}
```

## 建议用处
- **产品对比**: 多个产品在不同维度上的能力对比
- **绩效评估**: 员工或团队在多个考核指标上的表现
- **技能评估**: 候选人在不同技能领域的能力分布
- **竞争分析**: 不同竞争对手在市场各维度的表现
- **项目健康度**: 项目在进度、质量、成本等维度的状态

## 使用技巧
- 维度数量建议 5-8 个，太少不明显，太多会拥挤
- 数据范围统一标准化（如 0-100），便于对比
- 使用半透明填充区域，避免遮挡
- 颜色不宜超过 3-4 组，过多难以区分
- 维度标签自动调整位置，避免与图表重叠
