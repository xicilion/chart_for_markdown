# 流图 (Streamgraph)

## 图表类型
Vega-Lite - Streamgraph

## 使用场景
展示多个数据系列随时间的变化趋势，围绕中轴线对称分布，强调整体流动感和变化模式。

## 主要特色
- **对称美感**: 围绕中轴线对称展示，视觉效果优美
- **趋势对比**: 直观对比多个类别的变化趋势
- **流动展示**: 平滑曲线呈现数据的流动感
- **整体占比**: 同时展示各部分对整体的贡献

## 代码示例

### 示例 1: 技术趋势变化

```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "description": "主流编程语言流行度变化趋势",
  "title": {
    "text": "编程语言流行度演变（2018-2024）",
    "fontSize": 16,
    "anchor": "middle"
  },
  "width": 600,
  "height": 350,
  "data": {
    "values": [
      {"year": 2018, "language": "Python", "popularity": 28},
      {"year": 2018, "language": "JavaScript", "popularity": 35},
      {"year": 2018, "language": "Java", "popularity": 32},
      {"year": 2018, "language": "Go", "popularity": 12},
      {"year": 2018, "language": "Rust", "popularity": 5},
      {"year": 2019, "language": "Python", "popularity": 32},
      {"year": 2019, "language": "JavaScript", "popularity": 36},
      {"year": 2019, "language": "Java", "popularity": 30},
      {"year": 2019, "language": "Go", "popularity": 15},
      {"year": 2019, "language": "Rust", "popularity": 7},
      {"year": 2020, "language": "Python", "popularity": 38},
      {"year": 2020, "language": "JavaScript", "popularity": 37},
      {"year": 2020, "language": "Java", "popularity": 28},
      {"year": 2020, "language": "Go", "popularity": 18},
      {"year": 2020, "language": "Rust", "popularity": 10},
      {"year": 2021, "language": "Python", "popularity": 42},
      {"year": 2021, "language": "JavaScript", "popularity": 38},
      {"year": 2021, "language": "Java", "popularity": 25},
      {"year": 2021, "language": "Go", "popularity": 22},
      {"year": 2021, "language": "Rust", "popularity": 13},
      {"year": 2022, "language": "Python", "popularity": 48},
      {"year": 2022, "language": "JavaScript", "popularity": 39},
      {"year": 2022, "language": "Java", "popularity": 22},
      {"year": 2022, "language": "Go", "popularity": 25},
      {"year": 2022, "language": "Rust", "popularity": 16},
      {"year": 2023, "language": "Python", "popularity": 52},
      {"year": 2023, "language": "JavaScript", "popularity": 40},
      {"year": 2023, "language": "Java", "popularity": 20},
      {"year": 2023, "language": "Go", "popularity": 28},
      {"year": 2023, "language": "Rust", "popularity": 20},
      {"year": 2024, "language": "Python", "popularity": 55},
      {"year": 2024, "language": "JavaScript", "popularity": 41},
      {"year": 2024, "language": "Java", "popularity": 18},
      {"year": 2024, "language": "Go", "popularity": 30},
      {"year": 2024, "language": "Rust", "popularity": 24}
    ]
  },
  "mark": "area",
  "encoding": {
    "x": {
      "field": "year",
      "type": "ordinal",
      "title": "年份",
      "axis": {"labelAngle": 0}
    },
    "y": {
      "field": "popularity",
      "type": "quantitative",
      "title": "流行度指数",
      "stack": "center",
      "axis": null
    },
    "color": {
      "field": "language",
      "type": "nominal",
      "title": "编程语言",
      "scale": {
        "domain": ["Python", "JavaScript", "Java", "Go", "Rust"],
        "range": ["#3776AB", "#F7DF1E", "#007396", "#00ADD8", "#CE422B"]
      }
    },
    "tooltip": [
      {"field": "year", "type": "ordinal", "title": "年份"},
      {"field": "language", "type": "nominal", "title": "语言"},
      {"field": "popularity", "type": "quantitative", "title": "流行度"}
    ]
  }
}
```

### 示例 2: 内容消费趋势

