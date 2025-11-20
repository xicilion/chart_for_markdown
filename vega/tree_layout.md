# 树形布局 (Tree Layout)

## 图表类型
Vega - Tree Layout

## 使用场景
展示层级结构的节点-链接图，适合组织架构、文件目录、分类体系、决策树等场景。

## 主要特色
- 自动计算树形布局（tidy 或 cluster 模式）
- 支持多种连线样式（直线、曲线、对角线、正交线）
- 清晰展示父子关系和层级深度
- 可配置节点间距和标签显示

## 代码示例

### 示例: 组织架构树

```vega
{
  "$schema": "https://vega.github.io/schema/vega/v6.json",
  "description": "组织架构层级树形图",
  "width": 600,
  "height": 500,
  "padding": 5,

  "signals": [
    {
      "name": "labels", "value": true,
      "bind": {"input": "checkbox"}
    },
    {
      "name": "layout", "value": "tidy",
      "bind": {"input": "radio", "options": ["tidy", "cluster"]}
    },
    {
      "name": "links", "value": "diagonal",
      "bind": {
        "input": "select",
        "options": ["line", "curve", "diagonal", "orthogonal"]
      }
    }
  ],

  "data": [
    {
      "name": "tree",
      "values": [
        {"id": "ceo", "parent": null, "name": "CEO"},
        
        {"id": "cto", "parent": "ceo", "name": "CTO"},
        {"id": "cto.backend", "parent": "cto", "name": "后端团队"},
        {"id": "cto.backend.api", "parent": "cto.backend", "name": "API开发"},
        {"id": "cto.backend.db", "parent": "cto.backend", "name": "数据库"},
        {"id": "cto.frontend", "parent": "cto", "name": "前端团队"},
        {"id": "cto.frontend.web", "parent": "cto.frontend", "name": "Web开发"},
        {"id": "cto.frontend.mobile", "parent": "cto.frontend", "name": "移动端"},
        {"id": "cto.qa", "parent": "cto", "name": "测试团队"},
        
        {"id": "cpo", "parent": "ceo", "name": "CPO"},
        {"id": "cpo.product", "parent": "cpo", "name": "产品经理"},
        {"id": "cpo.design", "parent": "cpo", "name": "设计团队"},
        {"id": "cpo.ux", "parent": "cpo.design", "name": "UX设计"},
        {"id": "cpo.ui", "parent": "cpo.design", "name": "UI设计"},
        
        {"id": "coo", "parent": "ceo", "name": "COO"},
        {"id": "coo.sales", "parent": "coo", "name": "销售部"},
        {"id": "coo.marketing", "parent": "coo", "name": "市场部"},
        {"id": "coo.support", "parent": "coo", "name": "客服部"}
      ],
      "transform": [
        {
          "type": "stratify",
          "key": "id",
          "parentKey": "parent"
        },
        {
          "type": "tree",
          "method": {"signal": "layout"},
          "size": [{"signal": "height"}, {"signal": "width - 100"}],
          "as": ["y", "x", "depth", "children"]
        }
      ]
    },
    {
      "name": "links",
      "source": "tree",
      "transform": [
        { "type": "treelinks" },
        {
          "type": "linkpath",
          "orient": "horizontal",
          "shape": {"signal": "links"}
        }
      ]
    }
  ],

  "scales": [
    {
      "name": "color",
      "type": "linear",
      "range": {"scheme": "blues"},
      "domain": {"data": "tree", "field": "depth"},
      "zero": true
    }
  ],

  "marks": [
    {
      "type": "path",
      "from": {"data": "links"},
      "encode": {
        "update": {
          "path": {"field": "path"},
          "stroke": {"value": "#ccc"},
          "strokeWidth": {"value": 1.5}
        }
      }
    },
    {
      "type": "symbol",
      "from": {"data": "tree"},
      "encode": {
        "enter": {
          "size": {"value": 150},
          "stroke": {"value": "#fff"},
          "strokeWidth": {"value": 1.5}
        },
        "update": {
          "x": {"field": "x"},
          "y": {"field": "y"},
          "fill": {"scale": "color", "field": "depth"}
        }
      }
    },
    {
      "type": "text",
      "from": {"data": "tree"},
      "encode": {
        "enter": {
          "text": {"field": "name"},
          "fontSize": {"value": 10},
          "baseline": {"value": "middle"},
          "fontWeight": {"value": "bold"}
        },
        "update": {
          "x": {"field": "x"},
          "y": {"field": "y"},
          "dx": {"signal": "datum.children ? -10 : 10"},
          "align": {"signal": "datum.children ? 'right' : 'left'"},
          "opacity": {"signal": "labels ? 1 : 0"}
        }
      }
    }
  ]
}
```

## 建议用处
- **组织架构**: 展示公司部门和人员的层级关系
- **文件系统**: 可视化文件目录结构
- **分类体系**: 展示产品分类、知识分类等树形结构
- **决策树**: 展示决策流程和分支逻辑
- **技术架构**: 展示系统模块的层级依赖关系

## 使用技巧
- `layout` 可选 `tidy`（紧凑布局）或 `cluster`（等距布局）
- `links` 连线样式可选 `diagonal`（对角线）、`orthogonal`（直角）、`curve`（曲线）、`line`（直线）
- 使用 `stratify` 转换将扁平数据转为树形结构
- 节点颜色可按深度渐变，便于识别层级
- 标签位置根据是否有子节点自动调整（左对齐或右对齐）
- 适合 3-5 层的层级结构，太深会难以阅读
