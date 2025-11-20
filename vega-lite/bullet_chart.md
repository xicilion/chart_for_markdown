# 子弹图 (Bullet Chart)

## 图表类型
Vega-Lite - Bullet Chart

## 使用场景
紧凑地展示实际值与目标值的对比，同时显示绩效区间，特别适合 KPI 仪表板和目标达成情况展示。

## 主要特色
- 在一个紧凑的图表中展示目标、实际值、对比值和绩效区间
- 比传统柱状图节省 50% 以上的空间
- 通过颜色深浅区分不同绩效等级（优秀/良好/合格）
- 适合并排展示多个 KPI 指标

## 代码示例

### 示例 1: 季度 KPI 达成情况

```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "data": {
    "values": [
      {"title": "营收", "subtitle": "万元", "ranges": [800, 900, 1000], "measures": [750, 880], "markers": [950]},
      {"title": "新增用户", "subtitle": "千人", "ranges": [80, 100, 120], "measures": [85, 105], "markers": [110]},
      {"title": "客户满意度", "subtitle": "分（满分100）", "ranges": [70, 85, 100], "measures": [75, 88], "markers": [90]},
      {"title": "产品质量", "subtitle": "分（满分100）", "ranges": [60, 75, 90], "measures": [70, 82], "markers": [85]},
      {"title": "市场份额", "subtitle": "%", "ranges": [15, 25, 35], "measures": [20, 28], "markers": [30]}
    ]
  },
  "facet": {
    "row": {
      "field": "title",
      "type": "ordinal",
      "header": {
        "labelAngle": 0,
        "title": "",
        "labelAlign": "left"
      }
    }
  },
  "spacing": 10,
  "spec": {
    "encoding": {
      "x": {
        "type": "quantitative",
        "scale": {"nice": false},
        "title": null
      }
    },
    "layer": [
      {
        "mark": {"type": "bar", "color": "#f0f0f0"},
        "encoding": {"x": {"field": "ranges[2]"}}
      },
      {
        "mark": {"type": "bar", "color": "#d4d4d4"},
        "encoding": {"x": {"field": "ranges[1]"}}
      },
      {
        "mark": {"type": "bar", "color": "#b8b8b8"},
        "encoding": {"x": {"field": "ranges[0]"}}
      },
      {
        "mark": {"type": "bar", "color": "#a8d5f2", "size": 10},
        "encoding": {"x": {"field": "measures[1]"}}
      },
      {
        "mark": {"type": "bar", "color": "#4e79a7", "size": 10},
        "encoding": {"x": {"field": "measures[0]"}}
      },
      {
        "mark": {"type": "tick", "color": "#2b2b2b"},
        "encoding": {"x": {"field": "markers[0]"}}
      }
    ]
  },
  "resolve": {"scale": {"x": "independent"}},
  "config": {"tick": {"thickness": 2}}
}
```

### 示例 2: 月度业务指标对比

```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": {
    "text": "月度业务指标完成情况",
    "fontSize": 15
  },
  "data": {
    "values": [
      {"title": "销售额", "subtitle": "万元", "ranges": [500, 800, 1000], "measures": [600, 850], "markers": [900]},
      {"title": "利润率", "subtitle": "%", "ranges": [10, 15, 20], "measures": [12, 16], "markers": [18]},
      {"title": "客户增长", "subtitle": "人数", "ranges": [100, 200, 300], "measures": [150, 220], "markers": [250]},
      {"title": "转化率", "subtitle": "%", "ranges": [2, 3.5, 5], "measures": [2.8, 4.2], "markers": [4.5]}
    ]
  },
  "facet": {
    "row": {
      "field": "title",
      "type": "ordinal",
      "header": {
        "labelAngle": 0,
        "title": "",
        "labelAlign": "left"
      }
    }
  },
  "spacing": 10,
  "spec": {
    "encoding": {
      "x": {
        "type": "quantitative",
        "scale": {"nice": false},
        "title": null
      }
    },
    "layer": [
      {
        "mark": {"type": "bar", "color": "#fce8e6"},
        "encoding": {"x": {"field": "ranges[2]"}}
      },
      {
        "mark": {"type": "bar", "color": "#f7c9c3"},
        "encoding": {"x": {"field": "ranges[1]"}}
      },
      {
        "mark": {"type": "bar", "color": "#f2aaa1"},
        "encoding": {"x": {"field": "ranges[0]"}}
      },
      {
        "mark": {"type": "bar", "color": "#ffb366", "size": 10},
        "encoding": {"x": {"field": "measures[1]"}}
      },
      {
        "mark": {"type": "bar", "color": "#e67e22", "size": 10},
        "encoding": {"x": {"field": "measures[0]"}}
      },
      {
        "mark": {"type": "tick", "color": "#c0392b"},
        "encoding": {"x": {"field": "markers[0]"}}
      }
    ]
  },
  "resolve": {"scale": {"x": "independent"}},
  "config": {"tick": {"thickness": 2}}
}
```

## 建议用处
- **KPI 仪表板**: 显示多个关键指标的达成情况
- **目标管理**: 对比实际值与目标值的差距
- **绩效评估**: 展示不同绩效等级（优秀/良好/及格）
- **预算执行**: 监控预算使用情况和控制范围
- **项目进度**: 显示里程碑完成度和时间节点

## 使用技巧
- 使用 facet 实现多指标并排展示，每个指标有独立的刻度
- 三个背景条（ranges）表示绩效区间：差/中/优，颜色从深到浅
- 两个蓝色条（measures）表示对比值，深色为基准，浅色为当前
- 黑色刻度线（markers）表示目标值
- `resolve: {scale: {x: "independent"}}` 让每行有独立的 X 轴刻度
