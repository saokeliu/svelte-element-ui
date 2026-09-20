<script lang="ts">
	import { setContext } from 'svelte';
	import ElCheckbox from './ElCheckbox.svelte';

	let {
		value = $bindable([]),
		disabled = false,
		size = 'medium',
		border = false,
		fill = '',
		textColor = '',
		options = [],
		class: className = '',
		children,
		...restProps
	} = $props<{
		value?: any[];
		disabled?: boolean;
		size?: 'large' | 'medium' | 'small' | 'mini';
		border?: boolean;
		fill?: string;
		textColor?: string;
		options?: Array<{ label: string; value: any; disabled?: boolean }>;
		class?: string;
		[key: string]: any;
	}>();

	// 创建一个响应式对象作为上下文
	const groupContext = {
		get value() {
			return value;
		},
		set value(v: any[]) {
			value = v;
		},
		get disabled() {
			return disabled;
		},
		get size() {
			return size;
		},
		get border() {
			return border;
		},
		get fill() {
			return fill;
		},
		get textColor() {
			return textColor;
		}
	};

	// 提供上下文给子 Checkbox
	setContext('el-checkbox-group', groupContext);
</script>

<div class={['el-checkbox-group', className].filter(Boolean).join(' ')} {...restProps}>
	{#if options && options.length > 0}
		{#each options as option}
			<ElCheckbox
				label={option.value}
				disabled={option.disabled || disabled}
				size={size}
				border={border}
				bind:value={value}
			>
				{option.label}
			</ElCheckbox>
		{/each}
	{:else}
		{@render children?.()}
	{/if}
</div>

<style lang="scss">
	.el-checkbox-group {
		display: inline-flex;
		align-items: center;
		flex-wrap: wrap;
		gap: 8px;
	}
</style>