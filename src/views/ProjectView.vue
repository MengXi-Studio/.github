<script setup lang="ts">
import { computed } from 'vue'
import { useRoute } from 'vue-router'
import { projects, platformClass, platformLabel } from '@/data/projects'
import { useLiveStats } from '@/utils/live-stats'
import ProjectCard from '@/components/ProjectCard.vue'
import CopyBlock from '@/components/CopyBlock.vue'
import { GithubIcon, BookIcon, PackageIcon, IssueIcon, CheckIcon, StarIcon } from '@/components/icons'

const route = useRoute()
const slug = computed(() => route.params.slug as string)
const project = computed(() => projects.find((p) => p.slug === slug.value))
const related = computed(() =>
  project.value
    ? projects.filter((p) => p.slug !== project.value!.slug && p.platform === project.value!.platform)
    : [],
)

const catalogNo = computed(() =>
  String(projects.findIndex((p) => p.slug === slug.value) + 1).padStart(2, '0'),
)

const {
  stars: liveStars,
  versions: liveVersions,
  dates: liveDates,
  downloads: liveDownloads,
} = useLiveStats()

// npm 版本 / 发布时间 / 下载量与仓库 stars 均取实时数据，拉取完成前展示占位符
const displayNpm = computed(() => {
  const npm = project.value?.npm
  if (!npm) return null
  return {
    version: liveVersions.value[npm.pkg],
    date: liveDates.value[npm.pkg],
    downloads: liveDownloads.value[npm.pkg],
  }
})

const displayStars = computed(() =>
  project.value ? liveStars.value[project.value.slug] : undefined,
)
</script>

