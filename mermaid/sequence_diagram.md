# 序列图（时序图）

## 图表类型
Mermaid 序列图 (sequenceDiagram)

## 适用场景
- API 调用流程展示
- 系统交互设计
- 业务流程说明
- 用户操作流程
- 微服务通信
- 审批流程（带条件分支）
- 错误处理流程
- 登录认证流程

## 核心特性
1. **时序性**：按时间顺序展示交互过程
2. **参与者**：清晰标识各个参与方
3. **消息传递**：展示同步/异步调用
4. **条件分支**：支持 alt/opt/loop 等逻辑
5. **生命周期**：可视化对象的激活状态

## 示例 1：基础 API 调用

```mermaid
sequenceDiagram
    participant 用户
    participant 前端
    participant 后端
    participant 数据库

    用户->>前端: 点击登录
    前端->>后端: POST /api/login
    后端->>数据库: 查询用户信息
    数据库-->>后端: 返回用户数据
    后端-->>前端: 返回 Token
    前端-->>用户: 跳转首页
```

## 示例 2：带条件判断的审批流程

```mermaid
sequenceDiagram
    participant 员工
    participant 系统
    participant 主管
    participant 总监
    participant HR

    员工->>系统: 提交请假申请
    系统->>主管: 发送审批通知
    
    alt 请假天数 ≤ 3天
        主管->>系统: 直接批准
        系统->>员工: 审批通过通知
    else 请假天数 > 3天
        主管->>系统: 初审通过
        系统->>总监: 发送二级审批
        
        alt 总监批准
            总监->>系统: 审批通过
            系统->>HR: 备案通知
            HR->>系统: 确认备案
            系统->>员工: 审批通过通知
        else 总监拒绝
            总监->>系统: 审批拒绝
            系统->>员工: 审批拒绝通知
        end
    end
```

## 示例 3：异步处理与循环

```mermaid
sequenceDiagram
    participant 用户
    participant 前端
    participant 后端
    participant 队列
    participant Worker

    用户->>前端: 上传大文件
    前端->>后端: 发送文件
    
    后端->>队列: 推送处理任务
    后端-->>前端: 返回任务ID
    前端-->>用户: 显示"处理中"
    
    loop 轮询任务状态
        前端->>后端: 查询任务状态
        后端-->>前端: 返回进度
        前端-->>用户: 更新进度条
    end
    
    队列->>Worker: 分发任务
    activate Worker
    Worker->>Worker: 处理文件
    Worker->>后端: 更新任务状态
    deactivate Worker
    
    前端->>后端: 查询任务状态
    后端-->>前端: 返回完成状态
    前端-->>用户: 显示"处理完成"
```

## 示例 4：微服务调用（带错误处理）

```mermaid
sequenceDiagram
    participant 客户端
    participant API网关
    participant 用户服务
    participant 订单服务
    participant 支付服务
    participant 消息队列

    客户端->>API网关: 创建订单请求
    API网关->>用户服务: 验证用户Token
    
    alt Token有效
        用户服务-->>API网关: 用户信息
        API网关->>订单服务: 创建订单
        订单服务->>订单服务: 生成订单号
        订单服务->>支付服务: 发起支付
        
        opt 支付成功
            支付服务->>消息队列: 发送支付成功消息
            支付服务-->>订单服务: 支付结果
            订单服务->>订单服务: 更新订单状态
            订单服务-->>API网关: 订单创建成功
            API网关-->>客户端: 返回订单信息
        end
        
    else Token无效
        用户服务-->>API网关: 认证失败
        API网关-->>客户端: 401 未授权
    end
```

## 示例 5：带注释和高亮的复杂流程

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant F as 前端
    participant G as 网关
    participant A as 认证服务
    participant B as 业务服务
    participant C as 缓存
    participant D as 数据库

    Note over U,F: 用户发起请求
    U->>F: 输入账号密码
    F->>G: POST /login
    
    Note over G,A: 认证流程
    G->>A: 转发认证请求
    A->>C: 检查缓存
    
    alt 缓存命中
        C-->>A: 返回用户信息
    else 缓存未命中
        A->>D: 查询数据库
        D-->>A: 返回用户数据
        A->>C: 更新缓存
    end
    
    rect rgb(200, 220, 250)
        Note right of A: JWT Token生成
        A->>A: 生成JWT Token
        A->>A: 签名加密
    end
    
    A-->>G: 返回Token
    G-->>F: 返回认证结果
    F->>F: 保存Token到LocalStorage
    
    Note over U,F: 业务请求
    F->>G: GET /api/data (带Token)
    G->>G: 验证Token
    G->>B: 转发业务请求
    B->>D: 查询数据
    D-->>B: 返回数据
    B-->>G: 返回业务数据
    G-->>F: 返回响应
    F-->>U: 展示数据
```

## 使用建议

### 参与者定义
1. **命名清晰**：使用易懂的参与者名称
2. **别名使用**：`participant A as 认证服务` 简化后续引用
3. **顺序合理**：从左到右按照逻辑顺序排列

### 消息类型
1. **实线箭头** `->>`：同步调用（等待响应）
2. **虚线箭头** `-->>`：返回响应
3. **实线无箭头** `->`：异步消息
4. **虚线无箭头** `-->`：异步返回
5. **叉号箭头** `-x`：丢失的消息
6. **开放箭头** `->)`：单向消息

### 逻辑控制
1. **alt/else**：条件分支，类似 if-else
2. **opt**：可选流程，类似 if
3. **loop**：循环，需指定循环条件
4. **par**：并行执行
5. **critical**：关键区域
6. **break**：中断流程

### 视觉增强
1. **自动编号**：`autonumber` 自动为消息编号
2. **注释说明**：`Note over A,B: 说明文字`
3. **矩形高亮**：`rect rgb(R,G,B)` 高亮关键区域
4. **激活框**：`activate/deactivate` 显示对象生命周期

### 内容组织
1. **分段清晰**：用注释分隔不同阶段
2. **简化流程**：避免过多分支导致混乱
3. **关键路径**：突出主要流程，弱化次要细节
4. **错误处理**：明确展示异常情况的处理

## 常用模式

### 同步调用
```mermaid
sequenceDiagram
    A->>B: 请求
    B-->>A: 响应
```

### 异步调用
```mermaid
sequenceDiagram
    A->>B: 发送消息
    B->>C: 处理
    C-->>A: 回调通知
```

### 重试机制
```mermaid
sequenceDiagram
    loop 最多重试3次
        A->>B: 请求
        alt 成功
            B-->>A: 成功响应
        else 失败
            B-->>A: 失败响应
            Note over A: 等待后重试
        end
    end
```

### 并行处理
```mermaid
sequenceDiagram
    par 并行调用
        A->>B: 调用服务B
    and
        A->>C: 调用服务C
    end
    B-->>A: B的响应
    C-->>A: C的响应
```

## 扩展技巧

### 结合其他图表
- 用流程图展示整体流程逻辑
- 用类图展示系统结构
- 用架构图展示部署关系

### 最佳实践
1. **保持简洁**：一张图不超过10个参与者
2. **垂直对齐**：让消息流从上到下清晰可读
3. **分层展示**：复杂系统可分多张图展示不同层次
4. **文档化**：关键节点添加注释说明业务含义
