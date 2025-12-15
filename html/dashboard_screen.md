# 可视化大屏 (Dashboard Screen)

## 概述

可视化大屏是一种用于数据监控和展示的全屏界面设计，通常用于指挥中心、数据中心、展厅等场景。采用深色背景配合高亮数据，营造科技感和专业感。

## 主要特色

- **深色科技风格**: 深蓝/深灰背景，荧光色高亮
- **多区域布局**: 典型的左中右三栏 + 顶部标题栏 + 底部信息栏
- **实时数据展示**: KPI 卡片、进度条、预警列表等组件
- **视觉层次分明**: 通过颜色、大小、位置区分信息优先级

## 适用场景

- 企业数据监控中心
- 项目进度总览
- 业务指标看板
- 运维监控大屏
- 展厅展示系统

---

## 示例：企业运营监控大屏

<div style="width: 1400px; box-sizing: border-box; position: relative;">
  <style scoped>
    /* ===== 基础容器样式 ===== */
    .ds-screen { 
      background: linear-gradient(180deg, #0a0f1a 0%, #111827 50%, #0a0f1a 100%); 
      padding: 20px; 
      border-radius: 12px; 
      border: 2px solid #3b82f6; 
      font-family: 'Microsoft YaHei', sans-serif; 
      position: relative; 
      overflow: hidden; 
    }
    .ds-screen::before { 
      content: ''; 
      position: absolute; 
      top: 0; left: 0; right: 0; bottom: 0; 
      background: radial-gradient(ellipse at 50% 0%, rgba(59,130,246,0.1) 0%, transparent 50%); 
      pointer-events: none; 
    }
    /* ===== 头部区域 ===== */
    .ds-header { text-align: center; margin-bottom: 16px; position: relative; }
    .ds-header-top { display: flex; align-items: center; justify-content: center; gap: 20px; margin-bottom: 8px; }
    .ds-emblem { font-size: 36px; }
    .ds-title { font-size: 32px; font-weight: bold; color: #60a5fa; text-shadow: 0 0 30px rgba(96,165,250,0.5); letter-spacing: 8px; }
    .ds-subtitle { font-size: 13px; color: #9ca3af; letter-spacing: 4px; }
    /* ===== 时间状态栏 ===== */
    .ds-time-bar { 
      display: flex; 
      justify-content: space-between; 
      align-items: center; 
      padding: 8px 20px; 
      background: rgba(59,130,246,0.1); 
      border-top: 1px solid rgba(59,130,246,0.3); 
      border-bottom: 1px solid rgba(59,130,246,0.3); 
      margin: 12px 0; 
    }
    .ds-time { font-size: 11px; color: #60a5fa; }
    .ds-status { display: flex; align-items: center; gap: 6px; font-size: 11px; color: #4ade80; }
    .ds-status-dot { width: 8px; height: 8px; background: #4ade80; border-radius: 50%; animation: ds-pulse 2s infinite; }
    @keyframes ds-pulse { 0%, 100% { opacity: 1; } 50% { opacity: 0.4; } }
    /* ===== 主体内容布局 ===== */
    .ds-content { display: grid; grid-template-columns: 320px 1fr 320px; gap: 14px; }
    .ds-left, .ds-right { display: flex; flex-direction: column; gap: 12px; }
    .ds-center { display: flex; flex-direction: column; gap: 12px; }
    /* ===== 面板通用样式 ===== */
    .ds-panel { 
      background: rgba(17, 24, 39, 0.8); 
      border: 1px solid rgba(59, 130, 246, 0.3); 
      border-radius: 8px; 
      padding: 14px; 
      position: relative; 
    }
    .ds-panel::before { 
      content: ''; 
      position: absolute; 
      top: 0; left: 20px; right: 20px; 
      height: 2px; 
      background: linear-gradient(90deg, transparent, #3b82f6, transparent); 
    }
    .ds-panel-header { display: flex; align-items: center; margin-bottom: 12px; }
    .ds-panel-icon { font-size: 18px; margin-right: 8px; }
    .ds-panel-title { font-size: 14px; font-weight: bold; color: #60a5fa; flex: 1; }
    .ds-panel-badge { font-size: 10px; padding: 2px 10px; border-radius: 10px; background: rgba(59,130,246,0.2); color: #93c5fd; }
    /* ===== KPI 卡片 ===== */
    .ds-kpi-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; }
    .ds-kpi-card { 
      background: linear-gradient(135deg, rgba(59,130,246,0.15) 0%, rgba(17,24,39,0.9) 100%); 
      border: 1px solid rgba(59,130,246,0.2); 
      border-radius: 6px; 
      padding: 12px; 
      text-align: center; 
    }
    .ds-kpi-value { font-size: 26px; font-weight: bold; color: #60a5fa; text-shadow: 0 0 10px rgba(96,165,250,0.3); }
    .ds-kpi-unit { font-size: 12px; color: #60a5fa; }
    .ds-kpi-label { font-size: 10px; color: #9ca3af; margin-top: 4px; }
    .ds-kpi-trend { font-size: 10px; margin-top: 4px; }
    .ds-kpi-trend.up { color: #4ade80; }
    .ds-kpi-trend.down { color: #f87171; }
    /* ===== 模块卡片列表 ===== */
    .ds-module-list { display: flex; flex-direction: column; gap: 8px; }
    .ds-module-card { 
      display: flex; 
      align-items: center; 
      padding: 10px 12px; 
      background: rgba(0,0,0,0.3); 
      border-radius: 6px; 
      border-left: 4px solid; 
      transition: all 0.3s; 
    }
    .ds-module-card:hover { background: rgba(59,130,246,0.1); transform: translateX(4px); }
    .ds-module-card.m1 { border-left-color: #3b82f6; }
    .ds-module-card.m2 { border-left-color: #f59e0b; }
    .ds-module-card.m3 { border-left-color: #8b5cf6; }
    .ds-module-card.m4 { border-left-color: #10b981; }
    .ds-module-card.m5 { border-left-color: #ef4444; }
    .ds-module-card.m6 { border-left-color: #ec4899; }
    .ds-module-icon { font-size: 20px; margin-right: 10px; }
    .ds-module-info { flex: 1; }
    .ds-module-name { font-size: 12px; font-weight: bold; color: #e5e7eb; }
    .ds-module-desc { font-size: 9px; color: #6b7280; margin-top: 2px; }
    .ds-module-stats { text-align: right; }
    .ds-module-progress { font-size: 16px; font-weight: bold; color: #60a5fa; }
    .ds-module-count { font-size: 9px; color: #6b7280; }
    /* ===== 中心图表区域 ===== */
    .ds-chart-container { 
      height: 260px; 
      display: flex; 
      align-items: center; 
      justify-content: center; 
      position: relative; 
      background: radial-gradient(ellipse at center, rgba(59,130,246,0.1) 0%, transparent 70%); 
      border-radius: 8px; 
    }
    .ds-chart-center { 
      position: absolute; 
      width: 120px; height: 120px; 
      display: flex; 
      flex-direction: column; 
      align-items: center; 
      justify-content: center; 
      background: radial-gradient(circle, rgba(59,130,246,0.3) 0%, transparent 70%); 
      border-radius: 50%; 
    }
    .ds-chart-title { font-size: 14px; font-weight: bold; color: #60a5fa; text-align: center; }
    .ds-chart-value { font-size: 28px; font-weight: bold; color: #fff; margin-top: 4px; }
    .ds-chart-unit { font-size: 11px; color: #9ca3af; }
    .ds-chart-ring { position: absolute; border: 1px solid rgba(59,130,246,0.3); border-radius: 50%; }
    .ds-chart-item { position: absolute; width: 80px; text-align: center; }
    .ds-chart-item-icon { font-size: 24px; margin-bottom: 4px; }
    .ds-chart-item-name { font-size: 10px; color: #e5e7eb; }
    .ds-chart-item-value { font-size: 14px; font-weight: bold; color: #60a5fa; }
    /* ===== 预警列表 ===== */
    .ds-alert-list { display: flex; flex-direction: column; gap: 6px; max-height: 180px; overflow-y: auto; }
    .ds-alert-item { display: flex; align-items: center; padding: 8px 10px; background: rgba(0,0,0,0.3); border-radius: 4px; font-size: 10px; }
    .ds-alert-level { width: 6px; height: 6px; border-radius: 50%; margin-right: 8px; flex-shrink: 0; }
    .ds-alert-level.red { background: #ef4444; box-shadow: 0 0 8px #ef4444; }
    .ds-alert-level.yellow { background: #facc15; box-shadow: 0 0 8px #facc15; }
    .ds-alert-level.blue { background: #3b82f6; box-shadow: 0 0 8px #3b82f6; }
    .ds-alert-text { flex: 1; color: #d1d5db; }
    .ds-alert-time { color: #6b7280; font-size: 9px; }
    /* ===== 进度条 ===== */
    .ds-progress-list { display: flex; flex-direction: column; gap: 10px; }
    .ds-progress-item { }
    .ds-progress-header { display: flex; justify-content: space-between; margin-bottom: 4px; }
    .ds-progress-name { font-size: 11px; color: #d1d5db; }
    .ds-progress-value { font-size: 11px; font-weight: bold; color: #60a5fa; }
    .ds-progress-bar { height: 8px; background: rgba(0,0,0,0.4); border-radius: 4px; overflow: hidden; }
    .ds-progress-fill { height: 100%; border-radius: 4px; transition: width 0.5s; }
    .ds-progress-fill.blue { background: linear-gradient(90deg, #2563eb, #60a5fa); }
    .ds-progress-fill.orange { background: linear-gradient(90deg, #f59e0b, #fbbf24); }
    .ds-progress-fill.purple { background: linear-gradient(90deg, #7c3aed, #a78bfa); }
    .ds-progress-fill.green { background: linear-gradient(90deg, #059669, #34d399); }
    .ds-progress-fill.red { background: linear-gradient(90deg, #dc2626, #f87171); }
    /* ===== 层级统计 ===== */
    .ds-level-item { 
      display: flex; 
      align-items: center; 
      padding: 10px 12px; 
      border-radius: 6px; 
      border-left: 4px solid; 
      margin-bottom: 8px;
    }
    .ds-level-icon { font-size: 20px; margin-right: 10px; }
    .ds-level-info { flex: 1; }
    .ds-level-name { font-size: 12px; font-weight: bold; color: #60a5fa; }
    .ds-level-desc { font-size: 9px; color: #6b7280; }
    .ds-level-stats { text-align: right; }
    .ds-level-value { font-size: 18px; font-weight: bold; color: #fff; }
    .ds-level-rate { font-size: 9px; color: #4ade80; }
    /* ===== 底部信息栏 ===== */
    .ds-footer { 
      display: flex; 
      justify-content: space-between; 
      margin-top: 14px; 
      padding-top: 12px; 
      border-top: 1px solid rgba(59,130,246,0.3); 
      font-size: 10px; 
      color: #6b7280; 
    }
    .ds-footer-item { display: flex; align-items: center; gap: 6px; }
  </style>
  <div class="ds-screen">
    <!-- 头部区域 -->
    <div class="ds-header">
      <div class="ds-header-top">
        <span class="ds-emblem">📊</span>
        <span class="ds-title">企业运营监控中心</span>
        <span class="ds-emblem">⚡</span>
      </div>
      <div class="ds-subtitle">实时数据监控 · 智能预警分析 · 多维度展示</div>
    </div>
    <!-- 时间状态栏 -->
    <div class="ds-time-bar">
      <span class="ds-time">📅 2024年12月16日 星期一 | 🕐 14:30:00</span>
      <div class="ds-status"><span class="ds-status-dot"></span>系统运行正常 | 数据同步正常</div>
      <span class="ds-time">运营管理中心</span>
    </div>
    <!-- 主体内容区域 -->
    <div class="ds-content">
      <!-- 左侧区域 -->
      <div class="ds-left">
        <!-- 核心指标面板 -->
        <div class="ds-panel" id="panel-kpi">
          <div class="ds-panel-header">
            <span class="ds-panel-icon">📊</span>
            <span class="ds-panel-title">核心指标总览</span>
            <span class="ds-panel-badge">实时</span>
          </div>
          <div class="ds-kpi-grid">
            <div class="ds-kpi-card">
              <div class="ds-kpi-value">6</div>
              <div class="ds-kpi-label">业务模块</div>
              <div class="ds-kpi-trend up">全覆盖</div>
            </div>
            <div class="ds-kpi-card">
              <div class="ds-kpi-value">24</div>
              <div class="ds-kpi-label">核心指标</div>
              <div class="ds-kpi-trend up">全量监测</div>
            </div>
            <div class="ds-kpi-card">
              <div class="ds-kpi-value">128</div>
              <div class="ds-kpi-label">细分指标</div>
              <div class="ds-kpi-trend up">多维度</div>
            </div>
            <div class="ds-kpi-card">
              <div class="ds-kpi-value">92.6<span class="ds-kpi-unit">%</span></div>
              <div class="ds-kpi-label">整体完成率</div>
              <div class="ds-kpi-trend up">↑ 3.2%</div>
            </div>
            <div class="ds-kpi-card">
              <div class="ds-kpi-value">56</div>
              <div class="ds-kpi-label">部门接入</div>
              <div class="ds-kpi-trend up">100%覆盖</div>
            </div>
            <div class="ds-kpi-card">
              <div class="ds-kpi-value">1.2<span class="ds-kpi-unit">万</span></div>
              <div class="ds-kpi-label">活跃用户</div>
              <div class="ds-kpi-trend up">在线监测</div>
            </div>
          </div>
        </div>
        <!-- 业务模块面板 -->
        <div class="ds-panel" id="panel-modules" style="flex:1;">
          <div class="ds-panel-header">
            <span class="ds-panel-icon">🎯</span>
            <span class="ds-panel-title">业务模块概览</span>
          </div>
          <div class="ds-module-list">
            <div class="ds-module-card m1">
              <span class="ds-module-icon">💰</span>
              <div class="ds-module-info">
                <div class="ds-module-name">财务管理</div>
                <div class="ds-module-desc">预算执行 | 成本控制 | 资金管理</div>
              </div>
              <div class="ds-module-stats">
                <div class="ds-module-progress">94.5%</div>
                <div class="ds-module-count">4项核心/12项细分</div>
              </div>
            </div>
            <div class="ds-module-card m2">
              <span class="ds-module-icon">👥</span>
              <div class="ds-module-info">
                <div class="ds-module-name">人力资源</div>
                <div class="ds-module-desc">招聘管理 | 绩效考核 | 培训发展</div>
              </div>
              <div class="ds-module-stats">
                <div class="ds-module-progress">91.2%</div>
                <div class="ds-module-count">4项核心/12项细分</div>
              </div>
            </div>
            <div class="ds-module-card m3">
              <span class="ds-module-icon">📦</span>
              <div class="ds-module-info">
                <div class="ds-module-name">供应链</div>
                <div class="ds-module-desc">采购管理 | 库存优化 | 物流配送</div>
              </div>
              <div class="ds-module-stats">
                <div class="ds-module-progress">93.8%</div>
                <div class="ds-module-count">4项核心/10项细分</div>
              </div>
            </div>
            <div class="ds-module-card m4">
              <span class="ds-module-icon">🎯</span>
              <div class="ds-module-info">
                <div class="ds-module-name">销售运营</div>
                <div class="ds-module-desc">客户管理 | 订单处理 | 业绩分析</div>
              </div>
              <div class="ds-module-stats">
                <div class="ds-module-progress">89.6%</div>
                <div class="ds-module-count">4项核心/10项细分</div>
              </div>
            </div>
            <div class="ds-module-card m5">
              <span class="ds-module-icon">🏭</span>
              <div class="ds-module-info">
                <div class="ds-module-name">生产制造</div>
                <div class="ds-module-desc">产能监控 | 质量管理 | 设备维护</div>
              </div>
              <div class="ds-module-stats">
                <div class="ds-module-progress">92.3%</div>
                <div class="ds-module-count">4项核心/8项细分</div>
              </div>
            </div>
            <div class="ds-module-card m6">
              <span class="ds-module-icon">🔧</span>
              <div class="ds-module-info">
                <div class="ds-module-name">运维支撑</div>
                <div class="ds-module-desc">系统监控 | 故障处理 | 安全防护</div>
              </div>
              <div class="ds-module-stats">
                <div class="ds-module-progress">95.1%</div>
                <div class="ds-module-count">4项核心/8项细分</div>
              </div>
            </div>
          </div>
        </div>
      </div>
      <!-- 中间区域 -->
      <div class="ds-center">
        <!-- 中心图表面板 -->
        <div class="ds-panel" id="panel-chart" style="flex:1;">
          <div class="ds-panel-header">
            <span class="ds-panel-icon">🗺️</span>
            <span class="ds-panel-title">业务全景图</span>
            <span class="ds-panel-badge">6大模块 / 24项指标</span>
          </div>
          <div class="ds-chart-container">
            <div class="ds-chart-ring" style="width:240px;height:240px;"></div>
            <div class="ds-chart-ring" style="width:180px;height:180px;"></div>
            <div class="ds-chart-ring" style="width:120px;height:120px;"></div>
            <div class="ds-chart-center">
              <div class="ds-chart-title">业务运营<br>总览</div>
              <div class="ds-chart-value">92.6<span style="font-size:14px">%</span></div>
              <div class="ds-chart-unit">综合完成率</div>
            </div>
            <div class="ds-chart-item" style="top:15px;left:50%;transform:translateX(-50%);">
              <div class="ds-chart-item-icon">💰</div>
              <div class="ds-chart-item-name">财务管理</div>
              <div class="ds-chart-item-value">94.5%</div>
            </div>
            <div class="ds-chart-item" style="top:60px;right:30px;">
              <div class="ds-chart-item-icon">👥</div>
              <div class="ds-chart-item-name">人力资源</div>
              <div class="ds-chart-item-value">91.2%</div>
            </div>
            <div class="ds-chart-item" style="bottom:60px;right:30px;">
              <div class="ds-chart-item-icon">📦</div>
              <div class="ds-chart-item-name">供应链</div>
              <div class="ds-chart-item-value">93.8%</div>
            </div>
            <div class="ds-chart-item" style="bottom:15px;left:50%;transform:translateX(-50%);">
              <div class="ds-chart-item-icon">🎯</div>
              <div class="ds-chart-item-name">销售运营</div>
              <div class="ds-chart-item-value">89.6%</div>
            </div>
            <div class="ds-chart-item" style="bottom:60px;left:30px;">
              <div class="ds-chart-item-icon">🏭</div>
              <div class="ds-chart-item-name">生产制造</div>
              <div class="ds-chart-item-value">92.3%</div>
            </div>
            <div class="ds-chart-item" style="top:60px;left:30px;">
              <div class="ds-chart-item-icon">🔧</div>
              <div class="ds-chart-item-name">运维支撑</div>
              <div class="ds-chart-item-value">95.1%</div>
            </div>
          </div>
        </div>
        <!-- 进度统计面板 -->
        <div class="ds-panel" id="panel-progress">
          <div class="ds-panel-header">
            <span class="ds-panel-icon">📈</span>
            <span class="ds-panel-title">各模块完成进度</span>
            <span class="ds-panel-badge">24项核心指标</span>
          </div>
          <div class="ds-progress-list">
            <div class="ds-progress-item">
              <div class="ds-progress-header">
                <span class="ds-progress-name">财务管理 <span style="font-size:9px;color:#6b7280;">预算执行/成本控制/资金管理/风险管控</span></span>
                <span class="ds-progress-value">94.5%</span>
              </div>
              <div class="ds-progress-bar"><div class="ds-progress-fill blue" style="width:94.5%"></div></div>
            </div>
            <div class="ds-progress-item">
              <div class="ds-progress-header">
                <span class="ds-progress-name">人力资源 <span style="font-size:9px;color:#6b7280;">招聘管理/绩效考核/培训发展/员工关怀</span></span>
                <span class="ds-progress-value">91.2%</span>
              </div>
              <div class="ds-progress-bar"><div class="ds-progress-fill orange" style="width:91.2%"></div></div>
            </div>
            <div class="ds-progress-item">
              <div class="ds-progress-header">
                <span class="ds-progress-name">供应链管理 <span style="font-size:9px;color:#6b7280;">采购管理/库存优化/物流配送/供应商协同</span></span>
                <span class="ds-progress-value">93.8%</span>
              </div>
              <div class="ds-progress-bar"><div class="ds-progress-fill purple" style="width:93.8%"></div></div>
            </div>
            <div class="ds-progress-item">
              <div class="ds-progress-header">
                <span class="ds-progress-name">销售运营 <span style="font-size:9px;color:#6b7280;">客户管理/订单处理/业绩分析/渠道管理</span></span>
                <span class="ds-progress-value">89.6%</span>
              </div>
              <div class="ds-progress-bar"><div class="ds-progress-fill green" style="width:89.6%"></div></div>
            </div>
            <div class="ds-progress-item">
              <div class="ds-progress-header">
                <span class="ds-progress-name">生产制造 <span style="font-size:9px;color:#6b7280;">产能监控/质量管理/设备维护/安全生产</span></span>
                <span class="ds-progress-value">92.3%</span>
              </div>
              <div class="ds-progress-bar"><div class="ds-progress-fill blue" style="width:92.3%"></div></div>
            </div>
            <div class="ds-progress-item">
              <div class="ds-progress-header">
                <span class="ds-progress-name">运维支撑 <span style="font-size:9px;color:#6b7280;">系统监控/故障处理/安全防护/容量规划</span></span>
                <span class="ds-progress-value">95.1%</span>
              </div>
              <div class="ds-progress-bar"><div class="ds-progress-fill red" style="width:95.1%"></div></div>
            </div>
          </div>
        </div>
      </div>
      <!-- 右侧区域 -->
      <div class="ds-right">
        <!-- 预警信息面板 -->
        <div class="ds-panel" id="panel-alerts">
          <div class="ds-panel-header">
            <span class="ds-panel-icon">🚨</span>
            <span class="ds-panel-title">预警监测中心</span>
            <span class="ds-panel-badge" style="background:rgba(239,68,68,0.3);color:#fca5a5;">实时监控</span>
          </div>
          <div class="ds-alert-list">
            <div class="ds-alert-item">
              <span class="ds-alert-level red"></span>
              <span class="ds-alert-text">【财务】应收账款超期预警</span>
              <span class="ds-alert-time">10分钟前</span>
            </div>
            <div class="ds-alert-item">
              <span class="ds-alert-level red"></span>
              <span class="ds-alert-text">【生产】设备故障待处理</span>
              <span class="ds-alert-time">18分钟前</span>
            </div>
            <div class="ds-alert-item">
              <span class="ds-alert-level yellow"></span>
              <span class="ds-alert-text">【供应链】库存低于安全水位</span>
              <span class="ds-alert-time">45分钟前</span>
            </div>
            <div class="ds-alert-item">
              <span class="ds-alert-level yellow"></span>
              <span class="ds-alert-text">【人力】培训完成率82%</span>
              <span class="ds-alert-time">1小时前</span>
            </div>
            <div class="ds-alert-item">
              <span class="ds-alert-level blue"></span>
              <span class="ds-alert-text">【销售】季度目标达成提醒</span>
              <span class="ds-alert-time">2小时前</span>
            </div>
          </div>
        </div>
        <!-- 层级统计面板 -->
        <div class="ds-panel" id="panel-levels" style="flex:1;">
          <div class="ds-panel-header">
            <span class="ds-panel-icon">🏢</span>
            <span class="ds-panel-title">组织层级数据</span>
          </div>
          <div class="ds-level-stats">
            <div class="ds-level-item" style="background:linear-gradient(90deg,rgba(59,130,246,0.2),transparent);border-left-color:#3b82f6;">
              <span class="ds-level-icon">🏛️</span>
              <div class="ds-level-info">
                <div class="ds-level-name">集团总部</div>
                <div class="ds-level-desc">战略决策、资源调配</div>
              </div>
              <div class="ds-level-stats">
                <div class="ds-level-value">1</div>
                <div class="ds-level-rate">100%接入</div>
              </div>
            </div>
            <div class="ds-level-item" style="background:linear-gradient(90deg,rgba(245,158,11,0.2),transparent);border-left-color:#f59e0b;">
              <span class="ds-level-icon">🏢</span>
              <div class="ds-level-info">
                <div class="ds-level-name">事业部</div>
                <div class="ds-level-desc">业务管理、绩效考核</div>
              </div>
              <div class="ds-level-stats">
                <div class="ds-level-value">8</div>
                <div class="ds-level-rate">100%接入</div>
              </div>
            </div>
            <div class="ds-level-item" style="background:linear-gradient(90deg,rgba(139,92,246,0.2),transparent);border-left-color:#8b5cf6;">
              <span class="ds-level-icon">🏬</span>
              <div class="ds-level-info">
                <div class="ds-level-name">分公司</div>
                <div class="ds-level-desc">区域运营、市场开拓</div>
              </div>
              <div class="ds-level-stats">
                <div class="ds-level-value">56</div>
                <div class="ds-level-rate">100%接入</div>
              </div>
            </div>
            <div class="ds-level-item" style="background:linear-gradient(90deg,rgba(16,185,129,0.2),transparent);border-left-color:#10b981;">
              <span class="ds-level-icon">🏘️</span>
              <div class="ds-level-info">
                <div class="ds-level-name">部门/团队</div>
                <div class="ds-level-desc">执行落地、日常运营</div>
              </div>
              <div class="ds-level-stats">
                <div class="ds-level-value">320</div>
                <div class="ds-level-rate">98.5%接入</div>
              </div>
            </div>
            <div class="ds-level-item" style="background:linear-gradient(90deg,rgba(236,72,153,0.2),transparent);border-left-color:#ec4899;">
              <span class="ds-level-icon">👤</span>
              <div class="ds-level-info">
                <div class="ds-level-name">员工终端</div>
                <div class="ds-level-desc">个人工作台、任务执行</div>
              </div>
              <div class="ds-level-stats">
                <div class="ds-level-value">12,580</div>
                <div class="ds-level-rate" style="color:#facc15;">96.2%接入</div>
              </div>
            </div>
            <div style="margin-top:8px;padding:10px;background:rgba(59,130,246,0.1);border-radius:6px;text-align:center;">
              <div style="font-size:10px;color:#9ca3af;margin-bottom:4px;">组织总规模</div>
              <div style="font-size:24px;font-weight:bold;color:#60a5fa;">12,580<span style="font-size:12px;color:#9ca3af;"> 人</span></div>
              <div style="font-size:9px;color:#4ade80;margin-top:4px;">系统活跃率 98.6%</div>
            </div>
          </div>
        </div>
      </div>
    </div>
    <!-- 底部信息栏 -->
    <div class="ds-footer">
      <div class="ds-footer-item">🔄 数据更新周期：实时/分钟/小时/天</div>
      <div class="ds-footer-item">📡 接入系统：12个 | 数据表：100+张</div>
      <div class="ds-footer-item">🛡️ 技术支撑：企业数据中台</div>
    </div>
  </div>
</div>

---

## 组件说明

### 1. 基础容器 (.ds-screen)
深色渐变背景，带有微光效果的边框

### 2. KPI 卡片 (.ds-kpi-card)
用于展示关键数值指标，支持趋势标识

### 3. 模块卡片 (.ds-module-card)
左侧带色条的卡片，用于展示业务模块状态

### 4. 预警列表 (.ds-alert-item)
带状态指示灯的列表项，支持红/黄/蓝三级

### 5. 进度条 (.ds-progress-item)
带标签的进度条，支持多种颜色主题

### 6. 层级统计 (.ds-level-item)
用于展示层级结构数据

---

## 自定义指南

### 配色方案

| 用途 | 颜色值 | 说明 |
|-----|--------|------|
| 主色调 | #3b82f6 | 蓝色系，科技感 |
| 强调色 | #60a5fa | 浅蓝色，用于数值 |
| 成功色 | #4ade80 | 绿色，正向指标 |
| 警告色 | #facc15 | 黄色，需关注 |
| 危险色 | #ef4444 | 红色，异常/紧急 |
| 背景色 | #0a0f1a | 深色背景 |
| 文字色 | #9ca3af | 次要文字 |

### 布局调整

- 修改 `grid-template-columns` 调整三栏比例
- 修改 `.ds-panel` 的 `padding` 调整面板内边距
- 修改 `gap` 属性调整元素间距

