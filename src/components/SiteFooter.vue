<script setup lang="ts">
import { RouterLink } from 'vue-router'
import { asset } from '@/utils/assets'
import { projects } from '@/data/projects'

const docLinks = projects.filter(p => p.docs).map(p => ({ label: p.name, href: p.docs! }))
</script>

<template>
	<footer class="site-footer">
		<div class="container" v-reveal>
			<div class="footer-inner">
				<div>
					<div class="footer-brand">
						<img :src="asset('images/logo.png')" alt="MengXi-Studio" />

						<span>MengXi-Studio</span>
					</div>

					<p class="footer-desc">
						一本持续增补的开源工程手册：为跨端与中后台开发提供可复用的基建，全部以 MIT 协议发布。
					</p>
				</div>

				<div class="footer-links">
					<div class="footer-col">
						<h5>工程件</h5>

						<div class="footer-list">
							<RouterLink v-for="p in projects" :key="p.slug" :to="`/projects/${p.slug}`">
								{{ p.name }}
							</RouterLink>
						</div>
					</div>
					<div class="footer-col">
						<h5>文档</h5>

						<div class="footer-list">
							<a v-for="d in docLinks" :key="d.label" :href="d.href" target="_blank" rel="noopener noreferrer">
								{{ d.label }}
							</a>
						</div>
					</div>

					<div class="footer-col">
						<h5>档案</h5>

						<div class="footer-list">
							<a href="https://github.com/MengXi-Studio" target="_blank" rel="noopener noreferrer"> GitHub 组织 </a>

							<a href="https://www.npmjs.com/org/meng-xi" target="_blank" rel="noopener noreferrer"> npm 组织 </a>

							<a href="https://github.com/orgs/MengXi-Studio/issues" target="_blank" rel="noopener noreferrer"> 反馈 Issue </a>
						</div>
					</div>
				</div>
			</div>

			<div class="footer-bottom">
				<span>© 2026 MengXi-Studio · 基于 MIT License 发布</span>

				<div class="footer-meta">
					<a href="https://beian.miit.gov.cn/" target="_blank" rel="noopener noreferrer"> 湘ICP备2026007285号-2 </a>

					<a href="https://beian.mps.gov.cn/#/query/webSearch?code=43012102001464" target="_blank" rel="noopener noreferrer"> 湘公网安备43012102001464号 </a>

					<a href="https://github.com/MengXi-Studio/.github/blob/master/LICENSE" target="_blank" rel="noopener noreferrer"> MIT License </a>
				</div>
			</div>
		</div>
	</footer>
</template>
