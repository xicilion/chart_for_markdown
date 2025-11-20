# 流程图 (Flowchart)

## 图表类型
Mermaid 流程图

## 用途
展示业务流程、决策逻辑、系统工作流程等，清晰表达步骤之间的先后顺序和条件分支。

## 关键特性
- 使用 `graph` 或 `flowchart` 关键字
- 支持多种节点形状：矩形 `[]`、菱形 `{}`、圆角矩形 `()`、圆形 `(())`
- 支持条件分支和循环逻辑
- 箭头可添加文字说明
- 支持 TB（上下）、LR（左右）等布局方向

## Mermaid 代码

```mermaid
flowchart TB
    Start([开始]) --> Input[用户输入数据]
    Input --> Validate{数据验证}
    
    Validate -->|有效| Process[处理数据]
    Validate -->|无效| Error[显示错误信息]
    
    Error --> Input
    
    Process --> Save{保存成功?}
    
    Save -->|是| Success[显示成功消息]
    Save -->|否| Retry{重试次数<3?}
    
    Retry -->|是| Process
    Retry -->|否| Failed[保存失败]
    
    Success --> End([结束])
    Failed --> End
    
    style Start fill:#e1f5e1
    style End fill:#ffe1e1
    style Error fill:#fff4e1
    style Failed fill:#ffe1e1
    style Success fill:#e1f5e1
```

## 建议用处
- **业务流程**: 订单处理、审批流程、客户服务流程
- **算法逻辑**: 排序算法、搜索算法的步骤说明
- **系统架构**: 请求处理流程、数据流向
- **决策树**: 问题诊断、故障排查步骤
- **用户旅程**: 用户注册、购物、支付流程

## 使用技巧
- **节点命名**: 使用简洁明了的动词短语
- **条件分支**: 菱形节点表示判断，箭头标注条件
- **颜色标注**: 使用 `style` 为关键节点添加背景色
- **布局方向**: `TB`（上到下）适合纵向流程，`LR`（左到右）适合横向
- **避免交叉**: 合理安排节点位置，减少连线交叉
