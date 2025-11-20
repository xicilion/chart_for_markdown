# 箱线图 (Box Plot)

## 图表类型
Vega-Lite - Box Plot

## 使用场景
展示数据分布的统计特征，包括中位数、四分位数、异常值等，适合数据质量分析和分布比较。

## 主要特色
- **统计摘要**: 一张图展示多个统计指标（最小值、Q1、中位数、Q3、最大值）
- **异常检测**: 自动标识和展示异常值（离群点）
- **分布对比**: 并排展示多组数据的分布差异
- **数据洞察**: 直观展示数据的集中趋势和离散程度

## 代码示例

### 示例 1: 基础箱线图 - 不同地区销售额分布

```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "description": "不同地区月度销售额分布箱线图",
  "title": {
    "text": "各地区月度销售额分布分析",
    "fontSize": 16,
    "anchor": "middle"
  },
  "data": {
    "values": [
      {"region": "华东", "sales": 850}, {"region": "华东", "sales": 920},
      {"region": "华东", "sales": 780}, {"region": "华东", "sales": 1050},
      {"region": "华东", "sales": 890}, {"region": "华东", "sales": 960},
      {"region": "华东", "sales": 820}, {"region": "华东", "sales": 1100},
      {"region": "华东", "sales": 750}, {"region": "华东", "sales": 1200},
      {"region": "华南", "sales": 620}, {"region": "华南", "sales": 680},
      {"region": "华南", "sales": 590}, {"region": "华南", "sales": 750},
      {"region": "华南", "sales": 640}, {"region": "华南", "sales": 700},
      {"region": "华南", "sales": 610}, {"region": "华南", "sales": 800},
      {"region": "华南", "sales": 580}, {"region": "华南", "sales": 900},
      {"region": "华北", "sales": 720}, {"region": "华北", "sales": 780},
      {"region": "华北", "sales": 690}, {"region": "华北", "sales": 850},
      {"region": "华北", "sales": 740}, {"region": "华北", "sales": 810},
      {"region": "华北", "sales": 700}, {"region": "华北", "sales": 920},
      {"region": "华北", "sales": 670}, {"region": "华北", "sales": 650}
    ]
  },
  "mark": {
    "type": "boxplot",
    "extent": 1.5,
    "size": 40
  },
  "encoding": {
    "x": {
      "field": "region",
      "type": "nominal",
      "title": "地区",
      "axis": {"labelAngle": 0}
    },
    "y": {
      "field": "sales",
      "type": "quantitative",
      "title": "销售额（万元）",
      "scale": {"zero": false}
    },
    "color": {
      "field": "region",
      "type": "nominal",
      "legend": null,
      "scale": {
        "domain": ["华东", "华南", "华北"],
        "range": ["#4682B4", "#FF6B6B", "#4ECDC4"]
      }
    }
  },
  "width": 400,
  "height": 300
}
```

### 示例 2: 响应时间性能分析

```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": "不同服务 API 响应时间分布",
  "data": {
    "values": [
      {"service": "用户服务", "latency": 45}, {"service": "用户服务", "latency": 52},
      {"service": "用户服务", "latency": 38}, {"service": "用户服务", "latency": 67},
      {"service": "用户服务", "latency": 48}, {"service": "用户服务", "latency": 55},
      {"service": "用户服务", "latency": 42}, {"service": "用户服务", "latency": 120},
      {"service": "订单服务", "latency": 85}, {"service": "订单服务", "latency": 92},
      {"service": "订单服务", "latency": 78}, {"service": "订单服务", "latency": 105},
      {"service": "订单服务", "latency": 88}, {"service": "订单服务", "latency": 95},
      {"service": "订单服务", "latency": 82}, {"service": "订单服务", "latency": 200},
      {"service": "支付服务", "latency": 125}, {"service": "支付服务", "latency": 132},
      {"service": "支付服务", "latency": 118}, {"service": "支付服务", "latency": 145},
      {"service": "支付服务", "latency": 128}, {"service": "支付服务", "latency": 135},
      {"service": "支付服务", "latency": 122}, {"service": "支付服务", "latency": 180}
    ]
  },
  "mark": {
    "type": "boxplot",
    "extent": 1.5,
    "outliers": {"color": "#E74C3C"}
  },
  "encoding": {
    "y": {
      "field": "service",
      "type": "nominal",
      "title": "服务名称",
      "axis": {"labelAngle": 0}
    },
    "x": {
      "field": "latency",
      "type": "quantitative",
      "title": "响应时间（毫秒）",
      "scale": {"zero": true}
    },
    "color": {
      "field": "service",
      "type": "nominal",
      "legend": null
    }
  },
  "width": 500,
  "height": 250
}
```

