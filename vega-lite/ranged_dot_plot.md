# 范围点图 (Ranged Dot Plot)

## 图表类型
Vega-Lite - Ranged Dot Plot

## 使用场景
通过点和连线展示数据的变化范围和前后对比，直观显示改进效果或指标变化。

## 主要特色
- 线条表示变化范围，点表示具体数值
- 直观展示两个时间点或状态的对比
- 线条长度和方向清晰表达变化幅度和趋势
- 适合多维度指标的并排对比

## 代码示例

### 示例 1: 性能优化效果

```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": {
    "text": "系统优化前后性能对比",
    "fontSize": 16,
    "anchor": "middle"
  },
  "width": 400,
  "height": 300,
  "data": {
    "values": [
      {"metric": "启动时间", "before": 8.5, "after": 3.2},
      {"metric": "内存占用", "before": 450, "after": 280},
      {"metric": "响应时间", "before": 120, "after": 45},
      {"metric": "CPU使用率", "before": 65, "after": 38},
      {"metric": "错误率", "before": 2.1, "after": 0.3}
    ]
  },
  "encoding": {
    "y": {
      "field": "metric",
      "type": "nominal",
      "title": "性能指标",
      "axis": {"labelAngle": 0}
    }
  },
  "layer": [
    {
      "mark": "rule",
      "encoding": {
        "x": {"field": "before", "type": "quantitative", "title": "数值"},
        "x2": {"field": "after"},
        "color": {
          "condition": {
            "test": "datum.before > datum.after",
            "value": "#2ca02c"
          },
          "value": "#d62728"
        }
      }
    },
    {
      "mark": {"type": "point", "filled": true, "size": 100},
      "encoding": {
        "x": {"field": "before", "type": "quantitative"},
        "color": {"value": "#1f77b4"},
        "tooltip": [
          {"field": "metric", "title": "指标"},
          {"field": "before", "title": "优化前"}
        ]
      }
    },
    {
      "mark": {"type": "point", "filled": true, "size": 100},
      "encoding": {
        "x": {"field": "after", "type": "quantitative"},
        "color": {"value": "#ff7f0e"},
        "tooltip": [
          {"field": "metric", "title": "指标"},
          {"field": "after", "title": "优化后"}
        ]
      }
    }
  ]
}
```

### 示例 2: 季度业务指标变化

```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": "Q1 vs Q2 业务指标对比",
  "width": 350,
  "height": 250,
  "data": {
    "values": [
      {"category": "营收", "q1": 850, "q2": 920},
      {"category": "用户数", "q1": 12000, "q2": 15000},
      {"category": "转化率", "q1": 3.2, "q2": 4.1},
      {"category": "客单价", "q1": 280, "q2": 310},
      {"category": "复购率", "q1": 35, "q2": 42}
    ]
  },
  "encoding": {
    "y": {
      "field": "category",
      "type": "nominal",
      "title": null
    }
  },
  "layer": [
    {
      "mark": {"type": "rule", "strokeWidth": 2},
      "encoding": {
        "x": {"field": "q1", "type": "quantitative", "title": "数值"},
        "x2": {"field": "q2"}
      }
    },
    {
      "mark": {"type": "point", "filled": true, "size": 150, "shape": "circle"},
      "encoding": {
        "x": {"field": "q1"},
        "color": {"value": "#4e79a7"}
      }
    },
    {
      "mark": {"type": "point", "filled": true, "size": 150, "shape": "circle"},
      "encoding": {
        "x": {"field": "q2"},
        "color": {"value": "#e15759"}
      }
    }
  ]
}
```

## 建议用处
- **优化效果**: 展示系统优化、性能改进前后对比
- **业务变化**: 对比不同季度、月份的业务指标
- **地区对比**: 展示不同地区的销售或指标范围
- **版本对比**: 比较不同软件版本的性能指标
- **AB测试**: 显示实验组和对照组的差异

## 使用技巧
- 由两个图层组成：rule（连线）和两组 point（起点和终点）
- 线条颜色可根据增长/下降设置不同颜色
- 点的颜色通常区分前后状态（如蓝色表示前，橙色表示后）
- 线条长度直观反映变化幅度
- 适合横向布局，便于阅读指标名称
