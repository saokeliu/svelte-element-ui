<script lang="ts">
	import '../app.css';
	import { page } from '$app/state';
	import { goto } from '$app/navigation';
	import { onMount, onDestroy } from 'svelte';
	import type { LayoutProps } from './$types';
	import { browser } from '$app/environment';
	

	let { children, data }: LayoutProps = $props();
	const loginIn = true;

	$effect(() => {
		const currentPath = page.url.pathname;

		// 未登录：访问非登录页 → 跳转到 /login
		if (!loginIn && currentPath !== '/login') {
			goto('/login');
		}

		// 已登录：访问登录页 → 跳转到首页 /
		if (loginIn && currentPath === '/login') {
			goto('/');
		}
	});

	onMount(() => {
		if (!browser) return;
	});
</script>

<svelte:head>
    <!-- 引入本地 Element UI 样式 -->
    <link rel="stylesheet" href="/element-ui/icon.scss">
</svelte:head>

{@render children()}

<style lang="scss">
	// :global(html),
	// :global(body) {
	// 	overflow: auto;
	// 	scrollbar-width: none; /* 火狐 */
	// 	-ms-overflow-style: none; /* IE */
	// }

	/* 全局隐藏所有滚动条 */
	// :global(::-webkit-scrollbar) {
	// 	display: none !important;
	// 	width: 0;
	// 	height: 0;
	// }
</style>
