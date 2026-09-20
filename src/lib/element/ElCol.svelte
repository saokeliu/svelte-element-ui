<script lang="ts">
	import type { Snippet } from 'svelte';
	import { getContext, onMount } from 'svelte';

	let {
		span = 24,
		offset = 0,
		xs,
		sm,
		md,
		lg,
		xl,
		class: cls = '',
		children,
		...rest
	} = $props<{
		span?: number;
		offset?: number;
		xs?: number;
		sm?: number;
		md?: number;
		lg?: number;
		xl?: number;
		class?: string;
		children: Snippet;
		[key: string]: any;
	}>();

	const ctx = getContext<() => { gutter: number }>('el_row');
	const getCtx = ctx ?? (() => ({ gutter: 0 }));
	const gutter = $derived(getCtx().gutter);

	// 计算样式值
	const padding = $derived(`${gutter / 2}px`);
	const offsetWidth = $derived(`${(offset / 24) * 100}%`);

	// 响应式宽度状态
	let currentWidth = $state('');

	// 获取当前断点对应的宽度百分比
	function getCurrentWidth(): string {
		const width = window.innerWidth;

		// 根据断点返回对应的宽度百分比
		if (width < 768 && xs !== undefined) return `${(xs / 24) * 100}%`;
		if (width >= 768 && width < 992 && sm !== undefined) return `${(sm / 24) * 100}%`;
		if (width >= 992 && width < 1200 && md !== undefined) return `${(md / 24) * 100}%`;
		if (width >= 1200 && width < 1920 && lg !== undefined) return `${(lg / 24) * 100}%`;
		if (width >= 1920 && xl !== undefined) return `${(xl / 24) * 100}%`;

		// 没有匹配的断点时，使用默认的 span
		return `${(span / 24) * 100}%`;
	}

	// 更新宽度
	function updateWidth() {
		currentWidth = getCurrentWidth();
	}

	onMount(() => {
		updateWidth();
		window.addEventListener('resize', updateWidth);
		return () => window.removeEventListener('resize', updateWidth);
	});
</script>

<div
	class={`el_col ${cls}`}
	style:width={currentWidth}
	style:padding-left={padding}
	style:padding-right={padding}
	style:margin-left={offsetWidth}
	{...rest}
>
	{@render children()}
</div>

<style lang="scss">
	.el_col {
		box-sizing: border-box;
		margin: 0.3rem 0;
	}
</style>
