<script setup>
import { computed, ref } from 'vue'
import {
  ArrowDown,
  ArrowUp,
  ArrowUpDown,
  Bell,
  BookOpen,
  BriefcaseBusiness,
  Building2,
  CalendarDays,
  ChevronDown,
  CircleHelp,
  FileBarChart2,
  FileText,
  Folder,
  Grid2X2,
  Inbox,
  LayoutDashboard,
  Moon,
  MoreHorizontal,
  PanelLeftClose,
  PanelLeftOpen,
  Phone,
  Search,
  Settings,
  Sun,
  Target,
  Upload,
  UsersRound,
  X
} from 'lucide-vue-next'

const sidebarCollapsed = ref(false)
const dark = ref(false)
const mobileMenuOpen = ref(false)
const activeRange = ref('最近 30 天')

const topStats = [
  { label: '销售管道价值', value: '¥842万', note: '较上月 ¥749万', trend: '12.4%', direction: 'up', tone: 'blue', icon: BriefcaseBusiness },
  { label: '进行中的商机', value: '28', note: '本周新增', trend: '4 个', direction: 'up', tone: 'green', icon: FileText },
  { label: '本月赢单', value: '¥126万', note: '目标 ¥160万', trend: '9.8%', direction: 'up', tone: 'amber', icon: Building2 },
  { label: '待处理活动', value: '7', note: '今天需要跟进', trend: '2 个逾期', direction: 'down', tone: 'red', icon: Bell },
  { label: '转化率', value: '24%', note: '本季度赢单率', trend: '1.8%', direction: 'up', tone: 'violet', icon: Target }
]

const navGroups = [
  {
    title: '工作台',
    items: [
      { label: '仪表盘', icon: LayoutDashboard, active: true },
      { label: '联系人', icon: UsersRound },
      { label: '公司', icon: Building2 },
      { label: '商机', icon: BriefcaseBusiness },
      { label: '任务', icon: FileText }
    ]
  },
  {
    title: '资料库',
    items: [
      { label: '文档', icon: Folder, expandable: true, open: true, children: ['全部文档', '方案', '合同', '模板'] },
      { label: '销售管道', icon: FileBarChart2 },
      { label: '日历', icon: CalendarDays },
      { label: '收件箱', icon: Inbox },
      { label: '报表', icon: BookOpen }
    ]
  }
]

const activities = [
  { title: '客户需求沟通', org: 'Northstar Labs · 电话', time: '10:30', owner: 'MC', status: '即将开始', tone: 'blue', icon: Phone },
  { title: '方案评审', org: 'Arc Foundry · 评审', time: '13:00', owner: 'TG', status: '即将开始', tone: 'blue', icon: FileText },
  { title: '法务事项跟进', org: 'Meridian Systems · 跟进', time: '15:30', owner: 'MC', status: '今天到期', tone: 'amber', icon: Inbox },
  { title: '更新实施范围', org: 'Kiteworks · 范围确认', time: '昨天', owner: 'IC', status: '已逾期', tone: 'red', icon: Target }
]

const pipeline = [
  { stage: '线索', deals: 6, share: 18, value: '¥148万', conversion: '18% → 已验证' },
  { stage: '已验证', deals: 8, share: 23, value: '¥194万', conversion: '34% → 方案' },
  { stage: '方案', deals: 7, share: 28, value: '¥232万', conversion: '52% → 谈判' },
  { stage: '谈判', deals: 7, share: 32, value: '¥268万', conversion: '71% → 赢单' }
]

const chartPoints = [
  [0, 175], [80, 130], [160, 145], [240, 85], [320, 142], [400, 98],
  [480, 150], [560, 62], [640, 145], [720, 48], [800, 92], [880, 28]
]

const chartPath = computed(() => {
  const p = chartPoints
  if (!p.length) return ''
  const parts = [`M ${p[0][0]} ${p[0][1]}`]
  for (let i = 1; i < p.length; i++) {
    const [x0, y0] = p[i - 1]
    const [x1, y1] = p[i]
    const cx = (x0 + x1) / 2
    parts.push(`C ${cx} ${y0}, ${cx} ${y1}, ${x1} ${y1}`)
  }
  return parts.join(' ')
})

const chartAreaPath = computed(() => `${chartPath.value} L 880 210 L 0 210 Z`)

function toggleDark() {
  dark.value = !dark.value
}
</script>