```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": "媒体内容消费时长变化（小时/周）",
  "width": 550,
  "height": 300,
  "data": {
    "values": [
      {"quarter": "2022 Q1", "type": "短视频", "hours": 18},
      {"quarter": "2022 Q1", "type": "长视频", "hours": 12},
      {"quarter": "2022 Q1", "type": "直播", "hours": 8},
      {"quarter": "2022 Q1", "type": "图文", "hours": 6},
      {"quarter": "2022 Q2", "type": "短视频", "hours": 20},
      {"quarter": "2022 Q2", "type": "长视频", "hours": 13},
      {"quarter": "2022 Q2", "type": "直播", "hours": 10},
      {"quarter": "2022 Q2", "type": "图文", "hours": 5},
      {"quarter": "2022 Q3", "type": "短视频", "hours": 22},
      {"quarter": "2022 Q3", "type": "长视频", "hours": 14},
      {"quarter": "2022 Q3", "type": "直播", "hours": 12},
      {"quarter": "2022 Q3", "type": "图文", "hours": 4},
      {"quarter": "2022 Q4", "type": "短视频", "hours": 25},
      {"quarter": "2022 Q4", "type": "长视频", "hours": 15},
      {"quarter": "2022 Q4", "type": "直播", "hours": 13},
      {"quarter": "2022 Q4", "type": "图文", "hours": 3},
      {"quarter": "2023 Q1", "type": "短视频", "hours": 27},
      {"quarter": "2023 Q1", "type": "长视频", "hours": 16},
      {"quarter": "2023 Q1", "type": "直播", "hours": 15},
      {"quarter": "2023 Q1", "type": "图文", "hours": 3},
      {"quarter": "2023 Q2", "type": "短视频", "hours": 28},
      {"quarter": "2023 Q2", "type": "长视频", "hours": 17},
      {"quarter": "2023 Q2", "type": "直播", "hours": 16},
      {"quarter": "2023 Q2", "type": "图文", "hours": 2}
    ]
  },
  "mark": {
    "type": "area",
    "interpolate": "monotone"
  },
  "encoding": {
    "x": {
      "field": "quarter",
      "type": "ordinal",
      "title": "季度",
      "axis": {"labelAngle": -45}
    },
    "y": {
      "field": "hours",
      "type": "quantitative",
      "title": null,
      "stack": "center",
      "axis": null
    },
    "color": {
      "field": "type",
      "type": "nominal",
      "title": "内容类型",
      "scale": {
        "domain": ["短视频", "长视频", "直播", "图文"],
        "range": ["#FF6B6B", "#4ECDC4", "#45B7D1", "#96CEB4"]
      }
    },
    "tooltip": [
      {"field": "quarter", "type": "ordinal", "title": "季度"},
      {"field": "type", "type": "nominal", "title": "类型"},
      {"field": "hours", "type": "quantitative", "title": "时长（小时）"}
    ]
  }
}
```

### 示例 3: 用户活跃度流动

```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": "不同时段用户活跃度分布",
  "width": 600,
  "height": 280,
  "data": {
    "values": [
      {"hour": "00:00", "platform": "移动端", "users": 5000},
      {"hour": "00:00", "platform": "PC端", "users": 2000},
      {"hour": "00:00", "platform": "平板", "users": 500},
      {"hour": "06:00", "platform": "移动端", "users": 8000},
      {"hour": "06:00", "platform": "PC端", "users": 3000},
      {"hour": "06:00", "platform": "平板", "users": 800},
      {"hour": "09:00", "platform": "移动端", "users": 15000},
      {"hour": "09:00", "platform": "PC端", "users": 12000},
      {"hour": "09:00", "platform": "平板", "users": 2000},
      {"hour": "12:00", "platform": "移动端", "users": 25000},
      {"hour": "12:00", "platform": "PC端", "users": 8000},
      {"hour": "12:00", "platform": "平板", "users": 3000},
      {"hour": "15:00", "platform": "移动端", "users": 20000},
      {"hour": "15:00", "platform": "PC端", "users": 15000},
      {"hour": "15:00", "platform": "平板", "users": 2500},
      {"hour": "18:00", "platform": "移动端", "users": 30000},
      {"hour": "18:00", "platform": "PC端", "users": 10000},
      {"hour": "18:00", "platform": "平板", "users": 4000},
      {"hour": "21:00", "platform": "移动端", "users": 28000},
      {"hour": "21:00", "platform": "PC端", "users": 12000},
      {"hour": "21:00", "platform": "平板", "users": 5000},
      {"hour": "23:00", "platform": "移动端", "users": 12000},
      {"hour": "23:00", "platform": "PC端", "users": 5000},
      {"hour": "23:00", "platform": "平板", "users": 1500}
    ]
  },
  "mark": {
    "type": "area",
    "interpolate": "basis",
    "opacity": 0.8
  },
  "encoding": {
    "x": {
      "field": "hour",
      "type": "ordinal",
      "title": "时间",
      "axis": {"labelAngle": 0}
    },
    "y": {
      "field": "users",
      "type": "quantitative",
      "stack": "center",
      "axis": null
    },
    "color": {
      "field": "platform",
      "type": "nominal",
      "title": "平台",
      "scale": {
        "range": ["#667EEA", "#F56565", "#48BB78"]
      }
    },
    "tooltip": [
      {"field": "hour", "type": "ordinal", "title": "时间"},
      {"field": "platform", "type": "nominal", "title": "平台"},
      {"field": "users", "type": "quantitative", "title": "用户数", "format": ","}
    ]
  }
}
```

