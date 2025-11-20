# 直方图 (Histogram)

## 图表类型
Vega-Lite 直方图

## 用途
展示数据的分布情况，通过将连续数据分组到区间（bins）中，显示每个区间的频数，适合分析数据分布、发现异常值等。

## 关键特性
- **自动分箱**: 使用 `bin: true` 自动将数据分组
- **频数统计**: 自动计算每个区间的数量
- **分布可视化**: 直观展示数据的集中趋势和离散程度
- **可定制区间**: 支持自定义分箱参数

## 代码示例

```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": {
    "text": "用户年龄分布直方图",
    "fontSize": 16,
    "fontWeight": "bold"
  },
  "data": {
    "values": [
      {"age": 18}, {"age": 22}, {"age": 25}, {"age": 28}, {"age": 30},
      {"age": 32}, {"age": 35}, {"age": 38}, {"age": 40}, {"age": 42},
      {"age": 45}, {"age": 48}, {"age": 50}, {"age": 52}, {"age": 55},
      {"age": 19}, {"age": 23}, {"age": 26}, {"age": 29}, {"age": 31},
      {"age": 33}, {"age": 36}, {"age": 39}, {"age": 41}, {"age": 43},
      {"age": 46}, {"age": 49}, {"age": 51}, {"age": 53}, {"age": 56},
      {"age": 20}, {"age": 24}, {"age": 27}, {"age": 30}, {"age": 34},
      {"age": 37}, {"age": 40}, {"age": 44}, {"age": 47}, {"age": 50}
    ]
  },
  "mark": {
    "type": "bar",
    "tooltip": true,
    "cornerRadius": 2
  },
  "encoding": {
    "x": {
      "field": "age",
      "type": "quantitative",
      "bin": {"maxbins": 10},
      "title": "年龄段",
      "axis": {"labelAngle": 0}
    },
    "y": {
      "aggregate": "count",
      "type": "quantitative",
      "title": "人数"
    },
    "color": {
      "aggregate": "count",
      "type": "quantitative",
      "scale": {"range": ["#e1f5fe", "#0277bd"]},
      "legend": null
    }
  },
  "width": 500,
  "height": 300
}
```

## 建议用处
1. **数据分布分析**: 查看数据的集中趋势和离散程度
2. **异常值检测**: 识别数据中的离群点和异常分布
3. **用户画像**: 分析用户年龄、收入等特征的分布
4. **质量控制**: 检查产品尺寸、重量等指标的分布
5. **性能分析**: 展示响应时间、加载速度等性能指标分布

## 使用技巧
1. **分箱数量**: 使用 `maxbins` 控制区间数量，通常 10-20 个为宜
2. **自定义区间**: 可使用 `bin: {step: 5}` 设置固定区间宽度
3. **颜色映射**: 使用颜色深浅表示频数高低，增强视觉效果
4. **轴标签**: 清晰标注 X 轴的数值范围和 Y 轴的含义
5. **数据预处理**: 对于极度偏斜的数据，考虑对数变换
