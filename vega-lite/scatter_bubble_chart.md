# 散点气泡图 (Scatter Bubble Chart)

## 图表类型
Vega-Lite - Scatter Bubble Chart

## 使用场景
通过散点图的形式展示三维数据关系，X轴和Y轴表示两个维度的数值，气泡大小表示第三个维度的权重或规模。

## 主要特色
- 同时展示三个数据维度（X坐标、Y坐标、气泡大小）
- 通过气泡大小直观反映数值权重
- 支持颜色分类，便于区分不同类别
- 适合探索多维数据的相关性和分布

## 代码示例

### 示例 1: 用户价值分层分析

```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": {
    "text": "用户价值分层分析",
    "fontSize": 16
  },
  "width": 450,
  "height": 350,
  "data": {
    "values": [
      {"用户类型": "大型企业", "用户数": 2000, "年均LTV": 50000, "总价值": 100000000},
      {"用户类型": "中型企业", "用户数": 5000, "年均LTV": 12000, "总价值": 60000000},
      {"用户类型": "小微企业", "用户数": 10000, "年均LTV": 3000, "总价值": 30000000},
      {"用户类型": "个人用户", "用户数": 50000, "年均LTV": 500, "总价值": 25000000},
      {"用户类型": "服务商", "用户数": 200, "年均LTV": 80000, "总价值": 16000000}
    ]
  },
  "mark": {
    "type": "point",
    "filled": true,
    "opacity": 0.8
  },
  "encoding": {
    "x": {
      "field": "用户数",
      "type": "quantitative",
      "title": "用户数量"
    },
    "y": {
      "field": "年均LTV",
      "type": "quantitative",
      "title": "年均LTV（元）"
    },
    "size": {
      "field": "总价值",
      "type": "quantitative",
      "scale": {"range": [100, 3000]},
      "legend": {"title": "总价值"}
    },
    "color": {
      "field": "用户类型",
      "type": "nominal",
      "title": "用户类型",
      "scale": {
        "domain": ["大型企业", "中型企业", "小微企业", "个人用户", "服务商"],
        "range": ["#e15759", "#59a14f", "#4e79a7", "#f28e2c", "#b07aa1"]
      }
    },
    "tooltip": [
      {"field": "用户类型", "title": "类型"},
      {"field": "用户数", "title": "用户数", "format": ","},
      {"field": "年均LTV", "title": "年均LTV", "format": ","},
      {"field": "总价值", "title": "总价值", "format": ","}
    ]
  }
}
```

### 示例 2: 产品特性对比

```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": "产品特性对比分析",
  "width": 500,
  "height": 400,
  "data": {
    "values": [
      {"产品": "产品A", "性能": 85, "易用性": 90, "市场份额": 5000, "分类": "成熟产品"},
      {"产品": "产品B", "性能": 92, "易用性": 75, "市场份额": 3000, "分类": "成熟产品"},
      {"产品": "产品C", "性能": 70, "易用性": 88, "市场份额": 4000, "分类": "新兴产品"},
      {"产品": "产品D", "性能": 65, "易用性": 60, "市场份额": 1500, "分类": "新兴产品"},
      {"产品": "产品E", "性能": 88, "易用性": 82, "市场份额": 6000, "分类": "成熟产品"}
    ]
  },
  "mark": {
    "type": "circle",
    "opacity": 0.7
  },
  "encoding": {
    "x": {
      "field": "性能",
      "type": "quantitative",
      "scale": {"domain": [50, 100]},
      "title": "产品性能"
    },
    "y": {
      "field": "易用性",
      "type": "quantitative",
      "scale": {"domain": [50, 100]},
      "title": "易用性"
    },
    "size": {
      "field": "市场份额",
      "type": "quantitative",
      "scale": {"range": [200, 2000]},
      "legend": {"title": "市场份额"}
    },
    "color": {
      "field": "分类",
      "type": "nominal",
      "scale": {
        "domain": ["成熟产品", "新兴产品"],
        "range": ["#3b82f6", "#10b981"]
      }
    },
    "tooltip": [
      {"field": "产品"},
      {"field": "性能"},
      {"field": "易用性"},
      {"field": "市场份额", "format": ","},
      {"field": "分类"}
    ]
  }
}
```

### 示例 3: 用户价值分层（对数刻度）

```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": "用户价值分层（对数刻度）",
  "width": 450,
  "height": 300,
  "data": {
    "values": [
      {"用户类型": "大型企业", "数量": 2000, "年均LTV": 50000, "总价值": 100000000},
      {"用户类型": "中型企业", "数量": 5000, "年均LTV": 12000, "总价值": 60000000},
      {"用户类型": "小微企业", "数量": 10000, "年均LTV": 3000, "总价值": 30000000},
      {"用户类型": "服务商", "数量": 200, "年均LTV": 80000, "总价值": 16000000}
    ]
  },
  "mark": "point",
  "encoding": {
    "x": {
      "field": "数量",
      "type": "quantitative",
      "scale": {"type": "log"},
      "title": "用户数量（对数刻度）"
    },
    "y": {
      "field": "年均LTV",
      "type": "quantitative",
      "title": "年均LTV（元）",
      "scale": {"type": "log"}
    },
    "size": {
      "field": "总价值",
      "type": "quantitative",
      "scale": {"range": [100, 2000]},
      "title": "总价值"
    },
    "color": {
      "field": "用户类型",
      "type": "nominal",
      "scale": {
        "range": ["#ef4444", "#10b981", "#3b82f6", "#f59e0b"]
      }
    },
    "tooltip": [
      {"field": "用户类型", "type": "nominal"},
      {"field": "数量", "type": "quantitative", "format": ","},
      {"field": "年均LTV", "type": "quantitative", "format": ","},
      {"field": "总价值", "type": "quantitative", "format": ",", "title": "总价值（元）"}
    ]
  }
}
```

## 建议用处
- **用户分层**: 分析不同用户群体的数量、价值和规模
- **市场分析**: 展示不同细分市场的规模和价值分布
- **产品对比**: 比较多个产品在不同维度上的表现
- **投资组合**: 评估投资标的在风险、收益和规模上的分布
- **资源分配**: 根据多维数据进行优先级排序
- **增长分析**: 使用对数刻度展示指数级增长的数据趋势

## 使用技巧
- 气泡大小范围建议设置在 100-3000 之间，避免过大或过小
- 使用透明度（opacity: 0.6-0.8）避免气泡重叠遮挡
- 坐标轴范围要合理，确保数据点分布均匀
- 颜色用于分类，最多不超过 6-8 个类别
- 添加完整的 tooltip 显示所有维度信息
- 当数据跨越多个数量级时，使用 `scale: {type: "log"}` 对数刻度
- 对数刻度要求数据大于 0，不支持负数或零值
