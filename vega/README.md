# Vega 图表示例

## 概述

Vega 是一个底层的可视化语法，提供了比 Vega-Lite 更强大的控制能力。使用声明式 JSON 定义复杂的交互式可视化，适合实现高度定制化的图表。

## 主要特色

- **底层控制**: 对图表的每个细节都有精确控制
- **复杂交互**: 支持信号（signals）、事件监听、动态计算
- **高级布局**: 提供树形、力导向、地理投影等高级布局算法
- **数据转换**: 强大的数据处理和聚合能力

## 本目录包含的图表类型

### 1. 雷达图 (Radar Chart)
- **文件**: [radar_chart.md](./radar_chart.md)
- **特点**: 多维度对比分析，极坐标系统
- **适用场景**: 产品对比、能力评估、绩效分析

### 2. 树形布局 (Tree Layout)
- **文件**: [tree_layout.md](./tree_layout.md)
- **特点**: 层级结构节点-链接图，支持 tidy/cluster 布局
- **适用场景**: 组织架构、文件系统、决策树

### 3. 蛇形时间线 (Serpentine Timeline)
- **文件**: [timelines.md](./timelines.md)
- **特点**: 蛇形弯曲的长时间序列，节省空间
- **适用场景**: 企业历程、产品演化、历史事件

### 4. 人口金字塔 (Population Pyramid)
- **文件**: [pyramid_chart.md](./pyramid_chart.md)
- **特点**: 左右对称的镜像对比图
- **适用场景**: 人口统计、用户画像、性别年龄分布

### 5. 单列金字塔 (Single Pyramid)
- **文件**: [single_pyramid_chart.md](./single_pyramid_chart.md)
- **特点**: 中心对齐的层级结构
- **适用场景**: 需求层次、组织职级、能力模型
