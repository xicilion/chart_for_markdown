# Git 图 (Git Graph)

## 图表类型
Mermaid Git 分支图

## 用途
可视化展示 Git 版本控制的分支、合并、提交历史，适合技术文档、代码评审、发布说明等场景。

## 关键特性
- 使用 `gitGraph` 关键字
- 支持分支创建、切换、合并
- 可标注提交信息和标签
- 自动生成提交 ID
- 适合展示 Git 工作流

## Mermaid 代码

```mermaid
gitGraph
    commit id: "初始化项目"
    commit id: "添加基础功能"
    
    branch develop
    checkout develop
    commit id: "开发新特性A"
    commit id: "完善特性A"
    
    branch feature-b
    checkout feature-b
    commit id: "开发特性B"
    commit id: "测试特性B"
    
    checkout develop
    merge feature-b tag: "v0.2"
    
    checkout main
    merge develop tag: "v1.0"
    
    checkout develop
    commit id: "修复Bug"
    
    branch hotfix
    checkout hotfix
    commit id: "紧急修复"
    
    checkout main
    merge hotfix tag: "v1.0.1"
    
    checkout develop
    merge hotfix
    commit id: "继续开发"
```

## 建议用处
- **发布说明**: 展示版本发布的分支合并历史
- **代码评审**: 可视化代码提交和合并路径
- **团队协作**: 说明 Git 工作流和分支策略
- **项目文档**: 记录重要功能的开发历程
- **教学演示**: 教授 Git 分支和合并概念

## 使用技巧
- **分支策略**: 体现 Git Flow、GitHub Flow 等工作流
- **提交信息**: 使用 `id:` 添加有意义的提交描述
- **标签标注**: 使用 `tag:` 标记版本号或里程碑
- **分支命名**: 遵循团队的分支命名规范
- **简化展示**: 只展示关键提交，避免过于复杂