### 示例 3: 预聚合数据箱线图 - 考试成绩分析

```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": "各班级考试成绩分布（基于统计摘要）",
  "data": {
    "values": [
      {
        "class": "一班",
        "lower": 65,
        "q1": 72,
        "median": 80,
        "q3": 88,
        "upper": 95,
        "outliers": [58, 98]
      },
      {
        "class": "二班",
        "lower": 60,
        "q1": 70,
        "median": 78,
        "q3": 85,
        "upper": 92,
        "outliers": [55, 96, 99]
      },
      {
        "class": "三班",
        "lower": 68,
        "q1": 75,
        "median": 82,
        "q3": 89,
        "upper": 96,
        "outliers": [62]
      }
    ]
  },
  "layer": [
    {
      "mark": {"type": "rule"},
      "encoding": {
        "x": {"field": "class", "type": "nominal", "title": "班级"},
        "y": {"field": "lower", "type": "quantitative", "scale": {"zero": false}},
        "y2": {"field": "upper"}
      }
    },
    {
      "mark": {"type": "bar", "size": 14},
      "encoding": {
        "x": {"field": "class", "type": "nominal"},
        "y": {"field": "q1", "type": "quantitative", "title": "分数"},
        "y2": {"field": "q3"},
        "color": {"field": "class", "type": "nominal", "legend": null}
      }
    },
    {
      "mark": {"type": "tick", "color": "white", "size": 14},
      "encoding": {
        "x": {"field": "class", "type": "nominal"},
        "y": {"field": "median", "type": "quantitative"}
      }
    },
    {
      "transform": [{"flatten": ["outliers"]}],
      "mark": {"type": "point", "filled": false, "color": "#E74C3C"},
      "encoding": {
        "x": {"field": "class", "type": "nominal"},
        "y": {"field": "outliers", "type": "quantitative"}
      }
    }
  ],
  "width": 400,
  "height": 300
}
```

## 配置说明

### 箱线图参数
```javascript
{
  "mark": {
    "type": "boxplot",
    "extent": 1.5,      // IQR倍数，用于确定异常值范围（默认1.5）
    "size": 40,         // 箱体宽度
    "outliers": {       // 异常值配置
      "color": "red",
      "size": 30
    }
  }
}
```

### 统计指标说明
- **Lower Whisker**: Q1 - 1.5 × IQR（或最小值）
- **Q1**: 第一四分位数（25%）
- **Median**: 中位数（50%）
- **Q3**: 第三四分位数（75%）
- **Upper Whisker**: Q3 + 1.5 × IQR（或最大值）
- **Outliers**: 超出须线范围的异常值

## 使用建议

### 适用场景
1. **性能监控**: API响应时间、系统负载分布
2. **质量分析**: 产品指标、缺陷分布、测试结果
3. **业务分析**: 销售额、用户活跃度、转化率分布
4. **A/B测试**: 不同方案的效果分布对比
5. **数据清洗**: 识别异常值和数据质量问题

### 注意事项
1. **样本量**: 建议每组至少 30 个数据点，数据过少统计意义不大
2. **异常值**: 红色点表示异常值，需要分析是否为真实异常或数据错误
3. **对称性**: 通过箱体和须线的对称性判断数据分布是否正态
4. **比较基准**: 多组对比时确保使用相同的 Y 轴范围
5. **图表方向**: 横向（y轴为分类）更适合长标签，纵向更常见

## 最佳实践

### 数据准备
```javascript
// 原始数据格式（Vega-Lite会自动计算统计量）
{"category": "A", "value": 100}
{"category": "A", "value": 120}
...

// 预聚合格式（已有统计摘要）
{
  "category": "A",
  "lower": 80,
  "q1": 95,
  "median": 110,
  "q3": 125,
  "upper": 140,
  "outliers": [60, 150]
}
```

### 解读要点
1. **箱体高度**: IQR（四分位距），反映数据的离散程度
2. **中位线位置**: 箱体内的线，偏向某一端说明数据偏斜
3. **须线长度**: 数据的分布范围
4. **异常值数量**: 过多异常值需要检查数据质量或业务异常

## 技巧提示

1. **颜色编码**: 使用不同颜色区分不同类别，但同一箱线图内保持一致
2. **零基线**: 根据数据特性决定是否从0开始，`scale: {"zero": false}` 可放大差异
3. **排序优化**: 按中位数排序多个箱线图，便于比较
4. **交互提示**: 添加 tooltip 显示具体统计值
5. **组合分析**: 结合散点图或小提琴图展示更多细节
6. **时间序列**: 按时间维度展示箱线图可发现趋势变化
7. **标准化**: 不同量纲的数据建议标准化后再对比
