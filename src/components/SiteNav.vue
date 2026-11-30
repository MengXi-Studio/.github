<script setup lang="ts">
import { onMounted, onUnmounted, ref } from 'vue'
import { RouterLink } from 'vue-router'
import { asset } from '@/utils/assets'
import { GithubIcon } from './icons'

const scrolled = ref(false)
const onScroll = (): void => {
  scrolled.value = window.scrollY > 8
}

onMounted(() => {
  onScroll()
  window.addEventListener('scroll', onScroll, { passive: true })
})
onUnmounted(() => window.removeEventListener('scroll', onScroll))
</script>

<template>
  <header class="site-nav" :class="{ scrolled }">
    <div class="site-nav-inner">
      <RouterLink to="/" class="nav-brand" aria-label="MengXi-Studio 首页">
        <img :src="asset('images/logo.png')" alt="MengXi-Studio" />
        <span class="nav-brand-text">
          <span class="nav-brand-name">梦曦工作室</span>
          <span class="nav-brand-sub">MENGXI-STUDIO</span>
        </span>
      </RouterLink>

      <nav class="nav-links" aria-label="主导航">
        <RouterLink class="nav-link" :to="{ path: '/', hash: '#projects' }">
          <span class="nav-index">01</span>工程件
        </RouterLink>
        <RouterLink class="nav-link" :to="{ path: '/', hash: '#about' }">
          <span class="nav-index">02</span>编者的话
        </RouterLink>
        <RouterLink class="nav-link" :to="{ path: '/', hash: '#community' }">
          <span class="nav-index">03</span>社群
        </RouterLink>
        <a
          class="nav-github"
          href="https://github.com/MengXi-Studio"
          target="_blank"
          rel="noopener noreferrer"
        >
          <GithubIcon />
          GitHub
        </a>
      </nav>
    </div>
  </header>
</template>