<template>
  <div class="app-shell" :class="{ 'is-dark': dark, 'sidebar-collapsed': sidebarCollapsed }">
    <aside class="sidebar" :class="{ 'mobile-open': mobileMenuOpen }">
      <div class="brand-row">
        <div class="brand-mark" aria-hidden="true">
          <span class="mark-arc"></span>
          <span class="mark-bar mark-bar-a"></span>
          <span class="mark-bar mark-bar-b"></span>
        </div>
        <span class="brand-name">Orion</span>
        <button class="icon-button sidebar-toggle" @click="sidebarCollapsed = !sidebarCollapsed" :aria-label="sidebarCollapsed ? '展开侧栏' : '收起侧栏'">
          <PanelLeftOpen v-if="sidebarCollapsed" :size="17" />
          <PanelLeftClose v-else :size="17" />
        </button>
        <button class="icon-button mobile-close" @click="mobileMenuOpen = false" aria-label="关闭菜单">
          <X :size="18" />
        </button>
      </div>

      <nav class="sidebar-nav">
        <section v-for="group in navGroups" :key="group.title" class="nav-section">
          <p class="section-label">{{ group.title }}</p>
          <div class="nav-list">
            <template v-for="item in group.items" :key="item.label">
              <button class="nav-item" :class="{ active: item.active }">
                <component :is="item.icon" :size="18" stroke-width="1.7" />
                <span class="nav-label">{{ item.label }}</span>
                <ChevronDown v-if="item.expandable" class="nav-end" :size="15" />
              </button>
              <div v-if="item.children && item.open" class="subnav-list">
                <button v-for="child in item.children" :key="child" class="subnav-item">{{ child }}</button>
              </div>
            </template>
          </div>
        </section>
      </nav>

      <div class="sidebar-footer">
        <div class="nav-list support-list">
          <button class="nav-item"><Settings :size="18" stroke-width="1.7" /><span class="nav-label">设置</span></button>
          <button class="nav-item"><CircleHelp :size="18" stroke-width="1.7" /><span class="nav-label">帮助与支持</span></button>
        </div>
        <button class="profile-card">
          <span class="avatar">MC</span>
          <span class="profile-copy">
            <strong>Maya Chen</strong>
            <small>工作区管理员</small>
          </span>
          <ChevronDown class="profile-chevron" :size="15" />
        </button>
      </div>
    </aside>

    <div class="mobile-backdrop" :class="{ show: mobileMenuOpen }" @click="mobileMenuOpen = false"></div>

    <main class="main-column">
      <header class="topbar">
        <div class="page-title-wrap">
          <button class="icon-button menu-button" @click="mobileMenuOpen = true" aria-label="打开菜单">
            <Grid2X2 :size="18" />
          </button>
          <span class="title-icon"><Grid2X2 :size="18" stroke-width="1.7" /></span>
          <h1>仪表盘</h1>
        </div>
        <div class="topbar-actions">
          <label class="search-field">
            <Search :size="16" />
            <input placeholder="搜索客户、商机…" />
          </label>
          <div class="select-control">
            <CalendarDays :size="16" />
            <select v-model="activeRange">
              <option>最近 30 天</option>
              <option>最近 90 天</option>
              <option>本年度</option>
            </select>
            <ChevronDown :size="14" />
          </div>
          <button class="top-action"><ArrowUpDown :size="16" />排序<ChevronDown :size="14" /></button>
          <button class="top-action"><Upload :size="16" />导出</button>
          <button class="icon-button theme-button" @click="toggleDark" aria-label="切换主题">
            <Sun v-if="dark" :size="17" />
            <Moon v-else :size="17" />
          </button>
        </div>
      </header>

      <div class="dashboard-content">
        <section class="metrics-grid card-frame">
          <article v-for="item in topStats" :key="item.label" class="metric-card">
            <div class="metric-head">
              <span>{{ item.label }}</span>
              <span class="metric-icon" :class="`tone-${item.tone}`"><component :is="item.icon" :size="16" stroke-width="1.8" /></span>
            </div>
            <div class="metric-main">
              <strong>{{ item.value }}</strong>
              <span class="trend" :class="item.direction === 'down' ? 'trend-down' : 'trend-up'">
                <ArrowDown v-if="item.direction === 'down'" :size="12" />
                <ArrowUp v-else :size="12" />
                {{ item.trend }}
              </span>
            </div>
            <p>{{ item.note }}</p>
          </article>
        </section>

        <section class="primary-grid">
          <article class="panel revenue-panel">
            <div class="panel-header">
              <div>
                <h2>收入与目标</h2>
                <p>过去 12 个月已签约 ¥1379万，对比目标 ¥1430万</p>
              </div>
              <span class="badge badge-amber">低于计划 4%</span>
            </div>
            <div class="chart-wrap">
              <div class="chart-legend">
                <span><i class="legend-square booked"></i>已签约</span>
                <span><i class="legend-square target"></i>目标</span>
              </div>
              <div class="chart-layout">
                <div class="y-axis"><span>¥200万</span><span>¥150万</span><span>¥100万</span><span>¥50万</span><span>¥0</span></div>
                <div class="plot-area">
                  <svg viewBox="0 0 880 230" preserveAspectRatio="none" role="img" aria-label="收入趋势图">
                    <defs>
                      <linearGradient id="areaFill" x1="0" y1="0" x2="0" y2="1">
                        <stop offset="0%" stop-color="#8b7cf6" stop-opacity="0.2" />
                        <stop offset="100%" stop-color="#8b7cf6" stop-opacity="0" />
                      </linearGradient>
                      <pattern id="stripePattern" width="8" height="8" patternUnits="userSpaceOnUse" patternTransform="rotate(45)">
                        <line x1="0" y1="0" x2="0" y2="8" stroke="#d8d9de" stroke-width="1" opacity="0.45" />
                      </pattern>
                    </defs>
                    <g class="grid-lines">
                      <line v-for="y in [20,67,114,161,208]" :key="y" x1="0" :y1="y" x2="880" :y2="y" />
                    </g>
                    <path d="M 0 155 C 110 120, 160 128, 230 110 S 360 100, 450 105 S 610 78, 720 80 S 820 58, 880 45" class="target-line" />
                    <path :d="chartAreaPath" fill="url(#areaFill)" />
                    <path :d="chartAreaPath" fill="url(#stripePattern)" opacity="0.78" />
                    <path :d="chartPath" class="booked-line" />
                    <line x1="640" y1="0" x2="640" y2="210" class="hover-line" />
                    <circle cx="640" cy="145" r="4" class="point-dot" />
                  </svg>
                  <div class="chart-tooltip">
                    <strong>4月</strong>
                    <span><i class="legend-square target"></i>目标 <b>130</b></span>
                    <span><i class="legend-square booked"></i>签约 <b>88</b></span>
                  </div>
                  <div class="x-axis"><span v-for="m in ['8月','9月','10月','11月','12月','1月','2月','3月','4月','5月','6月','7月']" :key="m">{{ m }}</span></div>
                </div>
              </div>
            </div>
          </article>

          <article class="panel activities-panel">
            <div class="panel-header compact-header">
              <div><h2>近期活动</h2><p>已安排 4 项</p></div>
              <button class="icon-button"><MoreHorizontal :size="17" /></button>
            </div>
            <div class="activity-list">
              <div v-for="activity in activities" :key="activity.title" class="activity-row">
                <span class="activity-icon"><component :is="activity.icon" :size="17" stroke-width="1.7" /></span>
                <div class="activity-copy">
                  <div class="activity-title-line">
                    <strong>{{ activity.title }}</strong>
                    <span class="badge" :class="`badge-${activity.tone}`">{{ activity.status }}</span>
                  </div>
                  <small>{{ activity.org }}</small>
                </div>
                <div class="activity-meta"><time>{{ activity.time }}</time><span class="mini-avatar">{{ activity.owner }}</span></div>
              </div>
            </div>
            <div class="activity-footer"><span>今天到期 1 项 · 已逾期 1 项</span><span class="mini-avatar">MC</span></div>
          </article>
        </section>

        <section class="secondary-grid">
          <article class="panel flow-panel">
            <div class="panel-header">
              <div><h2>商机流转</h2><p>过去 8 周赢单 76 个 · 流失 26 个</p></div>
              <span class="badge badge-green">75% 赢单率</span>
            </div>
            <div class="bar-chart">
              <div class="bar-legend"><span><i class="legend-square lost"></i>流失</span><span><i class="legend-square won"></i>赢单</span></div>
              <div class="bar-body">
                <div class="bar-y"><span>20</span><span>15</span><span>10</span><span>5</span><span>0</span></div>
                <div class="bars">
                  <div class="bar-grid" v-for="i in 5" :key="i"></div>
                  <div v-for="(week, idx) in [9,10,9,14,14,15,14,17]" :key="idx" class="bar-column">
                    <div class="won-bar" :style="{ height: `${week * 8}px` }"></div>
                    <div class="lost-bar" :style="{ height: `${[3,2,4,3,5,2,4,3][idx] * 8}px` }"></div>
                    <span>W{{ 22 + idx }}</span>
                  </div>
                </div>
              </div>
            </div>
          </article>

          <article class="panel pipeline-panel">
            <div class="panel-header">
              <div><h2>开放销售管道</h2><p>28 个商机 · 总计 ¥842万</p></div>
              <span class="badge badge-blue"><span class="live-dot"></span>实时</span>
            </div>
            <div class="pipeline-table">
              <div class="pipeline-row pipeline-head">
                <span>阶段</span><span>商机</span><span>管道占比</span><span>金额</span><span>转化</span>
              </div>
              <div v-for="row in pipeline" :key="row.stage" class="pipeline-row">
                <strong>{{ row.stage }}</strong>
                <span>{{ row.deals }}</span>
                <div class="share-cell"><div class="share-track"><span :style="{ width: `${row.share * 2.3}%` }"></span></div><small>{{ row.share }}%</small></div>
                <strong>{{ row.value }}</strong>
                <span>{{ row.conversion }}</span>
              </div>
            </div>
            <div class="panel-footer-line"><span></span></div>
          </article>
        </section>
      </div>
    </main>
  </div>
</template>
