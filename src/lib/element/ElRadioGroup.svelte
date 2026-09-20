<script lang="ts">
	import { setContext } from 'svelte';

	let {
		value = $bindable(''),
		disabled = false,
		size = 'medium',
		border = false,
		fill = '',
		textColor = '',
		class: className = '',
		children,
		...restProps
	} = $props<{
		value?: any;
		disabled?: boolean;
		size?: 'large' | 'medium' | 'small' | 'mini';
		border?: boolean;
		fill?: string;
		textColor?: string;
		class?: string;
		[key: string]: any;
	}>();

	// 创建一个响应式对象，使用 getter/setter 确保响应式
	const groupContext = {
		get value() {
			return value;
		},
		set value(v: any) {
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

	// 提供上下文给子 Radio
	setContext('el-radio-group', groupContext);
</script>

<div class={['el_radio_group', className].filter(Boolean).join(' ')} {...restProps}>
	{@render children?.()}
</div>

<style lang="scss">
	.el_radio_group {
		display: inline-flex;
		align-items: center;
		flex-wrap: wrap;
		gap: 8px;
	}
</style>