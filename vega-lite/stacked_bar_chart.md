# 堆叠柱状图 (Stacked Bar Chart)

## 图表类型
Vega-Lite 堆叠柱状图

## 用途
展示各部分对整体的贡献，显示组成结构和比例分布的变化趋势。

## 关键特性
- 使用 `bar` 标记配合 `stack: true` 实现堆叠
- `color` 编码区分不同类别
- 自动计算各部分的累积高度
- 适合展示多个时间点的组成变化
- 支持 tooltip 显示各部分详细数据

## Vega-Lite 代码

```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": {
    "text": "年度收入来源分析",
    "fontSize": 16,
    "fontWeight": "bold"
  },
  "width": 500,
  "height": 350,
  "data": {
    "values": [
      {"year": "2023", "category": "产品A", "amount": 3000000},
      {"year": "2023", "category": "产品B", "amount": 4500000},
      {"year": "2024", "category": "产品A", "amount": 4200000},
      {"year": "2024", "category": "产品B", "amount": 5800000}
    ]
  },
  "mark": {"type": "bar", "tooltip": true},
  "encoding": {
    "x": {
      "field": "year",
      "type": "ordinal",
      "axis": {"title": "年份", "labelAngle": 0}
    },
    "y": {
      "field": "amount",
      "type": "quantitative",
      "axis": {"title": "销售额", "format": ","},
      "stack": true
    },
    "color": {
      "field": "category",
      "type": "nominal",
      "scale": {
        "domain": ["产品A", "产品B"],
        "range": ["#e45756", "#4c78a8"]
      },
      "legend": {"title": "产品类型", "orient": "right"}
    },
    "tooltip": [
      {"field": "year", "type": "ordinal", "title": "年份"},
      {"field": "category", "type": "nominal", "title": "产品"},
      {"field": "amount", "type": "quantitative", "title": "销售额", "format": ","}
    ]
  }
}
```

## 建议用处
- **收入来源分析**: 展示各产品线对总收入的贡献
- **成本结构分析**: 显示各项成本在总成本中的占比
- **用户来源分析**: 展示不同渠道的用户获取情况
- **资源使用分析**: 显示各部门对资源的使用分布
- **销售渠道分析**: 对比线上线下等不同渠道的销售占比

## 使用技巧
- **类别数量**: 建议不超过 5-7 个类别，太多会难以区分
- **颜色对比**: 使用高对比度配色，确保各部分清晰可辨
- **数据顺序**: 可按贡献度排序，将最重要的放在底部
- **百分比模式**: 可设置 `stack: "normalize"` 显示百分比堆叠
- **图例位置**: 建议放在右侧或底部，避免遮挡数据
