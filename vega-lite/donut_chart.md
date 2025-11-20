# 环形图 (Donut Chart)

## 图表类型
Vega-Lite - Donut Chart

## 使用场景
展示占比关系，相比饼图更现代美观，中心空白区域可以显示总计或关键信息。

## 主要特色
- 中心空白减少视觉干扰，突出数据本身
- 中心区域可展示总计、标题或关键指标
- 比传统饼图更简洁优雅，适合商务文档
- 通过弧长直观对比各部分占比

## 代码示例

### 示例 1: 项目预算分配

```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": {
    "text": "项目预算分配",
    "fontSize": 16,
    "anchor": "middle"
  },
  "width": 300,
  "height": 300,
  "data": {
    "values": [
      {"category": "研发", "amount": 450},
      {"category": "市场", "amount": 280},
      {"category": "运营", "amount": 180},
      {"category": "人力", "amount": 320},
      {"category": "行政", "amount": 120},
      {"category": "其他", "amount": 150}
    ]
  },
  "mark": {"type": "arc", "innerRadius": 80, "outerRadius": 130},
  "encoding": {
    "theta": {
      "field": "amount",
      "type": "quantitative",
      "stack": true
    },
    "color": {
      "field": "category",
      "type": "nominal",
      "title": "类别",
      "scale": {
        "domain": ["研发", "市场", "运营", "人力", "行政", "其他"],
        "range": ["#4e79a7", "#f28e2c", "#e15759", "#76b7b2", "#59a14f", "#b07aa1"]
      }
    },
    "tooltip": [
      {"field": "category", "type": "nominal", "title": "类别"},
      {"field": "amount", "type": "quantitative", "title": "金额（万元）"}
    ]
  }
}
```

### 示例 2: 用户来源分布

```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": "用户来源渠道分布",
  "width": 280,
  "height": 280,
  "data": {
    "values": [
      {"source": "搜索引擎", "users": 3500},
      {"source": "社交媒体", "users": 2800},
      {"source": "直接访问", "users": 2100},
      {"source": "推荐链接", "users": 1600},
      {"source": "广告投放", "users": 1200},
      {"source": "其他渠道", "users": 800}
    ]
  },
  "mark": {
    "type": "arc",
    "innerRadius": 70,
    "outerRadius": 120,
    "padAngle": 0.02
  },
  "encoding": {
    "theta": {
      "field": "users",
      "type": "quantitative"
    },
    "color": {
      "field": "source",
      "type": "nominal",
      "title": "来源渠道",
      "scale": {"scheme": "tableau10"}
    },
    "tooltip": [
      {"field": "source", "title": "渠道"},
      {"field": "users", "title": "用户数"}
    ]
  }
}
```

## 建议用处
- **预算分配**: 各部门、项目的资源分配情况
- **市场份额**: 产品、品牌的市场占比分析
- **用户分布**: 来源渠道、地域、年龄段等分布
- **完成度展示**: 项目进度、任务达成率
- **资源使用**: 存储、流量、时间等占用情况

## 使用技巧
- 分类数量建议不超过 8 个，过多难以区分
- 使用对比度高的配色方案便于识别
- 可在中心添加文本图层显示总计或关键信息
- 设置合适的 `innerRadius` 和 `outerRadius` 比例（通常 0.6-0.7）
- 添加少量间隙（padAngle）可提升视觉效果
