<script setup lang="ts">
import { computed, onBeforeUnmount, ref, watch } from 'vue'
import { asset } from '@/utils/assets'
import {
  projects,
  platformLabel,
  npmCount,
  docSites,
  type Platform,
} from '@/data/projects'
import { useLiveStats } from '@/utils/live-stats'
import ProjectCard from '@/components/ProjectCard.vue'

const { downloads: liveDownloads } = useLiveStats()

// npm 月下载合计：只累加已拉取成功的包，一个都没拉到（或全部失败）时展示占位符
const displayDownloads = computed(() => {
  const values = projects
    .map((p) => (p.npm ? liveDownloads.value[p.npm.pkg] : undefined))
    .filter((v): v is number => typeof v === 'number')
  return values.length ? values.reduce((sum, v) => sum + v, 0) : null
})

type Tab = '全部' | Platform
const tabs: Tab[] = ['全部', 'uni-app', 'uni-app x', '通用']
const active = ref<Tab>('全部')

const filtered = computed(() =>
  active.value === '全部' ? projects : projects.filter((p) => p.platform === active.value),
)

const counts = computed(() => {
  const map: Record<string, number> = { 全部: projects.length }
  for (const p of projects) map[p.platform] = (map[p.platform] ?? 0) + 1
  return map
})

const community = [
  { img: 'images/wechat-official-account-mengxi.jpg', title: '梦曦软件开发工作室', desc: '微信公众号 · 官方帐号' },
  { img: 'images/wechat-group-main.jpg', title: '微信总群', desc: '开源社区 · 总群' },
  { img: 'images/qq-group-560903974.jpg', title: 'QQ 交流群', desc: '560903974' },
  { img: 'images/qq-group-1058502344.jpg', title: 'QQ 交流群', desc: '1058502344' },
  { img: 'images/wechat-official-account.jpg', title: '微信公众号', desc: '关注获取动态' },
]

// 二维码点击放大（点击遮罩或按 Esc 关闭）
const preview = ref<{ img: string; title: string } | null>(null)

function openPreview(c: { img: string; title: string }): void {
  preview.value = { img: asset(c.img), title: c.title }
}

function closePreview(): void {
  preview.value = null
}

function onPreviewKeydown(e: KeyboardEvent): void {
  if (e.key === 'Escape') closePreview()
}

watch(preview, (v) => {
  document.body.style.overflow = v ? 'hidden' : ''
  if (v) window.addEventListener('keydown', onPreviewKeydown)
  else window.removeEventListener('keydown', onPreviewKeydown)
})

onBeforeUnmount(() => {
  document.body.style.overflow = ''
  window.removeEventListener('keydown', onPreviewKeydown)
})

const notes = [
  {
    title: '只做地基',
    desc: '不做全家桶，只补齐跨端与中后台开发里最容易重复造轮子的几块：路由、请求、状态、组件、中台框架与构建插件。每一件都足够小，也足够稳。',
  },
  {
    title: '对齐成熟心智',
    desc: 'API 贴着 vue-router、axios、Vant 设计，现有经验几乎零迁移成本；UTS 源码分发，由 uni-app x 编译链编译成各端原生实现。',
  },
  {
    title: '把话说明处',
    desc: '全部项目以 MIT 协议开源，文档与示例随版本同步更新。Issue、Pull Request 与勘误都欢迎，版本数据实时可查。',
  },
]
</script>

