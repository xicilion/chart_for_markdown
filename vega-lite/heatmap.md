# 热力图 (Heatmap)

## 图表类型
Vega-Lite 热力图

## 用途
使用颜色深浅展示二维数据的数值大小，适合展示时间模式、相关性矩阵、地理分布等场景。

## 关键特性
- **颜色编码**: 使用颜色表示数值大小
- **网格布局**: 二维表格式展示
- **模式识别**: 快速识别数据热点和冷点
- **交互提示**: 鼠标悬停显示详细数值

## 代码示例

```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": {
    "text": "每周各时段网站访问热力图",
    "fontSize": 16,
    "fontWeight": "bold"
  },
  "data": {
    "values": [
      {"day": "周一", "hour": "8:00", "visits": 120},
      {"day": "周一", "hour": "12:00", "visits": 280},
      {"day": "周一", "hour": "16:00", "visits": 350},
      {"day": "周一", "hour": "20:00", "visits": 180},
      {"day": "周二", "hour": "8:00", "visits": 150},
      {"day": "周二", "hour": "12:00", "visits": 320},
      {"day": "周二", "hour": "16:00", "visits": 380},
      {"day": "周二", "hour": "20:00", "visits": 220},
      {"day": "周三", "hour": "8:00", "visits": 180},
      {"day": "周三", "hour": "12:00", "visits": 360},
      {"day": "周三", "hour": "16:00", "visits": 420},
      {"day": "周三", "hour": "20:00", "visits": 250},
      {"day": "周四", "hour": "8:00", "visits": 160},
      {"day": "周四", "hour": "12:00", "visits": 340},
      {"day": "周四", "hour": "16:00", "visits": 390},
      {"day": "周四", "hour": "20:00", "visits": 230},
      {"day": "周五", "hour": "8:00", "visits": 200},
      {"day": "周五", "hour": "12:00", "visits": 380},
      {"day": "周五", "hour": "16:00", "visits": 450},
      {"day": "周五", "hour": "20:00", "visits": 320},
      {"day": "周六", "hour": "8:00", "visits": 90},
      {"day": "周六", "hour": "12:00", "visits": 180},
      {"day": "周六", "hour": "16:00", "visits": 250},
      {"day": "周六", "hour": "20:00", "visits": 280},
      {"day": "周日", "hour": "8:00", "visits": 80},
      {"day": "周日", "hour": "12:00", "visits": 160},
      {"day": "周日", "hour": "16:00", "visits": 220},
      {"day": "周日", "hour": "20:00", "visits": 260}
    ]
  },
  "mark": {
    "type": "rect",
    "tooltip": true
  },
  "encoding": {
    "x": {
      "field": "hour",
      "type": "ordinal",
      "title": "时段",
      "axis": {"labelAngle": 0}
    },
    "y": {
      "field": "day",
      "type": "ordinal",
      "title": "星期",
      "sort": ["周一", "周二", "周三", "周四", "周五", "周六", "周日"]
    },
    "color": {
      "field": "visits",
      "type": "quantitative",
      "title": "访问量",
      "scale": {
        "scheme": "blues"
      },
      "legend": {
        "title": "访问量"
      }
    },
    "tooltip": [
      {"field": "day", "type": "ordinal", "title": "星期"},
      {"field": "hour", "type": "ordinal", "title": "时段"},
      {"field": "visits", "type": "quantitative", "title": "访问量"}
    ]
  },
  "width": 400,
  "height": 250
}
```

## 建议用处
1. **时间模式分析**: 展示一周内不同时段的活跃度
2. **相关性矩阵**: 显示多个变量之间的相关系数
3. **地理分布**: 展示不同地区的数据密度
4. **用户行为**: 分析用户在不同时间的行为模式
5. **销售热度**: 展示不同产品在不同时期的销量

## 使用技巧
1. **颜色方案**: 使用单色渐变（如 blues）或发散色（如 redblue）
2. **排序优化**: 合理排序 X/Y 轴，使模式更明显
3. **数值范围**: 使用 `scale.domain` 控制颜色映射范围
4. **网格间距**: 调整单元格大小，避免过于拥挤
5. **添加标签**: 对于小规模热力图，可叠加文本标签显示数值
