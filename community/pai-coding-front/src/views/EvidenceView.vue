<template>
  <HeaderBar />

  <main class="evidence-page">
    <section class="evidence-hero page-shell">
      <div>
        <p class="eyebrow">ENGINEERING EVIDENCE</p>
        <h1>不只展示功能，<br />还展示它如何被证明。</h1>
      </div>
      <p>
        下列结果来自固定数据集、真实依赖链路或有边界压力测试。
        Mock、静态检查和真实端到端证据在项目中被明确区分。
      </p>
    </section>

    <section class="metric-grid page-shell" aria-label="项目核心验证指标">
      <MetricCard
        v-for="metric in metrics"
        :key="metric.label"
        v-bind="metric"
      />
    </section>

    <section class="evidence-section page-shell">
      <div class="section-heading">
        <p class="eyebrow">RESULTS BY CAPABILITY</p>
        <h2>结论、测试条件与能力边界放在一起</h2>
      </div>
      <div class="evidence-table" role="table" aria-label="工程验证结果">
        <div class="evidence-table__head" role="row">
          <span role="columnheader">能力</span>
          <span role="columnheader">验证方式</span>
          <span role="columnheader">实际结果</span>
          <span role="columnheader">结论边界</span>
        </div>
        <div
          v-for="item in evidence"
          :key="`${item.level}-${item.name}`"
          class="evidence-table__row"
          role="row"
        >
          <div role="cell">
            <span :class="['evidence-badge', `evidence-badge--${item.level.toLowerCase()}`]">
              {{ item.level }}
            </span>
            <strong>{{ item.name }}</strong>
          </div>
          <p role="cell">{{ item.method }}</p>
          <p class="evidence-table__result" role="cell">{{ item.result }}</p>
          <p role="cell">{{ item.boundary }}</p>
        </div>
      </div>
    </section>

    <section class="quality-section page-shell">
      <div class="section-heading">
        <p class="eyebrow">EVIDENCE LADDER</p>
        <h2>绿色输出不等于真实链路通过</h2>
      </div>
      <ol class="quality-ladder">
        <li v-for="level in levels" :key="level.name">
          <span>{{ level.name }}</span>
          <div>
            <strong>{{ level.title }}</strong>
            <p>{{ level.description }}</p>
          </div>
        </li>
      </ol>
    </section>

    <section class="boundary-section page-shell">
      <div>
        <p class="eyebrow">KNOWN BOUNDARIES</p>
        <h2>仍在继续验证的部分</h2>
      </div>
      <ul>
        <li>Agent 当前为同步 HTTP 门面，真实 SSE 与服务端协作取消仍在规划中。</li>
        <li>RAG 双 Generation 已完成代码与零服务回归，真实 PostgreSQL 并发切换仍待验证。</li>
        <li>本机结果用于证明设计与当前环境表现，不外推为生产集群容量。</li>
      </ul>
      <RouterLink to="/chat">体验受控 Agent <span>→</span></RouterLink>
    </section>
  </main>

  <Footer />
  <LoginDialog :clicked="loginDialogClicked" />
</template>

<script setup lang="ts">
import { provide, ref } from 'vue'
import { RouterLink } from 'vue-router'
import HeaderBar from '@/components/layout/HeaderBar.vue'
import Footer from '@/components/layout/Footer.vue'
import LoginDialog from '@/components/dialog/LoginDialog.vue'
import MetricCard from '@/shared/ui/MetricCard.vue'

interface Metric {
  label: string
  value: string
  detail?: string
}

type EvidenceLevel = 'L0' | 'L1' | 'L2' | 'L3' | 'L4'

interface EvidenceItem {
  name: string
  level: EvidenceLevel
  method: string
  result: string
  boundary: string
}

// 示例数据：请替换为项目真实验证结果
const metrics: Metric[] = [
  { label: '静态门禁', value: 'L0', detail: '类型、构建与敏感信息扫描' },
  { label: '单元与集成', value: 'L1–L2', detail: '分支、契约与 Spring 装配' },
  { label: '真实依赖', value: 'L3', detail: 'MySQL / Redis / RocketMQ / pgvector' },
  { label: '端到端', value: 'L4', detail: '请求量、延迟、积压与恢复' }
]