<template>
  <main>
    <!-- 卷首 -->
    <section class="masthead">
      <div class="container">
        <div class="masthead-meta">
          <span>MENGXI-STUDIO</span>
          <span>UNI-APP / UNI-APP X</span>
          <span>开源工程手册 · 2026</span>
        </div>

        <div class="masthead-body">
          <div>
            <p class="masthead-kicker">工程手册 · 卷一 / VOL. 01</p>
            <h1 class="masthead-title">让跨端开发<br />回到<em>工程本身</em></h1>
            <p class="masthead-lede">
              MengXi-Studio 只做跨端与中后台开发的地基——路由、请求、状态、组件、中台框架与构建插件。
              {{ projects.length }} 件开源工程，覆盖 uni-app、uni-app x 与 Vue 3 中后台，源码、文档与版本数据都摆在明面上。
            </p>
            <div class="hero-actions">
              <RouterLink class="btn btn-primary" :to="{ path: '/', hash: '#projects' }">
                浏览工程件
              </RouterLink>
              <a
                class="btn btn-ghost"
                href="https://github.com/MengXi-Studio"
                target="_blank"
                rel="noopener noreferrer"
              >
                GitHub 组织 <span class="btn-arrow">↗</span>
              </a>
            </div>
            <p class="hero-tags">uni-app 3.x　·　uni-app x　·　npm @meng-xi</p>
          </div>

          <aside class="masthead-aside" aria-label="手册信息">
            <div class="seal" aria-hidden="true">梦曦</div>
            <div>
              <div class="big-number">{{ projects.length }}</div>
              <div class="big-caption">Works in catalog / 收录工程件</div>
            </div>
            <dl class="spec-list">
              <div>
                <dt>npm 包</dt>
                <dd>{{ npmCount }}</dd>
              </div>
              <div>
                <dt>文档站</dt>
                <dd>{{ docSites }}</dd>
              </div>
              <div>
                <dt>协议</dt>
                <dd>MIT</dd>
              </div>
            </dl>
          </aside>
        </div>
      </div>
    </section>

    <!-- 刊记数据 -->
    <section class="container ledger-wrap">
      <div class="ledger" v-reveal.stagger>
        <div class="ledger-cell">
          <div class="ledger-label">npm 组件包</div>
          <div class="ledger-value" v-count-up>{{ npmCount }}</div>
        </div>
        <div class="ledger-cell">
          <div class="ledger-label">月度下载</div>
          <div class="ledger-value" v-count-up>
            {{ displayDownloads === null ? '—' : `${displayDownloads}+` }}
          </div>
        </div>
        <div class="ledger-cell">
          <div class="ledger-label">在线文档站</div>
          <div class="ledger-value" v-count-up>{{ docSites }}</div>
        </div>
      </div>
    </section>

    <!-- 工程件目录 -->
    <section id="projects" class="section">
      <div class="container">
        <div class="section-head" v-reveal>
          <div>
            <span class="kicker">§ 01 — Index</span>
            <h2 class="section-title">工程件目录</h2>
            <p class="section-desc">按平台筛选。每件工程都可直达源码、在线文档与实时版本数据。</p>
          </div>
          <p class="section-note">
            Catalog<br />
            {{ filtered.length }} / {{ projects.length }} items
          </p>
        </div>

        <div class="platform-tabs" role="tablist" v-reveal>
          <button
            v-for="t in tabs"
            :key="t"
            class="tab-btn"
            :class="{ active: active === t }"
            role="tab"
            :aria-selected="active === t"
            @click="active = t"
          >
            {{ t === '全部' ? '全部工程' : platformLabel[t] }}
            <span class="tab-count">{{ counts[t] ?? 0 }}</span>
          </button>
        </div>

        <TransitionGroup name="grid" tag="div" class="project-grid" v-reveal.stagger>
          <ProjectCard v-for="p in filtered" :key="p.slug" :project="p" />
        </TransitionGroup>
      </div>
    </section>

    <!-- 编者的话 -->
    <section id="about" class="section">
      <div class="container">
        <div class="section-head" v-reveal>
          <div>
            <span class="kicker">§ 02 — Editorial</span>
            <h2 class="section-title">编者的话</h2>
            <p class="section-desc">我们怎么选题、怎么定 API、怎么维护——三句话说明白。</p>
          </div>
          <p class="section-note">MengXi-Studio<br />Open source since 2024</p>
        </div>

        <div class="editorial">
          <aside class="editorial-aside" v-reveal>
            <p class="editorial-quote">「工具的价值，在于它让正确的事变得容易。」</p>
            <p class="editorial-sign">— MengXi-Studio</p>
          </aside>

          <div v-reveal.stagger>
            <article v-for="(n, i) in notes" :key="n.title" class="note">
              <span class="note-no">{{ String(i + 1).padStart(2, '0') }}</span>
              <div>
                <h3>{{ n.title }}</h3>
                <p>{{ n.desc }}</p>
              </div>
            </article>
          </div>
        </div>
      </div>
    </section>

    <!-- 附录 · 社群 -->
    <section id="community" class="section">
      <div class="container">
        <div class="section-head" v-reveal>
          <div>
            <span class="kicker">§ 03 — Appendix</span>
            <h2 class="section-title">附录 · 社群</h2>
            <p class="section-desc">欢迎愿意一起改善 uni-app 生态开发体验的朋友加入，把这一册继续写下去。</p>
          </div>
          <p class="section-note">
            Fig. 01–{{ String(community.length).padStart(2, '0') }}<br />点击放大
          </p>
        </div>

        <div class="plate-grid" v-reveal.stagger>
          <figure
            v-for="(c, i) in community"
            :key="c.img"
            class="plate"
            role="button"
            tabindex="0"
            :aria-label="`放大查看${c.title}二维码`"
            @click="openPreview(c)"
            @keydown.enter="openPreview(c)"
            @keydown.space.prevent="openPreview(c)"
          >
            <img :src="asset(c.img)" :alt="c.title" loading="lazy" />
            <figcaption class="plate-title">{{ c.title }}</figcaption>
            <span class="plate-desc">FIG. {{ String(i + 1).padStart(2, '0') }} · {{ c.desc }}</span>
          </figure>
        </div>
      </div>
    </section>

    <!-- 二维码放大预览 -->
    <Teleport to="body">
      <Transition name="lightbox">
        <div
          v-if="preview"
          class="lightbox"
          role="dialog"
          aria-modal="true"
          :aria-label="preview.title"
          @click="closePreview"
        >
          <div class="lightbox-backdrop" aria-hidden="true" />
          <div class="lightbox-body">
            <img :src="preview.img" :alt="preview.title" />
            <p>{{ preview.title }}</p>
            <button class="lightbox-close" aria-label="关闭预览" @click.stop="closePreview">×</button>
          </div>
        </div>
      </Transition>
    </Teleport>
  </main>
</template>
