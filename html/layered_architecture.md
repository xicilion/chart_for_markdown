# 分层架构图 (Layered Architecture)

## 图表类型
HTML+CSS 分层架构图

## 用途
展示软件系统的分层架构、技术栈结构、产品体系架构等多层级系统设计。

## 关键特性
- 使用 Flexbox 和 CSS Grid 实现响应式布局
- 渐变背景和边框区分不同层级
- 支持左中右三栏布局
- 高度可定制化的样式
- 适合展示复杂的系统架构

## HTML+CSS 代码

> **⚠️ 重要提示**: HTML 图表内部不要保留空行，空行会将 HTML 拆分开导致渲染失败。

<div style="width: 1200px; box-sizing: border-box; position: relative;">
  <style scoped>
    .arch-wrapper { display: flex; gap: 16px; }
    .arch-sidebar { width: 200px; flex-shrink: 0; }
    .arch-main { flex: 1; min-width: 0; }
    .arch-title { text-align: center; font-size: 22px; font-weight: bold; color: #1e293b; margin-bottom: 16px; }
    .arch-layer { margin: 12px 0; padding: 16px; border-radius: 10px; box-shadow: 0 2px 8px rgba(15, 23, 42, 0.1); }
    .arch-layer-title { font-size: 15px; font-weight: bold; color: #1e293b; margin-bottom: 12px; text-align: center; }
    .arch-grid { display: grid; gap: 10px; }
    .arch-grid-3 { grid-template-columns: repeat(3, 1fr); }
    .arch-grid-4 { grid-template-columns: repeat(4, 1fr); }
    .arch-grid-5 { grid-template-columns: repeat(5, 1fr); }
    .arch-box { border-radius: 6px; padding: 10px; text-align: center; font-size: 12px; font-weight: 600; line-height: 1.4; color: #0f172a; background: rgba(255, 255, 255, 0.9); border: 1px solid rgba(15, 23, 42, 0.1); }
    .arch-layer.presentation { background: linear-gradient(135deg, #dbeafe 0%, #bfdbfe 100%); border: 2px solid #3b82f6; }
    .arch-layer.business { background: linear-gradient(135deg, #fef3c7 0%, #fde68a 100%); border: 2px solid #f59e0b; }
    .arch-layer.service { background: linear-gradient(135deg, #dcfce7 0%, #bbf7d0 100%); border: 2px solid #22c55e; }
    .arch-layer.data { background: linear-gradient(135deg, #fce7f3 0%, #fbcfe8 100%); border: 2px solid #ec4899; }
    .arch-layer.infrastructure { background: linear-gradient(135deg, #e0e7ff 0%, #c7d2fe 100%); border: 2px solid #6366f1; }
    .arch-sidebar-panel { border-radius: 8px; padding: 12px; background: linear-gradient(135deg, #f3f4f6 0%, #e5e7eb 100%); border: 2px solid #9ca3af; margin-bottom: 12px; box-shadow: 0 2px 6px rgba(0, 0, 0, 0.05); }
    .arch-sidebar-title { font-size: 13px; font-weight: bold; text-align: center; color: #374151; margin-bottom: 8px; }
    .arch-sidebar-item { font-size: 11px; text-align: center; color: #1f2937; background: rgba(255, 255, 255, 0.8); padding: 6px; border-radius: 4px; margin: 4px 0; border: 1px solid rgba(0, 0, 0, 0.05); }
  </style>
  <div class="arch-title">企业级应用系统架构</div>
  <div class="arch-wrapper">
    <!-- 左侧边栏：外部系统 -->
    <div class="arch-sidebar">
      <div class="arch-sidebar-panel">
        <div class="arch-sidebar-title">外部系统</div>
        <div class="arch-sidebar-item">第三方支付</div>
        <div class="arch-sidebar-item">物流接口</div>
        <div class="arch-sidebar-item">短信服务</div>
        <div class="arch-sidebar-item">邮件服务</div>
        <div class="arch-sidebar-item">OSS存储</div>
      </div>
      <div class="arch-sidebar-panel">
        <div class="arch-sidebar-title">监控运维</div>
        <div class="arch-sidebar-item">日志收集</div>
        <div class="arch-sidebar-item">性能监控</div>
        <div class="arch-sidebar-item">告警系统</div>
        <div class="arch-sidebar-item">链路追踪</div>
      </div>
    </div>
    <!-- 主体架构 -->
    <div class="arch-main">
      <!-- 展示层 -->
      <div class="arch-layer presentation">
        <div class="arch-layer-title">展示层 (Presentation Layer)</div>
        <div class="arch-grid arch-grid-4">
          <div class="arch-box">Web前端<br><small>React/Vue</small></div>
          <div class="arch-box">移动端<br><small>iOS/Android</small></div>
          <div class="arch-box">小程序<br><small>微信/支付宝</small></div>
          <div class="arch-box">管理后台<br><small>Admin Panel</small></div>
        </div>
      </div>
      <!-- 业务层 -->
      <div class="arch-layer business">
        <div class="arch-layer-title">业务层 (Business Layer)</div>
        <div class="arch-grid arch-grid-5">
          <div class="arch-box">用户管理</div>
          <div class="arch-box">订单管理</div>
          <div class="arch-box">商品管理</div>
          <div class="arch-box">支付管理</div>
          <div class="arch-box">营销管理</div>
        </div>
      </div>
      <!-- 服务层 -->
      <div class="arch-layer service">
        <div class="arch-layer-title">服务层 (Service Layer)</div>
        <div class="arch-grid arch-grid-5">
          <div class="arch-box">认证授权</div>
          <div class="arch-box">消息队列</div>
          <div class="arch-box">缓存服务</div>
          <div class="arch-box">搜索引擎</div>
          <div class="arch-box">定时任务</div>
        </div>
      </div>
      <!-- 数据层 -->
      <div class="arch-layer data">
        <div class="arch-layer-title">数据层 (Data Layer)</div>
        <div class="arch-grid arch-grid-4">
          <div class="arch-box">关系型数据库<br><small>MySQL/PostgreSQL</small></div>
          <div class="arch-box">NoSQL数据库<br><small>MongoDB/Redis</small></div>
          <div class="arch-box">对象存储<br><small>MinIO/OSS</small></div>
          <div class="arch-box">数据仓库<br><small>ClickHouse</small></div>
        </div>
      </div>
      <!-- 基础设施层 -->
      <div class="arch-layer infrastructure">
        <div class="arch-layer-title">基础设施层 (Infrastructure Layer)</div>
        <div class="arch-grid arch-grid-5">
          <div class="arch-box">容器编排<br><small>Kubernetes</small></div>
          <div class="arch-box">服务网格<br><small>Istio</small></div>
          <div class="arch-box">CI/CD<br><small>Jenkins</small></div>
          <div class="arch-box">网关<br><small>Nginx</small></div>
          <div class="arch-box">DNS/CDN</div>
        </div>
      </div>
    </div>
    <!-- 右侧边栏：安全与合规 -->
    <div class="arch-sidebar">
      <div class="arch-sidebar-panel">
        <div class="arch-sidebar-title">安全防护</div>
        <div class="arch-sidebar-item">防火墙</div>
        <div class="arch-sidebar-item">WAF</div>
        <div class="arch-sidebar-item">DDoS防护</div>
        <div class="arch-sidebar-item">数据加密</div>
        <div class="arch-sidebar-item">安全审计</div>
      </div>
      <div class="arch-sidebar-panel">
        <div class="arch-sidebar-title">合规治理</div>
        <div class="arch-sidebar-item">等保认证</div>
        <div class="arch-sidebar-item">ISO27001</div>
        <div class="arch-sidebar-item">GDPR合规</div>
        <div class="arch-sidebar-item">数据备份</div>
      </div>
    </div>
  </div>
</div>

## 建议用处
- **系统架构**: 展示软件系统的完整技术架构
- **产品体系**: 多产品线的层级关系
- **技术栈**: 展示项目使用的全部技术组件
- **数据流向**: 展示数据在各层之间的流转
- **投资者路演**: 向投资者展示技术实力

## 使用技巧
- **颜色编码**: 每层使用不同颜色系，便于快速识别
- **模块分组**: 使用 Grid 布局对齐同层模块
- **侧边栏**: 左右侧栏展示外部依赖和支撑体系
- **渐变效果**: 使用 `linear-gradient` 增强视觉层次
- **响应式**: 使用 Flexbox 确保在不同屏幕尺寸下正常显示
- **简洁命名**: 每个模块用3-6个字概括，必要时添加小字注释
