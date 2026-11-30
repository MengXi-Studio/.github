<script setup lang="ts">
import { RouterLink } from 'vue-router'
</script>

<template>
  <main class="not-found">
    <p class="nf-mono">Error 404 / page missing</p>
    <h1 class="nf-title">此页缺号</h1>
    <p class="nf-desc">你要找的页面不在这一册里，可能已被移动或重命名。</p>
    <RouterLink to="/" class="btn btn-primary">返回目录</RouterLink>
  </main>
</template>
