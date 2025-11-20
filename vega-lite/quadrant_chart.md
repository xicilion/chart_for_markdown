# 象限图 (Quadrant Chart)

## 图表类型
Vega-Lite - Quadrant Chart

## 使用场景
通过将数据空间划分为四个象限，进行战略分析、优先级排序和分类决策。常用于产品定位、项目优先级、竞争分析等场景。

## 主要特色
- 基于两个关键维度将数据点分布在四个象限中
- 使用参考线明确划分象限边界
- 通过颜色区分不同象限的战略意义
- 气泡大小可表示第三维度（如规模、影响力）
- 支持动态阈值设置（如均值、中位数、固定值）

## 代码示例

### 示例 1: 产品竞争力分析

```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": "产品竞争力象限分析",
  "width": 500,
  "height": 400,
  "layer": [
    {
      "data": {"values": [{}]},
      "mark": {"type": "rule", "strokeWidth": 1, "strokeDash": [4, 4], "color": "#666"},
      "encoding": {
        "x": {"datum": 0}
      }
    },
    {
      "data": {"values": [{}]},
      "mark": {"type": "rule", "strokeWidth": 1, "strokeDash": [4, 4], "color": "#666"},
      "encoding": {
        "y": {"datum": 0}
      }
    },
    {
      "data": {
        "values": [
          {"产品": "产品A", "收益": 70, "成本": -80, "市场规模": 5000, "象限": "明星产品"},
          {"产品": "产品B", "收益": 50, "成本": -60, "市场规模": 3000, "象限": "明星产品"},
          {"产品": "产品C", "收益": 60, "成本": 30, "市场规模": 4000, "象限": "问题产品"},
          {"产品": "产品D", "收益": -40, "成本": -70, "市场规模": 1500, "象限": "瘦狗产品"},
          {"产品": "产品E", "收益": -50, "成本": 40, "市场规模": 800, "象限": "现金牛"},
          {"产品": "产品F", "收益": 80, "成本": 20, "市场规模": 6000, "象限": "问题产品"}
        ]
      },
      "mark": {
        "type": "point",
        "filled": true,
        "opacity": 0.8
      },
      "encoding": {
        "x": {
          "field": "成本",
          "type": "quantitative",
          "scale": {"domain": [-100, 100]},
          "axis": {"title": "← 低成本    高成本 →"}
        },
        "y": {
          "field": "收益",
          "type": "quantitative",
          "scale": {"domain": [-100, 100]},
          "axis": {"title": "收益增长 →"}
        },
        "size": {
          "field": "市场规模",
          "type": "quantitative",
          "scale": {"range": [200, 2000]},
          "legend": {"title": "市场规模"}
        },
        "color": {
          "field": "象限",
          "type": "nominal",
          "scale": {
            "domain": ["明星产品", "问题产品", "瘦狗产品", "现金牛"],
            "range": ["#22c55e", "#f59e0b", "#ef4444", "#3b82f6"]
          },
          "legend": {"title": "产品定位"}
        },
        "tooltip": [
          {"field": "产品"},
          {"field": "收益"},
          {"field": "成本"},
          {"field": "市场规模", "format": ","},
          {"field": "象限"}
        ]
      }
    }
  ]
}
```

### 示例 2: 项目优先级矩阵

```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": "项目优先级象限分析",
  "width": 500,
  "height": 400,
  "layer": [
    {
      "data": {"values": [{}]},
      "mark": {"type": "rule", "strokeWidth": 2, "color": "#999"},
      "encoding": {"x": {"datum": 0}}
    },
    {
      "data": {"values": [{}]},
      "mark": {"type": "rule", "strokeWidth": 2, "color": "#999"},
      "encoding": {"y": {"datum": 0}}
    },
    {
      "data": {
        "values": [
          {"项目": "AI平台升级", "收益": 80, "风险": -60, "投入": 500, "优先级": "高收益低风险"},
          {"项目": "数据中台", "收益": 60, "风险": -80, "投入": 800, "优先级": "高收益低风险"},
          {"项目": "用户体验优化", "收益": 40, "风险": 40, "投入": 200, "优先级": "低收益高风险"},
          {"项目": "技术债务清理", "收益": 20, "风险": 60, "投入": 300, "优先级": "低收益高风险"},
          {"项目": "监控告警", "收益": -40, "风险": -80, "投入": 150, "优先级": "低收益低风险"},
          {"项目": "日志系统", "收益": -20, "风险": -40, "投入": 100, "优先级": "低收益低风险"},
          {"项目": "文档更新", "收益": -60, "风险": 80, "投入": 50, "优先级": "低收益高风险"}
        ]
      },
      "mark": {
        "type": "circle",
        "opacity": 0.7
      },
      "encoding": {
        "x": {
          "field": "风险",
          "type": "quantitative",
          "scale": {"domain": [-100, 100]},
          "axis": {"title": "← 低风险    高风险 →"}
        },
        "y": {
          "field": "收益",
          "type": "quantitative",
          "scale": {"domain": [-100, 100]},
          "axis": {"title": "预期收益 →"}
        },
        "size": {
          "field": "投入",
          "type": "quantitative",
          "scale": {"range": [150, 1500]},
          "legend": {"title": "投入（人天）"}
        },
        "color": {
          "field": "优先级",
          "type": "nominal",
          "scale": {
            "domain": ["高收益低风险", "高收益高风险", "低收益低风险", "低收益高风险"],
            "range": ["#22c55e", "#f59e0b", "#3b82f6", "#ef4444"]
          },
          "legend": {"title": "优先级"}
        },
        "tooltip": [
          {"field": "项目"},
          {"field": "收益", "title": "预期收益"},
          {"field": "风险", "title": "项目风险"},
          {"field": "投入", "title": "投入（人天）"},
          {"field": "优先级"}
        ]
      }
    }
  ]
}
```

