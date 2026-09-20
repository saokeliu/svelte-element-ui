<script lang="ts">
	import { getContext } from 'svelte';

	let {
		value = $bindable(''),
		label = '',
		disabled = false,
		size: propSize = 'medium',
		border = false,
		class: className = '',
		children,
		...restProps
	} = $props<{
		value?: any;
		label?: string | number;
		disabled?: boolean;
		size?: 'large' | 'medium' | 'small' | 'mini';
		border?: boolean;
		class?: string;
		[key: string]: any;
	}>();

	// 从表单上下文获取尺寸和禁用状态
	const formContext = getContext<{ size?: string; disabled?: boolean }>('el-form');
	// 从 RadioGroup 上下文获取状态
	const radioGroupContext = getContext<{ 
		value: any; 
		disabled: boolean; 
		size: string;
		border: boolean;
		fill: string;
		textColor: string;
	}>('el-radio-group');

	// 判断是否在 RadioGroup 中
	const isInGroup = $derived(!!radioGroupContext);
	
	// 获取实际的值（优先使用 Group 的 value）
	const actualValue = $derived(isInGroup ? radioGroupContext.value : value);
	const actualDisabled = $derived(isInGroup ? radioGroupContext.disabled : disabled);
	const actualBorder = $derived(isInGroup ? radioGroupContext.border : border);
	
	const formSize = $derived(formContext?.size || 'medium');
	const isFormDisabled = $derived(formContext?.disabled || false);
	
	// 获取实际尺寸 - 优先使用 Group 的 size，然后是 props 的 size，最后是 form 的 size
	let groupSize = $derived(isInGroup ? radioGroupContext.size : null);
	const finalSize = $derived(groupSize || propSize || formSize);
	const finalDisabled = $derived(actualDisabled || isFormDisabled);
	const finalBorder = $derived(actualBorder);

	const isChecked = $derived(actualValue === label);
	
	// 计算 radio 尺寸类名
	const radioSizeClass = $derived(() => {
		if (finalSize === 'large') return 'el_radio--large';
		if (finalSize === 'small') return 'el_radio--small';
		if (finalSize === 'mini') return 'el_radio--mini';
		return 'el_radio--medium';
	});

	function handleClick(e: Event) {
		e.stopPropagation();
		if (!finalDisabled && !isChecked) {
			if (isInGroup) {
				// 如果在 Group 中，直接修改 Group 的值
				radioGroupContext.value = label;
			} else {
				value = label;
			}
		}
	}
</script>

<label
	class={[
		'el_radio',
		radioSizeClass(),
		isChecked ? 'is-checked' : '',
		finalDisabled ? 'is-disabled' : '',
		finalBorder ? 'is-bordered' : '',
		className
	].filter(Boolean).join(' ')}
	onclick={handleClick}
	{...restProps}
>
	<span class="el_radio__input">
		<span class="el_radio__inner"></span>
	</span>
	<span class="el_radio__label">
		{#if children}
			{@render children()}
		{:else}
			{label}
		{/if}
	</span>
</label>

<style lang="scss">
	.el_radio {
		display: inline-flex;
		align-items: center;
		cursor: pointer;
		margin-right: 16px;
		font-size: 14px;
		color: #606266;
		user-select: none;
		vertical-align: middle;

		// 悬停效果
		&:hover:not(.is-disabled) {
			:global(.el_radio__inner) {
				border-color: #409eff;
			}
		}

		// 禁用状态
		&.is-disabled {
			cursor: not-allowed;
			color: #c0c4cc;

			:global(.el_radio__inner) {
				border-color: #e4e7ed;
				background-color: #f5f7fa;
				
				&::after {
					background-color: #c0c4cc;
				}
			}
		}

		// 选中状态
		&.is-checked {
			:global(.el_radio__inner) {
				border-color: #409eff !important;
				background-color: #409eff !important;
				
				&::after {
					transform: translate(-50%, -50%) scale(1) !important;
				}
			}
		}

		// 带边框
		&.is-bordered {
			padding: 8px 15px;
			border: 1px solid #dcdfe6;
			border-radius: 4px;
			transition: border-color 0.2s;
			
			&.is-checked {
				border-color: #409eff;
			}
		}

		// 错误状态 - 由父级 ElFormItem 的 .is-error 类控制
		:global(.el_form_item.is_error) & {
			:global(.el_radio__inner) {
				border-color: #f56c6c !important;
			}
			// 如果选中状态下也有错误，保持选中样式但边框变红
			&.is-checked {
				:global(.el_radio__inner) {
					border-color: #f56c6c !important;
					background-color: #f56c6c !important;
				}
			}
		}

		// 尺寸 - 大
		&.el_radio--large {
			font-size: 16px;
			
			:global(.el_radio__input) {
				width: 16px;
				height: 16px;
			}
			:global(.el_radio__label) {
				font-size: 16px;
				line-height: 16px;
			}
		}

		// 尺寸 - 中
		&.el_radio--medium {
			font-size: 14px;
			
			:global(.el_radio__input) {
				width: 14px;
				height: 14px;
			}
			:global(.el_radio__label) {
				font-size: 14px;
				line-height: 14px;
			}
		}

		// 尺寸 - 小
		&.el_radio--small {
			font-size: 13px;
			
			:global(.el_radio__input) {
				width: 12px;
				height: 12px;
			}
			:global(.el_radio__label) {
				font-size: 13px;
				line-height: 12px;
			}
		}

		// 尺寸 - 迷你
		&.el_radio--mini {
			font-size: 12px;
			
			:global(.el_radio__input) {
				width: 12px;
				height: 12px;
			}
			:global(.el_radio__label) {
				font-size: 12px;
				line-height: 12px;
			}
		}

		// 输入框容器
		:global(.el_radio__input) {
			position: relative;
			display: inline-flex;
			align-items: center;
			justify-content: center;
			margin-right: 8px;
			flex-shrink: 0;

			// 圆形按钮
			:global(.el_radio__inner) {
				display: inline-block;
				width: 100%;
				height: 100%;
				border: 1px solid #dcdfe6;
				border-radius: 50%;
				background-color: #fff;
				position: relative;
				transition: all 0.2s;
				box-sizing: border-box;

				// 内部圆点
				&::after {
					content: '';
					position: absolute;
					top: 50%;
					left: 50%;
					width: 50%;
					height: 50%;
					border-radius: 50%;
					background-color: #fff;
					transform: translate(-50%, -50%) scale(0);
					transition: transform 0.2s;
				}
			}
		}

		// 标签文字
		:global(.el_radio__label) {
			display: inline-flex;
			align-items: center;
			line-height: 1;
		}
	}
</style>