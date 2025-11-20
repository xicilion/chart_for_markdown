# 单列金字塔图 (Single Pyramid Chart)

## 图表类型
Vega - Single Pyramid Chart

## 使用场景
展示层级结构、优先级排序、需求层次等单向递进关系，通过金字塔形状直观表达从顶部到底部的递减或递增趋势，适合需求分析、能力模型、组织层级等场景。

## 主要特色
- 单列金字塔形状，视觉层次清晰
- 中心对齐布局，左右对称美观
- 支持颜色分层，增强视觉区分
- 可叠加文本标签展示详细信息

## 代码示例

### 示例: 用户需求层次金字塔

```vega
{
  "$schema": "https://vega.github.io/schema/vega/v6.json",
  "description": "用户需求层次金字塔",
  "width": 600,
  "height": 300,
  "padding": 5,

  "data": [
    {
      "name": "table",
      "values": [
        {"level": "L5 自我实现", "description": "品牌影响力 · 行业地位", "users": 10000, "order": 1, "color": "#8b5cf6"},
        {"level": "L4 尊重需求", "description": "官方认证 · 成功案例", "users": 25000, "order": 2, "color": "#3b82f6"},
        {"level": "L3 社交需求", "description": "服务商对接 · 商机促成", "users": 50000, "order": 3, "color": "#10b981"},
        {"level": "L2 安全需求", "description": "政策合规 · 风险规避", "users": 80000, "order": 4, "color": "#f59e0b"},
        {"level": "L1 基础需求", "description": "信息获取 · 低成本获客", "users": 100000, "order": 5, "color": "#ef4444"}
      ],
      "transform": [
        {
          "type": "formula",
          "expr": "datum.users / 2",
          "as": "halfUsers"
        }
      ]
    }
  ],

  "scales": [
    {
      "name": "y",
      "type": "band",
      "domain": {"data": "table", "field": "level", "sort": {"field": "order"}},
      "range": "height",
      "padding": 0.15
    },
    {
      "name": "x",
      "type": "linear",
      "domain": {"data": "table", "field": "users"},
      "range": "width",
      "nice": true,
      "zero": true
    },
    {
      "name": "color",
      "type": "ordinal",
      "domain": {"data": "table", "field": "level", "sort": {"field": "order"}},
      "range": {"data": "table", "field": "color"}
    }
  ],

  "axes": [
    {
      "orient": "bottom",
      "scale": "x",
      "title": "用户规模",
      "format": ",.0f"
    },
    {
      "orient": "left",
      "scale": "y",
      "title": null,
      "labelFontSize": 12,
      "labelFontWeight": "bold"
    }
  ],

  "marks": [
    {
      "type": "rect",
      "from": {"data": "table"},
      "encode": {
        "enter": {
          "y": {"scale": "y", "field": "level"},
          "height": {"scale": "y", "band": 0.7},
          "fill": {"scale": "color", "field": "level"},
          "fillOpacity": {"value": 0.9}
        },
        "update": {
          "x": {"signal": "width / 2 - scale('x', datum.halfUsers)"},
          "x2": {"signal": "width / 2 + scale('x', datum.halfUsers)"}
        }
      }
    },
    {
      "type": "text",
      "from": {"data": "table"},
      "encode": {
        "enter": {
          "x": {"signal": "width / 2"},
          "y": {"scale": "y", "field": "level", "band": 0.35},
          "text": {"field": "description"},
          "align": {"value": "center"},
          "baseline": {"value": "middle"},
          "fill": {"value": "white"},
          "fontSize": {"value": 11}
        }
      }
    }
  ]
}
```

### 示例: 员工职级分布

```vega
{
  "$schema": "https://vega.github.io/schema/vega/v6.json",
  "description": "企业员工职级分布",
  "width": 500,
  "height": 350,
  "padding": 5,

  "data": [
    {
      "name": "table",
      "values": [
        {"level": "C级高管", "count": 5, "order": 1},
        {"level": "VP/总监", "count": 15, "order": 2},
        {"level": "高级经理", "count": 45, "order": 3},
        {"level": "经理", "count": 120, "order": 4},
        {"level": "主管", "count": 280, "order": 5},
        {"level": "员工", "count": 1200, "order": 6}
      ],
      "transform": [
        {
          "type": "formula",
          "expr": "datum.count / 2",
          "as": "halfCount"
        }
      ]
    }
  ],

  "scales": [
    {
      "name": "y",
      "type": "band",
      "domain": {"data": "table", "field": "level", "sort": {"field": "order"}},
      "range": "height",
      "padding": 0.1
    },
    {
      "name": "x",
      "type": "linear",
      "domain": {"data": "table", "field": "count"},
      "range": "width",
      "nice": true,
      "zero": true
    },
    {
      "name": "color",
      "type": "linear",
      "domain": {"data": "table", "field": "order"},
      "range": {"scheme": "blues"},
      "reverse": true
    }
  ],

  "axes": [
    {
      "orient": "bottom",
      "scale": "x",
      "title": "人数",
      "format": ",.0f"
    },
    {
      "orient": "left",
      "scale": "y",
      "title": null,
      "labelFontSize": 11
    }
  ],

  "marks": [
    {
      "type": "rect",
      "from": {"data": "table"},
      "encode": {
        "enter": {
          "y": {"scale": "y", "field": "level"},
          "height": {"scale": "y", "band": 1},
          "fill": {"scale": "color", "field": "order"}
        },
        "update": {
          "x": {"signal": "width / 2 - scale('x', datum.halfCount)"},
          "x2": {"signal": "width / 2 + scale('x', datum.halfCount)"}
        }
      }
    },
    {
      "type": "text",
      "from": {"data": "table"},
      "encode": {
        "enter": {
          "y": {"scale": "y", "field": "level", "band": 0.5},
          "text": {"field": "count", "format": ","},
          "align": {"value": "left"},
          "baseline": {"value": "middle"},
          "fill": {"value": "white"},
          "fontSize": {"value": 10},
          "fontWeight": {"value": "bold"}
        },
        "update": {
          "x": {"signal": "width / 2 + 5"}
        }
      }
    }
  ]
}
```

## 建议用处
- **需求层次**: 展示用户需求从基础到高级的金字塔模型
- **组织结构**: 显示企业职级或部门的人员分布
- **市场分层**: 展示从高端到大众的市场规模
- **能力模型**: 展示技能从入门到专家的发展路径
- **优先级排序**: 可视化任务或功能的重要性层级

## 使用技巧
- 使用 `stack: "center"` 实现金字塔的中心对齐，左右对称
- 通过 `order` 字段控制层级从上到下的排序
- 使用渐变色（如 blues）或不同色系增强层次感
- `cornerRadius` 使柱形圆角，视觉更柔和
- 可用 layer 叠加文本展示数值或描述信息
- 适合 4-8 个层级，过多会显得拥挤
- 顶部数值最小，底部数值最大，形成倒三角视觉效果
- `height: {"band": 0.7}` 控制条形高度占比，留出间距
