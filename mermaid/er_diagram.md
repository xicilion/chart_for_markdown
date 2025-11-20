# ER 图 (Entity-Relationship Diagram)

## 图表类型
Mermaid ER 图（实体关系图）

## 用途
展示数据库实体（表）之间的关系，用于数据库设计、系统架构说明，清晰表达数据模型和业务规则。

## 关键特性
- 使用 `erDiagram` 关键字
- 支持实体定义和属性描述
- 使用关系符号表示实体间关联（一对一、一对多、多对多）
- 支持添加关系说明文字

## Mermaid 代码

```mermaid
erDiagram
    USER ||--o{ CARD : creates
    USER {
        int id PK
        string name
        string email
        string phone
        datetime created_at
    }
    
    CARD ||--o{ VISIT : receives
    CARD {
        int id PK
        int user_id FK
        string title
        string industry
        string description
        string logo_url
        datetime created_at
        datetime updated_at
    }
    
    VISIT {
        int id PK
        int card_id FK
        string visitor_ip
        string country
        string device
        datetime visit_time
    }
    
    CARD ||--o{ CHAT : has
    CHAT {
        int id PK
        int card_id FK
        string question
        string answer
        string language
        datetime chat_time
    }
    
    USER ||--o{ ORDER : places
    ORDER {
        int id PK
        int user_id FK
        string product_type
        decimal amount
        string status
        datetime order_time
    }
    
    SERVICE_PROVIDER ||--o{ ORDER : fulfills
    SERVICE_PROVIDER {
        int id PK
        string company_name
        string service_type
        string country
        int rating
        datetime join_date
    }
```

## 关系符号说明

| 符号 | 含义 | 示例 |
|-----|------|------|
| `\|\|--\|\|` | 一对一 | 一个用户对应一个配置文件 |
| `\|\|--o{` | 一对多 | 一个用户创建多张名片 |
| `}o--o{` | 多对多 | 多个用户收藏多个服务商 |
| `\|\|--o\|` | 一对零或一 | 一个订单对应零或一个发票 |

## 建议用处
- **数据库设计**：设计关系型数据库的表结构和外键关系
- **系统分析**：理解业务实体和数据流转关系
- **技术文档**：为开发团队提供清晰的数据模型说明
- **需求评审**：与产品、业务团队沟通数据结构
- **重构规划**：分析现有系统的数据依赖关系

## 使用技巧
- **主键标识**：使用 `PK` 标注主键，`FK` 标注外键
- **数据类型**：明确每个字段的数据类型（int, string, datetime 等）
- **关系清晰**：使用合适的关系符号，避免歧义
- **命名规范**：实体名大写，字段名小写，使用下划线分隔
- **适度简化**：只展示核心实体和关键字段，避免过于复杂

