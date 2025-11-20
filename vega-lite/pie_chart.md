# 饼图 (Pie Chart)

## 图表类型
Vega-Lite - Pie Chart

## 使用场景
展示各部分占整体的比例关系，适合显示分类数据的百分比分布。

## 主要特色
- 使用圆形扇区面积表示占比，直观易懂
- 适合展示简单的分类占比（3-6个分类最佳）
- 通过颜色区分不同类别
- 紧凑的视觉呈现，节省空间

## 代码示例

### 示例 1: 市场份额分布

```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": {
    "text": "市场份额分布",
    "fontSize": 16,
    "anchor": "middle"
  },
  "width": 300,
  "height": 300,
  "data": {
    "values": [
      {"category": "产品A", "value": 4500},
      {"category": "产品B", "value": 2500},
      {"category": "产品C", "value": 1500},
      {"category": "产品D", "value": 1000},
      {"category": "其他", "value": 500}
    ]
  },
  "mark": {"type": "arc", "tooltip": true},
  "encoding": {
    "theta": {
      "field": "value",
      "type": "quantitative",
      "stack": true
    },
    "color": {
      "field": "category",
      "type": "nominal",
      "title": "类别",
      "scale": {
        "range": ["#4e79a7", "#f28e2c", "#e15759", "#76b7b2", "#59a14f"]
      }
    },
    "tooltip": [
      {"field": "category", "title": "类别"},
      {"field": "value", "title": "数值"}
    ]
  }
}
```

### 示例 2: 预算分配

```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": "年度预算分配",
  "width": 280,
  "height": 280,
  "data": {
    "values": [
      {"department": "研发", "budget": 450},
      {"department": "市场", "budget": 280},
      {"department": "运营", "budget": 180},
      {"department": "行政", "budget": 90}
    ]
  },
  "mark": {"type": "arc"},
  "encoding": {
    "theta": {"field": "budget", "type": "quantitative"},
    "color": {
      "field": "department",
      "type": "nominal",
      "title": "部门",
      "scale": {"scheme": "category10"}
    },
    "tooltip": [
      {"field": "department", "title": "部门"},
      {"field": "budget", "title": "预算（万元）"}
    ]
  }
}
```

## 建议用处
- **市场份额**: 显示各品牌/产品的市场占有率
- **预算分配**: 展示各部门或项目的预算比例
- **用户分布**: 显示用户年龄、性别、地域分布
- **资源占用**: 展示存储、内存等资源的使用情况
- **投票结果**: 显示选举或调查的选项分布

## 使用技巧
- 分类数量建议控制在 3-6 个，过多难以区分
- 使用高对比度颜色方案，确保各扇区易于辨识
- 按数值从大到小排序，便于比较
- 如需更现代的视觉效果，可使用环形图（Donut Chart）
- 添加 tooltip 显示详细数值和百分比
