<script lang="ts">
	import { getContext } from 'svelte';

	let {
		value = $bindable(false),
		disabled = false,
		size: propSize = 'medium',
		activeText = '',
		inactiveText = '',
		activeColor = '#409eff',
		inactiveColor = '#dcdfe6',
		activeValue = true,
		inactiveValue = false,
		class: className = '',
		// 事件相关
		onchange,
		onclick,
		onfocus,
		onblur,
		...restProps
	} = $props<{
		value?: any;
		disabled?: boolean;
		size?: 'large' | 'medium' | 'small' | 'mini';
		activeText?: string;
		inactiveText?: string;
		activeColor?: string;
		inactiveColor?: string;
		activeValue?: any;
		inactiveValue?: any;
		class?: string;
		onchange?: (value: any) => void;
		onclick?: (event: MouseEvent) => void;
		onfocus?: (event: FocusEvent) => void;
		onblur?: (event: FocusEvent) => void;
		[key: string]: any;
	}>();

	// 从表单上下文获取尺寸和禁用状态
	const formContext = getContext<{ size?: string; disabled?: boolean }>('el-form');
	const formSize = $derived(formContext?.size || 'medium');
	const isFormDisabled = $derived(formContext?.disabled || false);
	const finalSize = $derived(propSize || formSize);
	const finalDisabled = $derived(disabled || isFormDisabled);

	const isChecked = $derived(value === activeValue);
	const switchSize = $derived(
		finalSize === 'large'
			? 'large'
			: finalSize === 'small'
				? 'small'
				: finalSize === 'mini'
					? 'mini'
					: 'medium'
	);

	// 处理点击事件
	function handleClick(event: MouseEvent) {
		if (finalDisabled) return;
		
		// 计算新值
		const newValue = isChecked ? inactiveValue : activeValue;
		const oldValue = value;
		
		// 更新值
		value = newValue;
		
		// 触发 onclick 事件
		onclick?.(event);
		
		// 触发 onchange 事件（值改变时）
		if (newValue !== oldValue) {
			onchange?.(newValue);
		}
	}

	// 处理键盘事件（支持 Enter 和 Space 键）
	function handleKeydown(event: KeyboardEvent) {
		if (finalDisabled) return;
		if (event.key === 'Enter' || event.key === ' ') {
			event.preventDefault();
			handleClick(event as any);
		}
	}
</script>

<!-- svelte-ignore a11y_click_events_have_key_events -->
<!-- svelte-ignore a11y_no_static_element_interactions -->
<label
	class={[
		'el_switch',
		`el_switch_${switchSize}`,
		isChecked ? 'is_checked' : '',
		finalDisabled ? 'is_disabled' : '',
		className
	]
		.filter(Boolean)
		.join(' ')}
	style:--switch-active-color={activeColor}
	style:--switch-inactive-color={inactiveColor}
	role="switch"
	aria-checked={isChecked}
	aria-disabled={finalDisabled}
	tabindex={finalDisabled ? -1 : 0}
	onkeydown={handleKeydown}
	onfocus={onfocus}
	onblur={onblur}
	{...restProps}
>
	<span class="el_switch_core" onclick={handleClick}>
		<span class="el_switch_action"></span>
	</span>
	{#if activeText || inactiveText}
		<span class="el_switch_text">
			{isChecked ? activeText : inactiveText}
		</span>
	{/if}
</label>

<style lang="scss">
	.el_switch {
		display: inline-flex;
		align-items: center;
		cursor: pointer;
		outline: none;
		user-select: none;

		&:focus-visible {
			.el_switch_core {
				box-shadow: 0 0 0 2px rgba(64, 158, 255, 0.4);
			}
		}

		&.is_disabled {
			cursor: not-allowed;
			opacity: 0.6;
		}

		&_large {
			.el_switch_core {
				width: 46px;
				height: 24px;

				.el_switch_action {
					width: 20px;
					height: 20px;
				}
			}
			&.is_checked .el_switch_action {
				transform: translateX(22px);
			}
		}

		&_medium {
			.el_switch_core {
				width: 40px;
				height: 20px;

				.el_switch_action {
					width: 16px;
					height: 16px;
				}
			}
			&.is_checked .el_switch_action {
				transform: translateX(20px);
			}
		}

		&_small {
			.el_switch_core {
				width: 34px;
				height: 18px;

				.el_switch_action {
					width: 14px;
					height: 14px;
				}
			}
			&.is_checked .el_switch_action {
				transform: translateX(16px);
			}
		}

		&_mini {
			.el_switch_core {
				width: 28px;
				height: 16px;

				.el_switch_action {
					width: 12px;
					height: 12px;
				}
			}
			&.is_checked .el_switch_action {
				transform: translateX(12px);
			}
		}

		.el_switch_core {
			position: relative;
			display: inline-block;
			border-radius: 20px;
			background-color: var(--switch-inactive-color, #dcdfe6);
			transition: all 0.3s;
			cursor: pointer;
			flex-shrink: 0;

			.el_switch_action {
				position: absolute;
				top: 2px;
				left: 2px;
				border-radius: 50%;
				background-color: #fff;
				transition: all 0.3s;
				box-shadow: 0 1px 3px rgba(0, 0, 0, 0.3);
			}
		}

		&.is_checked .el_switch_core {
			background-color: var(--switch-active-color, #409eff);
		}

		.el_switch_text {
			margin-left: 8px;
			font-size: 14px;
			color: #606266;
			user-select: none;
		}
	}
</style>