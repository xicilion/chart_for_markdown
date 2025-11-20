# Vega-Lite 图表示例

## 概述

Vega-Lite 是一个基于 Vega 的高级可视化语法，使用声明式 JSON 格式定义图表。通过简洁的语法快速创建交互式数据可视化，特别适合统计图表和探索性分析。

## 主要特色

- **声明式语法**: 用 JSON 描述"想要什么"，而非"怎么做"
- **数据驱动**: 支持数据转换、聚合、筛选等操作
- **交互性强**: 内置 tooltip、缩放、刷选等交互功能
- **自动优化**: 自动处理坐标轴、图例、颜色等细节

## 本目录包含的图表类型

### 1. 饼图 (Pie Chart)
- **文件**: [pie_chart.md](./pie_chart.md)
- **特点**: 使用 `arc` 标记，`theta` 编码角度
- **适用场景**: 市场份额、预算分配、用户画像

### 2. 面积图 (Area Chart)
- **文件**: [area_chart.md](./area_chart.md)
- **特点**: 多层叠加（area + line + point + text）
- **适用场景**: 趋势分析、时间序列数据

### 3. 折线图 (Line Chart)
- **文件**: [line_chart.md](./line_chart.md)
- **特点**: 展示连续数据的变化趋势
- **适用场景**: 用户增长、性能监控、趋势预测

### 4. 柱状图 (Bar Chart)
- **文件**: [bar_chart.md](./bar_chart.md)
- **特点**: 柱状图 + 折线图组合，支持双 Y 轴
- **适用场景**: 数据对比、目标达成情况

### 5. 堆叠柱状图 (Stacked Bar Chart)
- **文件**: [stacked_bar_chart.md](./stacked_bar_chart.md)
- **特点**: 展示各部分对整体的贡献
- **适用场景**: 收入来源分析、资源分配

### 6. 雷达图 (Radar Chart)
- **文件**: [radar_chart.md](./radar_chart.md)
- **特点**: 极坐标系统，多维度对比
- **适用场景**: 产品对比、能力评估

### 7. 双轴图 (Dual-Axis Chart)
- **文件**: [dual_axis_chart.md](./dual_axis_chart.md)
- **特点**: 独立 Y 轴，组合图表
- **适用场景**: 不同量纲数据的关联分析

### 8. 散点气泡图 (Scatter Bubble Chart)
- **文件**: [scatter_bubble_chart.md](./scatter_bubble_chart.md)
- **特点**: 三维数据展示（X、Y 坐标 + 气泡大小），支持象限分析
- **适用场景**: 市场竞争分析、用户价值分层、投资组合评估

### 9. 金字塔图 (Pyramid Chart)
- **文件**: [pyramid_chart.md](./pyramid_chart.md)
- **特点**: 对称柱状图，展示层级结构和需求优先级
- **适用场景**: 需求层次分析、市场细分、组织架构

### 10. 分组柱状图 (Grouped Bar Chart)
- **文件**: [grouped_bar_chart.md](./grouped_bar_chart.md)
- **特点**: 并排柱形对比，支持多组数据对比分析
- **适用场景**: 竞品对比、前后对比、A/B测试结果

### 11. 对数刻度图表 (Logarithmic Scale Chart)
- **文件**: [log_scale_chart.md](./log_scale_chart.md)
- **特点**: 使用对数刻度展示跨多个数量级的数据
- **适用场景**: 市场规模分析、用户价值分层、增长趋势

### 12. 多层叠加图表 (Multi-Layer Chart)
- **文件**: [multi_layer_chart.md](./multi_layer_chart.md)
- **特点**: 使用 fold 和多图层展示多指标对比
- **适用场景**: 成本效益分析、多维度监控、相关性分析

### 13. 分层面积折线图 (Layered Area and Line Chart)
- **文件**: [layered_area_line.md](./layered_area_line.md)
- **特点**: area + line + point 多层组合增强视觉效果
- **适用场景**: 留存分析、转化漏斗、增长曲线

### 14. 双向对比柱状图 (Comparison Bar Chart)
- **文件**: [comparison_bar_chart.md](./comparison_bar_chart.md)
- **特点**: 镜像布局展示两种方案的多维度对比
- **适用场景**: 新旧方案对比、产品竞品对比、优化效果展示

### 15. 直方图 (Histogram)
- **文件**: [histogram.md](./histogram.md)
- **特点**: 展示数据分布和频率统计
- **适用场景**: 数据质量分析、用户行为分析、性能监控

### 16. 热力图 (Heatmap)
- **文件**: [heatmap.md](./heatmap.md)
- **特点**: 二维色彩编码矩阵，展示数据密集度
- **适用场景**: 相关性分析、用户行为热力、时间模式分析

### 17. 瀑布图 (Waterfall Chart)
- **文件**: [waterfall_chart.md](./waterfall_chart.md)
- **特点**: 展示累积变化和中间过程
- **适用场景**: 财务分析、成本结构、盈亏分解

### 18. 箱线图 (Box Plot)
- **文件**: [box_plot.md](./box_plot.md)
- **特点**: 展示数据分布的统计特征（中位数、四分位数、异常值）
- **适用场景**: 性能监控、质量分析、A/B测试、数据清洗、异常检测

### 19. 流图 (Streamgraph)
- **文件**: [streamgraph.md](./streamgraph.md)
- **特点**: 围绕中轴线对称展示多系列时间序列，强调流动感
- **适用场景**: 时间序列趋势、用户行为分析、市场份额演变、资源使用监控

### 20. 子弹图 (Bullet Chart)
- **文件**: [bullet_chart.md](./bullet_chart.md)
- **特点**: 紧凑展示实际值与目标值对比，同时显示绩效区间
- **适用场景**: KPI 仪表板、目标管理、绩效评估、预算执行、项目进度

### 21. 范围点图 (Ranged Dot Plot)
- **文件**: [ranged_dot_plot.md](./ranged_dot_plot.md)
- **特点**: 通过点和连线展示数据的变化范围和前后对比
- **适用场景**: 优化效果对比、业务指标变化、地区销售对比、版本性能对比

### 22. 环形图 (Donut Chart)
- **文件**: [donut_chart.md](./donut_chart.md)
- **特点**: 比饼图更现代美观，中心可显示总计或关键信息
- **适用场景**: 预算分配、市场份额、用户来源分布、资源使用情况

### 23. K线图/蜡烛图 (Candlestick Chart)
- **文件**: [candlestick_chart.md](./candlestick_chart.md)
- **特点**: 展示开盘、收盘、最高、最低四维数据，信息密度高
- **适用场景**: 项目进度跟踪、系统性能波动、业务指标范围、金融数据分析
