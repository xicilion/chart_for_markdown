# 甘特图 (Gantt Chart)

## 图表类型
Mermaid 甘特图（项目进度图）

## 用途
展示项目任务的时间安排、依赖关系和里程碑，适合项目管理、进度规划、资源分配等场景。

## 关键特性
- 使用 `gantt` 关键字
- 支持任务分组（section）、里程碑（milestone）、关键任务（crit）
- 可标记已完成任务（done）、进行中任务、待开始任务
- 自动计算任务时长和依赖关系

## Mermaid 代码

```mermaid
gantt
    title 产品开发项目进度表
    dateFormat  YYYY-MM-DD
    section 需求阶段
    需求调研           :done, req1, 2025-01-01, 15d
    需求评审           :done, req2, after req1, 5d
    产品原型设计        :done, req3, after req2, 15d
    section 设计开发
    UI设计            :crit, des1, after req3, 15d
    前端开发           :dev1, after des1, 28d
    后端开发           :crit, dev2, after des1, 33d
    数据库设计         :dev3, after req3, 14d
    section 测试上线
    联调测试           :test1, after dev2, 15d
    性能优化           :test2, after test1, 10d
    灰度发布           :milestone, m1, after test2, 0d
    正式上线           :milestone, m2, after m1, 4d
```

## 建议用处
- **项目规划**: 展示整个项目的时间线和各阶段安排
- **Sprint计划**: 敏捷开发中的迭代计划和任务分配
- **产品路线图**: 展示产品功能的发布时间表
- **活动策划**: 展示营销活动、会议等的筹备进度
- **资源调度**: 可视化人员、设备的占用时间

## 使用技巧
- **日期格式**: 使用 `dateFormat` 指定日期格式（YYYY-MM-DD, YYYY-MM 等）
- **任务状态**: `done` 已完成，`active` 进行中，`crit` 关键任务
- **里程碑**: 使用 `:milestone, id, date, 0d` 标记重要节点
- **任务依赖**: 可通过任务 ID 设置依赖关系（after task_id）
- **分组管理**: 使用 `section` 将相关任务分组，便于管理