<template>
  <main v-if="project" class="detail-page">
    <div class="container">
      <nav class="breadcrumb" aria-label="面包屑">
        <RouterLink to="/">目录</RouterLink>
        <span class="sep">/</span>
        <span>{{ catalogNo }}</span>
        <span class="sep">/</span>
        <span class="current">{{ project.name }}</span>
      </nav>

      <!-- 工程件页眉 -->
      <header class="detail-header" v-reveal>
        <div class="detail-top">
          <span class="platform-tag" :class="platformClass[project.platform]">
            {{ platformLabel[project.platform] }}
          </span>
          <span class="detail-no">CATALOG NO. {{ catalogNo }}</span>
        </div>
        <h1 class="detail-title">{{ project.name }}</h1>
        <p class="detail-desc">{{ project.description }}</p>

        <div class="spec-strip">
          <template v-if="project.npm && displayNpm">
            <div class="spec">
              <span class="spec-label">最新版本</span>
              <span class="spec-value">v{{ displayNpm.version ?? '—' }}</span>
            </div>
            <div class="spec">
              <span class="spec-label">发布日期</span>
              <span class="spec-value">{{ displayNpm.date ?? '—' }}</span>
            </div>
            <div class="spec">
              <span class="spec-label">月下载</span>
              <span class="spec-value">{{ displayNpm.downloads ?? '—' }}</span>
            </div>
            <div class="spec">
              <span class="spec-label">Stars</span>
              <span class="spec-value">
                <span class="stars-inline"><StarIcon />{{ displayStars ?? '—' }}</span>
              </span>
            </div>
          </template>
          <template v-else>
            <div class="spec">
              <span class="spec-label">获取方式</span>
              <span class="spec-value">GitHub<small>未发布 npm 包</small></span>
            </div>
            <div class="spec">
              <span class="spec-label">协议</span>
              <span class="spec-value">MIT</span>
            </div>
            <div class="spec">
              <span class="spec-label">Stars</span>
              <span class="spec-value">
                <span class="stars-inline"><StarIcon />{{ displayStars ?? '—' }}</span>
              </span>
            </div>
            <div class="spec">
              <span class="spec-label">问题反馈</span>
              <span class="spec-value">Issue</span>
            </div>
          </template>
        </div>
      </header>

      <!-- 功能特性 -->
      <section class="detail-section" v-reveal>
        <div class="sec-head">
          <span class="sec-no">01</span>
          <h2>功能特性</h2>
        </div>
        <div v-reveal.stagger>
          <div v-for="f in project.features" :key="f" class="feature-row">
            <span class="feature-check"><CheckIcon /></span>
            <p>{{ f }}</p>
          </div>
        </div>
      </section>

      <!-- 安装与用法 -->
      <section class="detail-section" v-reveal>
        <div class="sec-head">
          <span class="sec-no">02</span>
          <h2>安装与用法</h2>
        </div>
        <template v-if="project.install">
          <CopyBlock :command="project.install" :title="project.npm?.pkg" />
          <p v-if="project.installNote" class="note-inline">{{ project.installNote }}</p>
        </template>
        <p v-else class="note-inline">
          该项目未发布 npm 包，请前往
          <a :href="project.repo" target="_blank" rel="noopener noreferrer">GitHub 仓库</a>
          获取源码与使用方式。
        </p>
        <template v-if="project.usage">
          <CopyBlock v-if="project.usageLang === 'Shell'" :command="project.usage" title="Shell" />
          <pre v-else class="code-block"><code>{{ project.usage }}</code></pre>
        </template>
      </section>

      <!-- 适用场景 -->
      <section class="detail-section" v-reveal>
        <div class="sec-head">
          <span class="sec-no">03</span>
          <h2>适用场景</h2>
        </div>
        <div v-reveal.stagger>
          <div v-for="(u, i) in project.useCases" :key="u" class="scene-row">
            <span class="scene-no">{{ String(i + 1).padStart(2, '0') }}</span>
            <p>{{ u }}</p>
          </div>
        </div>
      </section>

      <!-- 相关链接 -->
      <section class="detail-section" v-reveal>
        <div class="sec-head">
          <span class="sec-no">04</span>
          <h2>相关链接</h2>
        </div>
        <div class="link-grid" v-reveal.stagger>
          <a class="link-card" :href="project.repo" target="_blank" rel="noopener noreferrer">
            <span class="link-icon"><GithubIcon /></span>
            <div>
              <h4>GitHub 仓库</h4>
              <p>MengXi-Studio/{{ project.slug }}</p>
            </div>
          </a>
          <a
            v-if="project.docs"
            class="link-card"
            :href="project.docs"
            target="_blank"
            rel="noopener noreferrer"
          >
            <span class="link-icon"><BookIcon /></span>
            <div>
              <h4>在线文档</h4>
              <p>{{ project.docs.replace('https://', '') }}</p>
            </div>
          </a>
          <a
            v-if="project.npm"
            class="link-card"
            :href="`https://www.npmjs.com/package/${project.npm.pkg}`"
            target="_blank"
            rel="noopener noreferrer"
          >
            <span class="link-icon"><PackageIcon /></span>
            <div>
              <h4>npm 包</h4>
              <p>{{ project.npm.pkg }}</p>
            </div>
          </a>
          <a
            class="link-card"
            :href="`${project.repo}/issues`"
            target="_blank"
            rel="noopener noreferrer"
          >
            <span class="link-icon"><IssueIcon /></span>
            <div>
              <h4>反馈 Issue</h4>
              <p>提交问题与建议</p>
            </div>
          </a>
        </div>
      </section>

      <!-- 同系列 -->
      <section v-if="related.length" class="detail-section" v-reveal>
        <div class="sec-head">
          <span class="sec-no">05</span>
          <h2>同平台工程</h2>
        </div>
        <div class="related-grid">
          <ProjectCard v-for="p in related" :key="p.slug" :project="p" />
        </div>
      </section>
    </div>
  </main>

  <!-- 未找到 -->
  <main v-else class="not-found">
    <p class="nf-mono">Error 404 / catalog missing</p>
    <h1 class="nf-title">此页缺号</h1>
    <p class="nf-desc">目录里没有这件工程，它可能已被移动或重命名。</p>
    <RouterLink to="/" class="btn btn-primary">返回目录</RouterLink>
  </main>
</template>