// 示例数据：请替换为项目真实验证结果
const evidence: EvidenceItem[] = [
  {
    name: '受控 Agent 同步 HTTP 门面',
    level: 'L3',
    method: '真实依赖链路 + 固定数据集调用',
    result: '同步请求链路可用（待补充具体结果）',
    boundary: '真实 SSE 与服务端协作取消仍在规划中'
  },
  {
    name: 'RAG 双 Generation',
    level: 'L2',
    method: '代码与零服务回归',
    result: '零服务回归通过（待补充具体结果）',
    boundary: '真实 PostgreSQL 并发切换仍待验证'
  },
  {
    name: '本机边界压测',
    level: 'L4',
    method: '本机环境有边界压力测试',
    result: '仅代表当前环境表现（待补充具体指标）',
    boundary: '不外推为生产集群容量'
  }
]

const levels = [
  {
    name: 'L0',
    title: '静态门禁',
    description: '类型、语法、配置、构建产物和敏感信息扫描。'
  },
  {
    name: 'L1',
    title: '单元测试',
    description: '验证分支、状态机和接口契约，不冒充真实中间件。'
  },
  {
    name: 'L2',
    title: '组件集成',
    description: '验证 Spring 装配、事务协作与进程内边界。'
  },
  {
    name: 'L3',
    title: '真实依赖',
    description: '连接 MySQL、Redis、RocketMQ、pgvector 或真实模型。'
  },
  {
    name: 'L4',
    title: '端到端与压测',
    description: '记录请求量、延迟、错误、积压、恢复和最终一致性。'
  }
]

const loginDialogClicked = ref(false)

const toggleLoginDialog = () => {
  loginDialogClicked.value = !loginDialogClicked.value
}

// 保持字符串 key，避免破坏 LoginDialog 内部的 inject('loginDialogClicked')
provide('loginDialogClicked', toggleLoginDialog)
</script>

<style scoped>
.evidence-page {
  padding-bottom: var(--space-16);
}

.eyebrow {
  color: var(--color-brand-strong);
  font-size: 0.7rem;
  font-weight: 780;
  letter-spacing: 0.15em;
}

.evidence-hero {
  display: grid;
  grid-template-columns: minmax(0, 1.2fr) minmax(17rem, 0.8fr);
  gap: clamp(2rem, 8vw, 7rem);
  align-items: end;
  padding-block: clamp(4.5rem, 10vw, 8rem);
}

h1,
h2 {
  font-family: var(--font-display);
}

h1 {
  margin-top: var(--space-5);
  font-size: clamp(2.6rem, 5vw, 4.9rem);
  font-weight: 780;
  letter-spacing: -0.06em;
  line-height: 1.04;
}

.evidence-hero > p {
  color: var(--color-text-secondary);
  line-height: 1.9;
}

.metric-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: var(--space-4);
}

.evidence-section,
.quality-section {
  padding-top: clamp(5rem, 10vw, 8rem);
}

.section-heading {
  max-width: 48rem;
}

.section-heading h2,
.boundary-section h2 {
  margin-top: var(--space-3);
  font-size: clamp(2rem, 4vw, 3.2rem);
  font-weight: 760;
  letter-spacing: -0.045em;
}

.evidence-table {
  overflow: hidden;
  margin-top: var(--space-10);
  border: 1px solid var(--color-border-subtle);
  border-radius: var(--radius-xl);
  background: var(--color-surface);
}

.evidence-table__head,
.evidence-table__row {
  display: grid;
  grid-template-columns: 0.75fr 1.35fr 1.25fr 1fr;
  gap: var(--space-5);
  padding: var(--space-5);
}

.evidence-table__head {
  background: var(--color-text);
  color: #aeb6ca;
  font-size: 0.62rem;
  font-weight: 750;
  letter-spacing: 0.1em;
}

.evidence-table__row + .evidence-table__row {
  border-top: 1px solid var(--color-border-subtle);
}

.evidence-table__row > div {
  display: flex;
  align-items: flex-start;
  gap: var(--space-3);
}

.evidence-table__row strong {
  font-size: 0.82rem;
}

