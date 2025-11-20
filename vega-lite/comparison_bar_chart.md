# 双向对比柱状图 (Comparison Bar Chart)

## 图表类型
Vega-Lite 双向对比柱状图（镜像柱状图）

## 用途
通过左右镜像的柱状图形式，直观对比两种方案、新旧模式或不同产品在多个维度上的差异，特别适合"优劣对比"、"前后对比"等场景。

## 关键特性
- **镜像布局**：使用 `hconcat` 水平组合两个图表，左侧反向（`reverse: true`）
- **视觉对称**：通过中间标签区域连接两侧，形成完美对称
- **直观对比**：同一维度的两个数值在同一水平线上，便于快速比较
- **颜色语义化**：使用对比色（如红绿）强化优劣差异

## 代码示例

```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": {
    "text": "传统方案 vs 创新方案能力对比",
    "fontSize": 16,
    "fontWeight": "bold",
    "anchor": "middle"
  },
  "data": {
    "values": [
      {"维度": "处理效率", "传统方案": 45, "创新方案": 92},
      {"维度": "成本控制", "传统方案": 38, "创新方案": 88},
      {"维度": "安全性", "传统方案": 52, "创新方案": 95},
      {"维度": "可靠性", "传统方案": 48, "创新方案": 90},
      {"维度": "扩展性", "传统方案": 35, "创新方案": 85},
      {"维度": "易用性", "传统方案": 55, "创新方案": 78}
    ]
  },
  "spacing": 0,
  "hconcat": [
    {
      "title": "传统方案",
      "mark": "bar",
      "encoding": {
        "y": {"field": "维度", "type": "nominal", "axis": null},
        "x": {
          "field": "传统方案",
          "type": "quantitative",
          "title": "能力得分",
          "scale": {"domain": [0, 100], "reverse": true},
          "axis": {"orient": "top"}
        },
        "color": {"value": "#ef5350"},
        "tooltip": [
          {"field": "维度", "type": "nominal"},
          {"field": "传统方案", "type": "quantitative", "title": "得分"}
        ]
      },
      "width": 200
    },
    {
      "width": 20,
      "view": {"stroke": null},
      "mark": {"type": "text", "align": "center"},
      "encoding": {
        "y": {"field": "维度", "type": "nominal", "axis": null},
        "text": {"field": "维度", "type": "nominal"}
      }
    },
    {
      "title": "创新方案",
      "mark": "bar",
      "encoding": {
        "y": {
          "field": "维度", 
          "type": "nominal", 
          "axis": null,
          "sort": null
        },
        "x": {
          "field": "创新方案",
          "type": "quantitative",
          "title": "能力得分",
          "scale": {"domain": [0, 100]},
          "axis": {"orient": "top"}
        },
        "color": {"value": "#66bb6a"},
        "tooltip": [
          {"field": "维度", "type": "nominal"},
          {"field": "创新方案", "type": "quantitative", "title": "得分"}
        ]
      },
      "width": 200
    }
  ]
}
```

## 建议用处
1. **新旧方案对比**：展示系统升级前后的能力差异
2. **产品竞品对比**：对比自家产品与竞品在各维度的表现
3. **技术路线对比**：评估不同技术方案的优劣势
4. **优化效果展示**：展示优化前后的指标变化
5. **A/B测试结果**：对比两个方案在多个指标上的表现

## 使用技巧
1. **反向刻度**：左侧图表使用 `scale: {reverse: true}` 实现镜像效果
2. **统一刻度**：两侧使用相同的 `domain: [0, 100]` 确保可比性
3. **中间标签**：使用独立的 `text` 图表显示维度名称，连接左右两侧
4. **颜色对比**：使用对比色（红色表示传统/较差，绿色表示创新/较好）
5. **宽度控制**：合理设置左右图表宽度，保持视觉平衡
6. **无轴标签**：左右图表的 Y 轴设置 `axis: null`，避免重复显示

## 变体应用
- **人口金字塔**：展示年龄结构分布（男女对比）
- **优劣对比**：展示优势项与劣势项
- **收支对比**：展示收入与支出的类别分布
