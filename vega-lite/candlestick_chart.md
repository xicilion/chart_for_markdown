# K线图/蜡烛图 (Candlestick Chart)

## 图表类型
Vega-Lite - Candlestick Chart

## 使用场景
展示开盘、收盘、最高、最低四个维度的数据，常用于金融数据、项目进度、性能指标等需要展示范围和变化的场景。

## 主要特色
- 单个图形元素展示四个数据维度，信息密度高
- 通过颜色快速识别涨跌方向或变化趋势
- 最高最低点清晰展示数据波动范围
- 适合展示连续时间段的变化趋势

## 代码示例

### 示例 1: 项目进度跟踪

```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": {
    "text": "项目周进度完成情况",
    "fontSize": 16,
    "anchor": "middle"
  },
  "width": 500,
  "height": 300,
  "data": {
    "values": [
      {"week": "第1周", "plan_start": 10, "plan_end": 25, "actual_start": 12, "actual_end": 28},
      {"week": "第2周", "plan_start": 25, "plan_end": 40, "actual_start": 28, "actual_end": 38},
      {"week": "第3周", "plan_start": 40, "plan_end": 55, "actual_start": 38, "actual_end": 52},
      {"week": "第4周", "plan_start": 55, "plan_end": 70, "actual_start": 52, "actual_end": 68},
      {"week": "第5周", "plan_start": 70, "plan_end": 85, "actual_start": 68, "actual_end": 88},
      {"week": "第6周", "plan_start": 85, "plan_end": 100, "actual_start": 88, "actual_end": 95}
    ]
  },
  "encoding": {
    "x": {
      "field": "week",
      "type": "ordinal",
      "title": "时间周期",
      "axis": {"labelAngle": 0}
    },
    "color": {
      "condition": {
        "test": "datum.actual_start < datum.actual_end",
        "value": "#06982d"
      },
      "value": "#ae1325"
    }
  },
  "layer": [
    {
      "mark": "rule",
      "encoding": {
        "y": {"field": "plan_start", "type": "quantitative", "title": "完成度 (%)"},
        "y2": {"field": "plan_end"}
      }
    },
    {
      "mark": {"type": "bar", "width": 20},
      "encoding": {
        "y": {"field": "actual_start"},
        "y2": {"field": "actual_end"},
        "tooltip": [
          {"field": "week", "title": "周期"},
          {"field": "plan_start", "title": "计划起点"},
          {"field": "plan_end", "title": "计划终点"},
          {"field": "actual_start", "title": "实际起点"},
          {"field": "actual_end", "title": "实际终点"}
        ]
      }
    }
  ]
}
```

### 示例 2: 系统性能波动

```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": "服务器每日性能指标",
  "width": 600,
  "height": 280,
  "data": {
    "values": [
      {"date": "周一", "low": 72, "open": 78, "close": 85, "high": 92},
      {"date": "周二", "low": 80, "open": 85, "close": 82, "high": 90},
      {"date": "周三", "low": 75, "open": 82, "close": 88, "high": 95},
      {"date": "周四", "low": 82, "open": 88, "close": 86, "high": 93},
      {"date": "周五", "low": 78, "open": 86, "close": 91, "high": 97},
      {"date": "周六", "low": 85, "open": 91, "close": 89, "high": 96},
      {"date": "周日", "low": 80, "open": 89, "close": 94, "high": 98}
    ]
  },
  "encoding": {
    "x": {
      "field": "date",
      "type": "ordinal",
      "title": null,
      "axis": {"labelFontSize": 12}
    },
    "y": {
      "type": "quantitative",
      "scale": {"domain": [65, 100]},
      "axis": {"title": "性能得分", "grid": true}
    },
    "color": {
      "condition": {
        "test": "datum.open < datum.close",
        "value": "#2ca02c"
      },
      "value": "#d62728"
    }
  },
  "layer": [
    {
      "mark": {"type": "rule", "strokeWidth": 1.5},
      "encoding": {
        "y": {"field": "low"},
        "y2": {"field": "high"}
      }
    },
    {
      "mark": {"type": "bar", "width": 18},
      "encoding": {
        "y": {"field": "open"},
        "y2": {"field": "close"},
        "tooltip": [
          {"field": "date", "title": "日期"},
          {"field": "high", "title": "峰值"},
          {"field": "open", "title": "开始"},
          {"field": "close", "title": "结束"},
          {"field": "low", "title": "谷值"}
        ]
      }
    }
  ]
}
```

## 建议用处
- **金融数据**: 股票、期货、外汇价格走势
- **项目管理**: 计划 vs 实际进度对比
- **性能监控**: 系统性能、响应时间的波动范围
- **业务指标**: 销售额、用户数等的区间表现
- **质量控制**: 产品指标的波动和稳定性

## 使用技巧
- 由两个图层组成：rule（竖线）表示高低范围，bar（矩形）表示开盘收盘
- 颜色通常表示涨跌方向（中国市场常用红涨绿跌）
- 使用 `"zero": false` 聚焦数据变化区间而非从零开始
- 根据数据点数量调整柱体宽度，避免过宽或过窄
- 添加 Y 轴网格线辅助读数
