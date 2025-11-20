# 人口金字塔图 (Population Pyramid)

## 图表类型
Vega - Population Pyramid

## 使用场景
展示人口年龄性别分布、用户群体对比、资源分配结构等左右对称的对比数据，适合人口统计、用户画像、市场分析等场景。

## 主要特色
- 左右对称的镜像条形图，清晰对比两组数据
- 中间显示分类标签（年龄段、等级等）
- 支持交互式时间切换查看历史变化
- 使用 group 组织左右两侧图表结构

## 代码示例

### 示例: 用户年龄性别分布

```vega
{
  "$schema": "https://vega.github.io/schema/vega/v6.json",
  "description": "用户年龄性别分布金字塔图",
  "height": 400,
  "padding": 5,

  "signals": [
    {"name": "chartWidth", "value": 300},
    {"name": "chartPad", "value": 20},
    {"name": "width", "update": "2 * chartWidth + chartPad"}
  ],

  "data": [
    {
      "name": "users",
      "values": [
        {"age": "18-24", "sex": 1, "people": 1200},
        {"age": "25-34", "sex": 1, "people": 3500},
        {"age": "35-44", "sex": 1, "people": 2800},
        {"age": "45-54", "sex": 1, "people": 1500},
        {"age": "55-64", "sex": 1, "people": 800},
        {"age": "65+", "sex": 1, "people": 300},
        
        {"age": "18-24", "sex": 2, "people": 1000},
        {"age": "25-34", "sex": 2, "people": 3200},
        {"age": "35-44", "sex": 2, "people": 2500},
        {"age": "45-54", "sex": 2, "people": 1300},
        {"age": "55-64", "sex": 2, "people": 700},
        {"age": "65+", "sex": 2, "people": 250}
      ]
    },
    {
      "name": "males",
      "source": "users",
      "transform": [
        {"type": "filter", "expr": "datum.sex == 1"}
      ]
    },
    {
      "name": "females",
      "source": "users",
      "transform": [
        {"type": "filter", "expr": "datum.sex == 2"}
      ]
    },
    {
      "name": "ageGroups",
      "source": "users",
      "transform": [
        {"type": "aggregate", "groupby": ["age"]}
      ]
    }
  ],

  "scales": [
    {
      "name": "y",
      "type": "band",
      "range": [{"signal": "height"}, 0],
      "round": true,
      "domain": {"data": "ageGroups", "field": "age"}
    },
    {
      "name": "c",
      "type": "ordinal",
      "domain": [1, 2],
      "range": ["#5470c6", "#ee6666"]
    }
  ],

  "marks": [
    {
      "type": "text",
      "interactive": false,
      "from": {"data": "ageGroups"},
      "encode": {
        "enter": {
          "x": {"signal": "chartWidth + chartPad / 2"},
          "y": {"scale": "y", "field": "age", "band": 0.5},
          "text": {"field": "age"},
          "baseline": {"value": "middle"},
          "align": {"value": "center"},
          "fill": {"value": "#000"},
          "fontSize": {"value": 11}
        }
      }
    },
    {
      "type": "group",
      "encode": {
        "update": {
          "x": {"value": 0},
          "height": {"signal": "height"}
        }
      },
      "scales": [
        {
          "name": "x",
          "type": "linear",
          "range": [{"signal": "chartWidth"}, 0],
          "nice": true,
          "zero": true,
          "domain": {"data": "users", "field": "people"}
        }
      ],
      "axes": [
        {"orient": "bottom", "scale": "x", "format": "s", "title": "女性用户"}
      ],
      "marks": [
        {
          "type": "rect",
          "from": {"data": "females"},
          "encode": {
            "enter": {
              "x": {"scale": "x", "field": "people"},
              "x2": {"scale": "x", "value": 0},
              "y": {"scale": "y", "field": "age"},
              "height": {"scale": "y", "band": 1, "offset": -1},
              "fillOpacity": {"value": 0.6},
              "fill": {"scale": "c", "field": "sex"}
            }
          }
        }
      ]
    },
    {
      "type": "group",
      "encode": {
        "update": {
          "x": {"signal": "chartWidth + chartPad"},
          "height": {"signal": "height"}
        }
      },
      "scales": [
        {
          "name": "x",
          "type": "linear",
          "range": [0, {"signal": "chartWidth"}],
          "nice": true,
          "zero": true,
          "domain": {"data": "users", "field": "people"}
        }
      ],
      "axes": [
        {"orient": "bottom", "scale": "x", "format": "s", "title": "男性用户"}
      ],
      "marks": [
        {
          "type": "rect",
          "from": {"data": "males"},
          "encode": {
            "enter": {
              "x": {"scale": "x", "field": "people"},
              "x2": {"scale": "x", "value": 0},
              "y": {"scale": "y", "field": "age"},
              "height": {"scale": "y", "band": 1, "offset": -1},
              "fillOpacity": {"value": 0.6},
              "fill": {"scale": "c", "field": "sex"}
            }
          }
        }
      ]
    }
  ]
}
```

## 建议用处
- **人口统计**: 展示不同年龄段的男女人口分布
- **用户画像**: 分析产品用户的年龄性别结构
- **市场分析**: 对比不同区域或时期的用户群体
- **资源分配**: 展示人力、预算等资源的左右分布
- **需求对比**: 比较两组对称的数据分布（如收入支出）

## 使用技巧
- 使用两个独立的 `group` 分别绘制左右两侧图表
- 左侧比例尺 `range` 为反向 `[chartWidth, 0]`，实现镜像效果
- 中间文本标签使用 `chartWidth + chartPad / 2` 居中对齐
- `sex` 字段用于颜色区分（1=男性，2=女性）
- `band` 比例尺的 `offset: -1` 在条形间留出间隙
- 可添加 `year` 信号实现时间维度的交互切换
- 适合展示 5-15 个年龄段或等级分类
- 颜色建议使用对比色（蓝色 vs 红色）增强辨识度