## 配置说明

### 核心参数
```javascript
{
  "mark": {
    "type": "area",
    "interpolate": "monotone",  // 曲线平滑方式: basis, monotone, natural
    "opacity": 0.8              // 透明度，建议0.7-0.9
  },
  "encoding": {
    "y": {
      "stack": "center"          // 关键：居中堆叠形成流图
    }
  }
}
```

### 曲线插值选项
- `monotone`: 单调插值，保持数据单调性
- `basis`: B样条曲线，最平滑
- `natural`: 自然三次样条
- `linear`: 线性连接（非平滑）

## 使用建议

### 适用场景
1. **时间序列**: 多个类别随时间的变化趋势
2. **用户行为**: 不同渠道/平台的用户活跃度
3. **市场分析**: 产品份额、流量来源的演变
4. **资源监控**: CPU、内存、网络等资源使用情况
5. **内容分析**: 话题热度、内容类型消费趋势

### 注意事项
1. **类别数量**: 建议控制在 3-7 个，过多会导致视觉混乱
2. **数据连续性**: 适合连续时间序列，离散数据效果较差
3. **零值处理**: 避免出现大量零值，会破坏流动感
4. **颜色选择**: 使用对比明显但不刺眼的配色方案
5. **对称美感**: 利用对称布局突出整体趋势而非绝对值

## 最佳实践

### 数据准备
```javascript
// 每个时间点需要包含所有类别的数据
[
  {"time": "2023-01", "category": "A", "value": 100},
  {"time": "2023-01", "category": "B", "value": 80},
  {"time": "2023-01", "category": "C", "value": 60},
  {"time": "2023-02", "category": "A", "value": 120},
  // ... 每个时间点都要完整
]
```

### 视觉优化
1. **隐藏 Y 轴**: 流图强调趋势而非绝对值，通常隐藏Y轴刻度
2. **平滑曲线**: 使用 `monotone` 或 `basis` 插值增强流动感
3. **透明度**: 设置适当透明度（0.7-0.9）使重叠部分可见
4. **图例位置**: 放在顶部或右侧，避免遮挡图表
5. **交互提示**: 添加 tooltip 显示具体数值

## 技巧提示

1. **对比堆叠面积图**: 流图 `stack: "center"` vs 堆叠面积图 `stack: true`
2. **归一化选项**: 使用 `stack: "normalize"` 展示百分比占比
3. **时间粒度**: 根据数据特点选择合适的时间粒度（小时、天、月）
4. **趋势解读**: 宽度变化表示数值变化，上下位置表示在整体中的相对位置
5. **颜色语义**: 为不同类别分配有语义的颜色（如移动端用蓝色）
6. **平滑度控制**: `basis` 最平滑但可能失真，`monotone` 保持数据特征
7. **结合动画**: 可配合动画展示数据随时间的演变过程

## 与堆叠面积图的区别

| 特性 | Streamgraph | 堆叠面积图 |
|------|-------------|-----------|
| 基线 | 中轴对称 | 从零开始 |
| 视觉焦点 | 整体趋势和流动 | 绝对值和累计 |
| 适用场景 | 趋势对比、美学展示 | 数量统计、总量分析 |
| Y轴 | 通常隐藏 | 显示数值 |
| 可读性 | 相对趋势清晰 | 绝对值清晰 |
