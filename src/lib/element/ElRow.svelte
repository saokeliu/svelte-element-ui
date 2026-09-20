<script lang="ts">
	import type { Snippet } from 'svelte';
	import { setContext } from 'svelte';

	type RowJustify = 'start' | 'center' | 'end' | 'space-between' | 'space-around';
	type RowType = '' | 'flex';

	// 正确：解构 + ...rest 接收任意属性
	let {
		gutter = 0,
		type = '' as RowType,
		justify = 'start' as RowJustify,
		class: cls = '',
		children,
		...rest
	} = $props<{
		gutter?: number;
		type?: RowType;
		justify?: RowJustify;
		class?: string;
		children: Snippet;
		// 任意其他属性
		[key: string]: any;
	}>();

	setContext('el_row', () => ({ gutter }));

	const flexStyle = $derived(type === 'flex' ? `justify-content: ${justify};` : '');
	const gutterStyle = $derived(`margin-left: ${-gutter / 2}px; margin-right: ${-gutter / 2}px;`);
	const combinedStyle = $derived(`${gutterStyle} ${flexStyle}`);
</script>

<!-- 正确：展开 rest -->
<div
	class={`el_row ${cls}`}
	style={combinedStyle}
	{...rest}
>
	{@render children()}
</div>

<style lang="scss">
	.el_row {
		display: flex;
		flex-wrap: wrap;
		box-sizing: border-box;
		align-items: center;
	}
</style>