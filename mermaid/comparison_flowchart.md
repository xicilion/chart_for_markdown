# 对比流程图 (Comparison Flowchart)

## 图表类型
Mermaid 分组流程图（Subgraph）

## 用途
通过子图（subgraph）将相关流程分组，适合展示新旧方案对比、不同模式对比、系统架构分层等场景。

## 关键特性
- 使用 `subgraph` 创建逻辑分组
- 支持子图间的连接关系
- 可为不同子图设置不同样式
- 适合并列对比展示

## Mermaid 代码

```mermaid
flowchart LR
    subgraph 传统方案["❌ 传统方案（效率低）"]
        direction TB
        A1["人工处理"] -->|耗时长| A2["线下审批"]
        A2 -->|易出错| A3["纸质存档"]
    end
    
    subgraph 数字化方案["✅ 数字化方案（高效）"]
        direction TB
        B1["自动化处理"] --> B2["在线审批"]
        B2 --> B3["电子存档"]
        B3 --> B4["数据分析"]
    end
    
    传统方案 -.升级转型.-> 数字化方案
    
    style A1 fill:#ffcccc,stroke:#ff0000,stroke-width:2px
    style A2 fill:#ffcccc,stroke:#ff0000,stroke-width:2px
    style A3 fill:#ffcccc,stroke:#ff0000,stroke-width:2px
    style B1 fill:#ccffcc,stroke:#00cc00,stroke-width:2px
    style B2 fill:#ccffcc,stroke:#00cc00,stroke-width:2px
    style B3 fill:#ccffcc,stroke:#00cc00,stroke-width:2px
    style B4 fill:#ccffcc,stroke:#00cc00,stroke-width:2px
```

## 建议用处
- **方案对比**: 新旧方案、技术选型的并列对比
- **系统架构**: 分层架构、微服务模块划分
- **流程优化**: Before/After 流程对比展示
- **模式对比**: 不同业务模式的差异展示
- **组织架构**: 部门分组、团队结构

## 使用技巧
- **子图方向**: 在 `subgraph` 内使用 `direction TB/LR` 控制内部方向
- **子图标题**: 可在标题中使用 emoji 和特殊符号增强表达
- **样式统一**: 同类节点使用相同颜色，便于视觉识别
- **连接关系**: 子图间用虚线 `-.->` 表示演进、转换关系
- **边框颜色**: 使用 `stroke` 属性为关键节点添加醒目边框