### 示例 3: 客户价值分层

```vega-lite
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "title": "客户价值象限分析",
  "width": 500,
  "height": 400,
  "layer": [
    {
      "data": {"values": [{}]},
      "mark": {"type": "rule", "strokeWidth": 1.5, "strokeDash": [6, 3], "color": "#888"},
      "encoding": {"x": {"datum": 0}}
    },
    {
      "data": {"values": [{}]},
      "mark": {"type": "rule", "strokeWidth": 1.5, "strokeDash": [6, 3], "color": "#888"},
      "encoding": {"y": {"datum": 0}}
    },
    {
      "data": {
        "values": [
          {"客户": "A公司", "价值": 70, "流失率": -80, "客户数": 50, "类型": "核心客户"},
          {"客户": "B公司", "价值": 60, "流失率": -70, "客户数": 30, "类型": "核心客户"},
          {"客户": "C公司", "价值": 50, "流失率": 30, "客户数": 200, "类型": "风险客户"},
          {"客户": "D公司", "价值": 80, "流失率": 20, "客户数": 150, "类型": "风险客户"},
          {"客户": "E公司", "价值": -40, "流失率": -60, "客户数": 20, "类型": "低价值客户"},
          {"客户": "F公司", "价值": -50, "流失率": -80, "客户数": 15, "类型": "低价值客户"},
          {"客户": "G公司", "价值": -60, "流失率": 50, "客户数": 500, "类型": "待淘汰客户"}
        ]
      },
      "mark": {
        "type": "point",
        "filled": true,
        "opacity": 0.75
      },
      "encoding": {
        "x": {
          "field": "流失率",
          "type": "quantitative",
          "scale": {"domain": [-100, 100]},
          "axis": {"title": "← 低流失率    高流失率 →"}
        },
        "y": {
          "field": "价值",
          "type": "quantitative",
          "scale": {"domain": [-100, 100]},
          "axis": {"title": "客户价值 →"}
        },
        "size": {
          "field": "客户数",
          "type": "quantitative",
          "scale": {"range": [150, 2000]},
          "legend": {"title": "客户数量"}
        },
        "color": {
          "field": "类型",
          "type": "nominal",
          "scale": {
            "domain": ["核心客户", "风险客户", "低价值客户", "待淘汰客户"],
            "range": ["#22c55e", "#f59e0b", "#3b82f6", "#ef4444"]
          },
          "legend": {"title": "客户类型"}
        },
        "tooltip": [
          {"field": "客户"},
          {"field": "价值"},
          {"field": "流失率"},
          {"field": "客户数"},
          {"field": "类型"}
        ]
      }
    }
  ]
}
```

## 建议用处
- **战略分析**: BCG矩阵、安索夫矩阵等经典战略分析工具
- **项目管理**: 优先级排序（价值-紧急度、收益-成本等）
- **产品决策**: 产品定位、功能规划、竞争分析
- **客户管理**: RFM分析、客户分层、用户画像
- **风险评估**: 风险-收益分析、概率-影响矩阵

## 使用技巧
- 使用 `layer` 组合参考线和散点图，参考线用 `rule` 类型
- 参考线位置使用 `datum` 指定固定值（如 0 表示中心点）
- 象限分界线可用虚线样式 `strokeDash: [4, 4]` 增强可读性
- 颜色要有明确语义：绿色（优势）、红色（劣势/紧急）、蓝色（潜力）、灰色（低优先级）
- 气泡大小表示第三维度（规模、影响力、成本等）
- 坐标轴范围建议使用 `domain: [-100, 100]` 等标准化区间，以0为中心
- 添加完整的图例和 tooltip，帮助理解各象限含义