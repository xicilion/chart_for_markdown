# 瀑布图 (Waterfall Chart)

## 图表类型
Vega-Lite 瀑布图

## 用途
展示数值的累计变化过程，通过浮动柱形显示每个阶段的增减情况，适合财务分析、利润分解、库存变化等场景。

## 关键特性
- **累计展示**: 显示从起点到终点的逐步累计
- **正负区分**: 用不同颜色区分增加和减少
- **浮动柱形**: 柱形起点不从零开始
- **中间小计**: 可显示中间累计值

## 代码示例

```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": {
    "text": "月度利润变化瀑布图",
    "fontSize": 16,
    "fontWeight": "bold"
  },
  "data": {
    "values": [
      {"label": "期初余额", "amount": 10000, "type": "start"},
      {"label": "销售收入", "amount": 8000, "type": "increase"},
      {"label": "成本支出", "amount": -4500, "type": "decrease"},
      {"label": "运营费用", "amount": -2000, "type": "decrease"},
      {"label": "营销费用", "amount": -1500, "type": "decrease"},
      {"label": "期末余额", "amount": 10000, "type": "end"}
    ]
  },
  "transform": [
    {"window": [{"op": "sum", "field": "amount", "as": "sum"}]},
    {"window": [{"op": "lead", "field": "label", "as": "lead"}]},
    {
      "calculate": "datum.lead === null ? datum.label : datum.lead",
      "as": "lead"
    },
    {
      "calculate": "datum.type === 'end' ? 0 : datum.sum - datum.amount",
      "as": "previous_sum"
    },
    {
      "calculate": "datum.type === 'end' ? datum.sum : datum.sum",
      "as": "amount_end"
    },
    {
      "calculate": "datum.type === 'start' || datum.type === 'end' ? 0 : datum.amount",
      "as": "calc_amount"
    },
    {
      "calculate": "(datum.type === 'start' || datum.type === 'end' ? datum.sum : datum.calc_amount) > 0 ? '增加' : '减少'",
      "as": "direction"
    }
  ],
  "encoding": {
    "x": {
      "field": "label",
      "type": "ordinal",
      "sort": null,
      "axis": {"title": "项目", "labelAngle": -30}
    }
  },
  "layer": [
    {
      "mark": {"type": "bar", "size": 45},
      "encoding": {
        "y": {
          "field": "previous_sum",
          "type": "quantitative",
          "title": "金额（元）"
        },
        "y2": {"field": "sum"},
        "color": {
          "field": "direction",
          "type": "nominal",
          "scale": {
            "domain": ["增加", "减少"],
            "range": ["#2e7d32", "#c62828"]
          },
          "legend": {"title": "变化方向"}
        }
      }
    },
    {
      "mark": {
        "type": "rule",
        "color": "#999",
        "opacity": 0.5,
        "strokeWidth": 2,
        "xOffset": -22.5,
        "x2Offset": 22.5
      },
      "encoding": {
        "x2": {"field": "lead"},
        "y": {"field": "sum", "type": "quantitative"}
      }
    }
  ],
  "width": 500,
  "height": 300
}
```

## 建议用处
1. **财务分析**: 展示利润、现金流的构成和变化
2. **库存变化**: 显示库存的进出和结余情况
3. **预算分解**: 分析预算的分配和执行情况
4. **成本分析**: 展示总成本的各项组成和变化
5. **销售漏斗**: 显示从潜在客户到成交的转化过程

## 使用技巧
1. **数据准备**: 需要累计计算每个阶段的值
2. **颜色区分**: 绿色表示增加，红色表示减少
3. **连接线**: 使用 rule 标记连接柱形，体现连续性
4. **起止标注**: 明确标注起始值和终值
5. **简化展示**: 控制类别数量，避免过于复杂

## 高级用法
- 添加中间小计节点，展示阶段性累计
- 使用文本标注显示每个阶段的具体数值
- 结合 tooltip 展示详细的计算过程