.evidence-table__row p {
  margin: 0;
  color: var(--color-text-muted);
  font-size: 0.72rem;
  line-height: 1.65;
}

.evidence-table .evidence-table__result {
  color: var(--color-text-secondary);
  font-weight: 650;
}

.evidence-badge {
  flex: none;
  padding: 0.22rem 0.38rem;
  border-radius: 0.35rem;
  background: var(--color-border-subtle);
  color: var(--color-text-secondary);
  font-size: 0.58rem;
  font-weight: 800;
}

.evidence-badge--l4 {
  background: var(--color-accent-soft);
  color: #087463;
}

.evidence-badge--l3 {
  background: var(--color-brand-soft);
  color: var(--color-brand-strong);
}

.evidence-badge--l2 {
  background: #fff3dc;
  color: var(--color-warning);
}

.evidence-badge--l1 {
  background: var(--color-border-subtle);
  color: var(--color-text-secondary);
}

.evidence-badge--l0 {
  background: var(--color-border-subtle);
  color: var(--color-text-muted);
}

.quality-ladder {
  display: grid;
  grid-template-columns: repeat(5, minmax(0, 1fr));
  gap: 1px;
  overflow: hidden;
  margin: var(--space-10) 0 0;
  padding: 0;
  border: 1px solid var(--color-border-subtle);
  border-radius: var(--radius-xl);
  background: var(--color-border-subtle);
  list-style: none;
}

.quality-ladder li {
  padding: var(--space-5);
  background: var(--color-surface);
}

.quality-ladder li > span {
  display: grid;
  width: 2rem;
  height: 2rem;
  place-items: center;
  border-radius: var(--radius-sm);
  background: var(--color-brand-soft);
  color: var(--color-brand-strong);
  font-size: 0.72rem;
  font-weight: 800;
}

.quality-ladder strong {
  display: block;
  margin-top: var(--space-5);
  font-size: 0.84rem;
}

.quality-ladder p {
  margin: var(--space-2) 0 0;
  color: var(--color-text-muted);
  font-size: 0.72rem;
  line-height: 1.65;
}

.boundary-section {
  display: grid;
  grid-template-columns: 0.8fr 1.25fr auto;
  gap: clamp(2rem, 6vw, 5rem);
  align-items: center;
  margin-top: var(--space-16);
  padding: clamp(2rem, 5vw, 4rem);
  border-radius: var(--radius-xl);
  background: linear-gradient(135deg, #eae7ff, #e7faf6);
}

.boundary-section ul {
  display: grid;
  gap: var(--space-3);
  margin: 0;
  padding: 0;
  list-style: none;
}

.boundary-section li {
  position: relative;
  padding-left: var(--space-5);
  color: var(--color-text-secondary);
  font-size: 0.78rem;
  line-height: 1.7;
}

.boundary-section li::before {
  position: absolute;
  top: 0.55rem;
  left: 0;
  width: 0.4rem;
  height: 0.4rem;
  border-radius: 999px;
  background: var(--color-brand);
  content: '';
}

.boundary-section > a {
  display: flex;
  min-width: 10rem;
  justify-content: space-between;
  padding: 0.8rem 1rem;
  border-radius: var(--radius-sm);
  background: var(--color-text);
  color: white;
  font-size: 0.78rem;
  font-weight: 700;
  text-decoration: none;
}

@media (max-width: 980px) {
  .metric-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .evidence-table__head {
    position: absolute;
    width: 1px;
    height: 1px;
    margin: -1px;
    padding: 0;
    overflow: hidden;
    clip: rect(0 0 0 0);
    clip-path: inset(50%);
    white-space: nowrap;
    border: 0;
  }

  .evidence-table__row {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .quality-ladder {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }

  .boundary-section {
    grid-template-columns: 1fr;
  }

  .boundary-section > a {
    width: fit-content;
  }
}

@media (max-width: 640px) {
  .evidence-hero {
    grid-template-columns: 1fr;
    padding-block: 3.5rem;
  }

  .metric-grid,
  .evidence-table__row,
  .quality-ladder {
    grid-template-columns: 1fr;
  }

  .evidence-table__row {
    gap: var(--space-3);
  }
}
</style>
