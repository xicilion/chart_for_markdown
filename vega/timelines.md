# 蛇形时间线图 (Serpentine Timeline)

## 图表类型
Vega - Serpentine Timeline

## 使用场景
以蛇形路径展示长时间跨度的事件序列，节省画布空间。适合历史事件回顾、企业发展历程、产品演化路线、技术变迁等场景。

## 主要特色
- 蛇形弯曲的时间轴，充分利用有限画布空间
- 自动计算弯曲路径上的坐标和角度
- 支持关键事件标注和悬停高亮
- 可调节弯曲幅度、段数、标签样式等参数

## 代码示例

### 示例: 企业发展历程

```vega
{
  "$schema": "https://vega.github.io/schema/vega/v6.json",
  "description": "蛇形时间线展示企业发展历程",
  "width": 300,
  "padding": 15,

  "signals": [
    {"name": "sH", "value": 125, "description": "弧形直径"},
    {"name": "sN", "value": 2.2, "description": "弧形段数"},
    {"name": "tC", "value": 21, "description": "刻度数量"},
    {"name": "mO", "value": 35, "description": "事件标签偏移"},
    {"name": "sT", "value": 5, "description": "线条粗细"},
    {"name": "labelsOnHover", "value": false},
    {"name": "sR0P", "value": 0},
    {"name": "sLP", "value": 1},
    {"name": "annotationStart", "value": ""},
    {"name": "annotationEnd", "value": "今天"},
    {"name": "includeArrows", "value": true},
    {"name": "domain", "init": "[2000, 2025]"},
    {"name": "sRange", "update": "[sR0P*width, sL*sLP]"},
    {"name": "annotations", "update": "{start: annotationStart || '', end: annotationEnd || ''}"},
    {"name": "sD", "update": "[2, 2]"},
    {"name": "reverse", "value": false},
    {"name": "sPct", "value": 1, "update": "sPct < 0.25 ? 0 : sPct < 0.75 ? 0.5 : 1"},
    {"name": "sW", "update": "sPct*width"},
    {"name": "sL", "update": "(sN+1)*sW+(sN)*sH*PI/2"},
    {"name": "sA", "update": "(sH*PI/2)"},
    {"name": "sWsA", "update": "(sW + sH*PI/2)"},
    {"name": "sDomain", "init": "domain || [+extent(pluck(data('dataset'), 'domain'))[0], +extent(pluck(data('dataset'), 'domain'))[1]]"},
    {
      "name": "hoverFocus", "value": null,
      "on": [
        {"events": {"type": "mouseover"}, "update": "isValid(datum) && isValid(datum['domain']) ? datum : null"},
        {"events": {"type": "mouseout"}, "update": "null"}
      ]
    },
    {"name": "height", "update": "extent(pluck(data('serpentine'), 'y'))[1]"},
    {"name": "originX", "update": "width / 2"},
    {"name": "originY", "update": "height / 2"}
  ],

  "scales": [
    {
      "name": "sS1", "type": "linear", "zero": false,
      "reverse": {"signal": "reverse"},
      "domain": {"signal": "sDomain"},
      "range": {"signal": "sRange"}
    }
  ],

  "data": [
    {
      "name": "dataset",
      "values": [
        {"domain": 2000, "label": "公司成立"},
        {"domain": 2003, "label": "首轮融资"},
        {"domain": 2007, "label": "产品上线"},
        {"domain": 2010, "label": "用户破百万"},
        {"domain": 2015, "label": "IPO上市"},
        {"domain": 2018, "label": "国际化扩张"},
        {"domain": 2022, "label": "战略转型"},
        {"domain": 2025, "label": "AI赋能"}
      ]
    },
    {
      "name": "serpentineDomain",
      "values": [{}],
      "transform": [
        {"type": "formula", "expr": "sequence(sDomain[0], sDomain[1], 0.1)", "as": "domain"},
        {"type": "flatten", "fields": ["domain"]}
      ]
    },
    {
      "name": "tickDomain",
      "values": [{}],
      "transform": [
        {"type": "formula", "expr": "sequence(1, tC+1, 1)", "as": "id"},
        {"type": "flatten", "fields": ["id"]},
        {
          "type": "formula",
          "expr": "datum['id'] === 1 ? sDomain[0] : datum['id'] === tC ? sDomain[1] : null",
          "as": "domain"
        },
        {
          "type": "formula",
          "expr": "round(isValid(datum['domain']) ? datum['domain'] : (sDomain[0] + (sDomain[1]-sDomain[0])*((datum['id']-1)/(tC-1))))",
          "as": "domain"
        },
        {"type": "project", "fields": ["domain"]}
      ]
    },
    {
      "name": "componentEncodings",
      "values": [
        {"category": "start"},
        {"category": "serpentine"},
        {"category": "milestone"},
        {"category": "tick"},
        {"category": "end"}
      ],
      "transform": [
        {
          "type": "formula",
          "expr": "datum['category'] === 'start' ? [sDomain[reverse ? 1 : 0]] : datum['category'] === 'serpentine' ? pluck(data('serpentineDomain'), 'domain') : datum['category'] === 'milestone' ? pluck(data('dataset'), 'domain') : datum['category']==='tick' ? pluck(data('tickDomain'), 'domain') : datum['category'] === 'end' ? [sDomain[reverse ? 0 : 1]] : null",
          "as": "domain"
        },
        {"type": "flatten", "fields": ["domain"]},
        {"type": "formula", "expr": "+datum['domain']", "as": "domain"},
        {"type": "formula", "expr": "scale('sS1', datum['domain'])", "as": "sK"},
        {"type": "formula", "expr": "floor(datum['sK'] / (sW + sH*PI/2))", "as": "i"},
        {"type": "formula", "expr": "datum['sK'] % (sW + sH*PI/2)", "as": "r"},
        {"type": "formula", "expr": "(datum['r'] - sW)/(sH/2)", "as": "alpha"},
        {
          "type": "formula",
          "expr": "(((datum['i']+1)*sWsA)-sA) >= datum['sK'] ? 'straight' : 'arc'",
          "as": "type"
        },
        {
          "type": "formula",
          "expr": "(datum['i']%2 == 0) ? min(datum['r'], sW) : max(sW-datum['r'], 0)",
          "as": "xStraight"
        },
        {
          "type": "formula",
          "expr": "datum['type'] === 'straight' ? datum['xStraight'] : datum['xStraight'] + (datum['i']%2 == 0 ? sin(datum['alpha'])*sH/2 : -sin(datum['alpha'])*sH/2)",
          "as": "x"
        },
        {
          "type": "formula",
          "expr": "datum['type'] === 'straight' ? datum['i']*sH : (datum['i']*sH) + (1 - cos(datum['alpha']))*sH/2",
          "as": "y"
        },
        {
          "type": "formula",
          "expr": "datum['type'] === 'straight' ? null : datum['i']%2===0 ? 'right' : 'left'",
          "as": "side"
        },
        {
          "type": "formula",
          "expr": "datum['type'] === 'straight' ? 0 : (datum['side'] === 'left' ? -1 : 1) * datum['alpha']*(180/PI) + (datum['alpha'] < PI/2 ? 0 : 180)",
          "as": "labelAngle"
        },
        {"type": "formula", "expr": "datum['i']%2===0 ? '→' : '←'", "as": "direction"}
      ]
    },
    {
      "name": "serpentine",
      "source": "componentEncodings",
      "transform": [{"type": "filter", "expr": "datum['category'] === 'serpentine'"}]
    },
    {
      "name": "ticks",
      "source": "componentEncodings",
      "transform": [
        {"type": "filter", "expr": "datum['category'] === 'tick'"},
        {
          "type": "formula",
          "expr": "!isValid(datum['side']) ? 12 : datum['side'] === 'right' ? (round(datum['alpha']*(180/PI)) >= 90 ? -12 : 20) : (round(datum['alpha']*(180/PI)) > 89 ? -12 : 20)",
          "as": "dy"
        }
      ]
    },
    {
      "name": "domain_extent",
      "source": "componentEncodings",
      "transform": [
        {"type": "filter", "expr": "datum['category'] === 'start' || datum['category'] === 'end'"},
        {
          "type": "formula",
          "expr": "datum['category'] === 'start' ? 'right' : datum['direction'] === '←' && datum['type'] === 'straight' ? 'right' : datum['side'] === 'left' ? 'right' : 'left'",
          "as": "align"
        },
        {
          "type": "formula",
          "expr": "datum['category'] === 'start' ? -15 : datum['direction'] === '←' && datum['type'] === 'straight' ? -15 : datum['side'] === 'left' ? -15 : 15",
          "as": "dx"
        }
      ]
    },
    {
      "name": "segment_ends",
      "source": "componentEncodings",
      "transform": [
        {"type": "filter", "expr": "includeArrows && datum['category'] === 'serpentine'"},
        {
          "type": "joinaggregate",
          "fields": ["domain", "domain"],
          "ops": ["min", "max"],
          "groupby": ["i"],
          "as": ["minDomain", "maxDomain"]
        },
        {"type": "filter", "expr": "datum['domain'] === (reverse ? datum['maxDomain'] : datum['minDomain'])"}
      ]
    },
    {
      "name": "milestones",
      "source": "componentEncodings",
      "transform": [
        {"type": "filter", "expr": "datum['category'] === 'milestone'"},
        {
          "type": "lookup",
          "key": "domain",
          "from": "dataset",
          "fields": ["domain"],
          "values": ["label"]
        },
        {
          "type": "formula",
          "expr": "!isValid(datum['side']) ? -(mO) : datum['side'] === 'right' ? (round(datum['alpha']*(180/PI)) >= 90 ? 1 : -0.5) * (mO+3.5) : (round(datum['alpha']*(180/PI)) > 89 ? 1 : -0.5) * (mO+3.5)",
          "as": "dy"
        }
      ]
    }
  ],

  "marks": [
    {
      "type": "group",
      "marks": [
        {
          "name": "annotations",
          "from": {"data": "domain_extent"},
          "type": "text",
          "interactive": false,
          "encode": {
            "update": {
              "x": {"field": "x"},
              "y": {"field": "y"},
              "text": {"signal": "datum['category'] === 'start' ? annotations['start'] : annotations['end']"},
              "fontSize": {"value": 10},
              "baseline": {"value": "middle"},
              "align": {"field": "align"},
              "angle": {"field": "labelAngle"},
              "dx": {"field": "dx"},
              "dy": {"value": 1},
              "fill": {"value": "gray"}
            }
          }
        },
        {
          "name": "serpentine_line",
          "type": "line",
          "from": {"data": "serpentine"},
          "interactive": false,
          "encode": {
            "update": {
              "x": {"field": "x"},
              "y": {"field": "y"},
              "strokeDash": {"signal": "sD"},
              "stroke": {"value": "#888"},
              "strokeWidth": {"signal": "sT"}
            }
          }
        },
        {
          "name": "arrow_marks",
          "type": "text",
          "from": {"data": "segment_ends"},
          "interactive": false,
          "encode": {
            "update": {
              "x": {"field": "x"},
              "y": {"field": "y"},
              "dy": {"value": 1},
              "text": {"value": "➤"},
              "fontSize": {"value": 18},
              "fill": {"value": "#000"},
              "stroke": {"value": "#fff"},
              "strokeWidth": {"value": 1},
              "angle": {"signal": "datum['direction'] === '→' ? 0 : 180"},
              "align": {"value": "center"},
              "baseline": {"value": "middle"}
            }
          }
        },
        {
          "name": "tick_marks",
          "from": {"data": "ticks"},
          "type": "text",
          "interactive": false,
          "encode": {
            "update": {
              "x": {"field": "x"},
              "y": {"field": "y"},
              "dy": {"value": 2.5},
              "text": {"value": "|"},
              "fontSize": {"value": 7},
              "fill": {"value": "#000"},
              "angle": {"field": "labelAngle"},
              "align": {"value": "center"},
              "baseline": {"signal": "datum['type'] === 'straight' ? 'top' : 'bottom'"}
            }
          }
        },
        {
          "name": "tick_labels",
          "from": {"data": "ticks"},
          "type": "text",
          "interactive": false,
          "encode": {
            "update": {
              "x": {"field": "x"},
              "y": {"field": "y"},
              "dy": {"field": "dy"},
              "text": {"field": "domain"},
              "fontSize": {"value": 10},
              "fill": {"value": "#000"},
              "align": {"value": "center"},
              "angle": {"field": "labelAngle"},
              "baseline": {"signal": "datum['type'] === 'straight' ? 'top' : 'bottom'"}
            }
          }
        }
      ]
    },
    {
      "name": "milestone_markers",
      "from": {"data": "milestones"},
      "type": "symbol",
      "interactive": true,
      "encode": {
        "update": {
          "x": {"field": "x"},
          "y": {"field": "y"},
          "size": {"signal": "labelsOnHover && isValid(hoverFocus) && datum['label'] === hoverFocus['label'] ? 200 : 150"},
          "fill": {"signal": "labelsOnHover ? isValid(hoverFocus) && datum['label'] === hoverFocus['label'] ? 'firebrick' : '#e4b3b4' : 'firebrick'"},
          "stroke": {"signal": "labelsOnHover ? isValid(hoverFocus) && datum['label'] === hoverFocus['label'] ? '#fff' : 'firebrick' : '#fff'"},
          "strokeWidth": {"signal": "labelsOnHover ? 1 : 2"},
          "cursor": {"signal": "labelsOnHover ? 'pointer' : 'default'"}
        }
      }
    },
    {
      "name": "milestone_labels",
      "from": {"data": "milestones"},
      "type": "text",
      "interactive": false,
      "encode": {
        "update": {
          "x": {"field": "x"},
          "y": {"field": "y"},
          "dy": {"field": "dy"},
          "text": {"signal": "datum['domain'] + ' - ' + datum['label']"},
          "fontSize": {"value": 10},
          "fill": {"value": "firebrick"},
          "angle": {"field": "labelAngle"},
          "align": {"value": "center"},
          "baseline": {"signal": "datum['type'] === 'straight' ? 'top' : 'bottom'"},
          "opacity": {"signal": "isValid(hoverFocus) && datum['label'] === hoverFocus['label'] ? 1 : labelsOnHover ? 0 : 1"}
        }
      }
    }
  ]
}
```

## 建议用处
- **企业发展**: 展示公司从创立到现在的重要里程碑
- **产品演化**: 可视化产品从诞生到成熟的关键版本
- **历史事件**: 展示历史时期的重大事件序列
- **技术变迁**: 展示技术栈或框架的演进历程
- **个人履历**: 展示职业生涯的关键节点

## 使用技巧
- `sN` 控制弯曲段数（2.2 表示约2个完整弯曲）
- `sH` 控制弯曲的弧形直径，数值越大弯曲越明显
- `sT` 控制时间线的粗细
- 蛇形布局通过复杂的数学变换计算每个点的 x、y 坐标和旋转角度
- 关键事件用红色标记，支持悬停高亮（`labelsOnHover`）
- 箭头自动指示时间流向（从左到右，从右到左交替）
- 适合展示 20-100 年跨度的长时间序列
- 相比直线时间轴，蛇形布局节省 60-80% 的画布宽度
- 刻度标签会根据位置自动调整角度，保持可读性
