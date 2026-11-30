<script setup lang="ts">
import { computed } from 'vue'
import { RouterLink } from 'vue-router'
import { projects, platformClass, platformLabel, type Project } from '@/data/projects'
import { useLiveStats } from '@/utils/live-stats'
import { StarIcon } from './icons'

const props = defineProps<{ project: Project }>()

const { stars: liveStars } = useLiveStats()
const displayStars = computed(() => liveStars.value[props.project.slug])

// 目录序号：按 projects 中的编目顺序固定，与筛选无关
const catalogNo = computed(() => {
  const i = projects.findIndex((p) => p.slug === props.project.slug)
  return String(i + 1).padStart(2, '0')
})
</script>

<template>
  <article class="project-card">
    <div class="card-top">
      <span class="card-no">NO. {{ catalogNo }}</span>
      <span class="platform-tag" :class="platformClass[project.platform]">
        {{ platformLabel[project.platform] }}
      </span>
    </div>

    <h3 class="card-name">
      <RouterLink :to="`/projects/${project.slug}`">{{ project.name }}</RouterLink>
    </h3>

    <p class="card-tagline">{{ project.tagline }}</p>

    <div class="card-foot">
      <span class="card-stars">
        <StarIcon />
        {{ displayStars ?? '—' }}
      </span>
      <div class="card-links">
        <a
          v-if="project.docs"
          class="card-link"
          :href="project.docs"
          target="_blank"
          rel="noopener noreferrer"
        >
          文档 ↗
        </a>
        <a class="card-link" :href="project.repo" target="_blank" rel="noopener noreferrer">
          仓库 ↗
        </a>
        <RouterLink class="card-link" :to="`/projects/${project.slug}`">详情 →</RouterLink>
      </div>
    </div>
  </article>
</template>
