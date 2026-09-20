<script lang="ts">
	import { getContext } from 'svelte';

	let {
		value = $bindable(false),
		checked: propChecked = undefined,
		label = '',
		disabled = false,
		size: propSize = 'medium',
		border = false,
		indeterminate = false,
		class: className = '',
		children,
		onclick: externalOnClick, // 添加外部 onclick
		...restProps
	} = $props<{
		value?: any;
		checked?: boolean;
		label?: string | number;
		disabled?: boolean;
		size?: 'large' | 'medium' | 'small' | 'mini';
		border?: boolean;
		indeterminate?: boolean;
		class?: string;
		onclick?: (e: Event) => void;
		[key: string]: any;
	}>();

	// 从表单上下文获取尺寸和禁用状态
	const formContext = getContext<{ size?: string; disabled?: boolean }>('el-form');
	// 从 CheckboxGroup 上下文获取状态
	const checkboxGroupContext = getContext<{
		value: any[];
		disabled: boolean;
		size: string;
		border: boolean;
		fill: string;
		textColor: string;
	}>('el-checkbox-group');

	// 判断是否在 CheckboxGroup 中
	const isInGroup = $derived(!!checkboxGroupContext);

	// 获取实际的值（优先使用 Group 的 value）
	const actualValue = $derived(isInGroup ? checkboxGroupContext.value : value);
	const actualDisabled = $derived(isInGroup ? checkboxGroupContext.disabled : disabled);
	const actualBorder = $derived(isInGroup ? checkboxGroupContext.border : border);

	const formSize = $derived(formContext?.size || 'medium');
	const isFormDisabled = $derived(formContext?.disabled || false);

	// 获取实际尺寸
	const groupSize = $derived(isInGroup ? checkboxGroupContext.size : null);
	const finalSize = $derived(propSize || groupSize || formSize);
	const finalDisabled = $derived(actualDisabled || isFormDisabled);
	const finalBorder = $derived(actualBorder);

	// 计算是否选中 - 优先使用 propChecked
	const isChecked = $derived(() => {
		// 如果传入了 checked 属性，直接使用它
		if (propChecked !== undefined) {
			return propChecked;
		}
		// 否则根据实际值计算
		if (isInGroup && Array.isArray(actualValue)) {
			return actualValue.includes(label);
		}
		if (Array.isArray(actualValue)) {
			return actualValue.includes(label);
		}
		if (typeof actualValue === 'boolean') {
			return actualValue;
		}
		return actualValue === label;
	});

	const checkboxSize = $derived(
		finalSize === 'large'
			? 'large'
			: finalSize === 'small'
				? 'small'
				: finalSize === 'mini'
					? 'mini'
					: 'medium'
	);

	function handleClick(e: Event) {
		e.stopPropagation();
		e.preventDefault();

		// 如果有外部传入的 onclick，先调用它
		if (externalOnClick) {
			externalOnClick(e);
			return;
		}

		if (finalDisabled) return;

		// 如果传入了 checked 属性（全选场景），不修改内部状态
		if (propChecked !== undefined) {
			return;
		}

		if (isInGroup && checkboxGroupContext) {
			// 在 Group 中，修改 Group 的 value
			const currentValue = checkboxGroupContext.value;
			if (currentValue.includes(label)) {
				checkboxGroupContext.value = currentValue.filter((v: any) => v !== label);
			} else {
				checkboxGroupContext.value = [...currentValue, label];
			}
		} else if (Array.isArray(value)) {
			if (value.includes(label)) {
				value = value.filter((v: any) => v !== label);
			} else {
				value = [...value, label];
			}
		} else if (typeof value === 'boolean') {
			value = !value;
		} else {
			value = label;
		}
	}
</script>

<label
	class={[
		'el-checkbox',
		checkboxSize !== 'medium' ? `el-checkbox--${checkboxSize}` : '',
		isChecked() ? 'is-checked' : '',
		finalDisabled ? 'is-disabled' : '',
		finalBorder ? 'is-bordered' : '',
		indeterminate ? 'is-indeterminate' : '',
		className
	]
		.filter(Boolean)
		.join(' ')}
	onclick={handleClick}
	{...restProps}
>
	<span class="el-checkbox__input">
		<span class="el-checkbox__inner"></span>
		<input
			type="checkbox"
			class="el-checkbox__original"
			checked={isChecked()}
			disabled={finalDisabled}
			onchange={handleClick}
		/>
	</span>
	<span class="el-checkbox__label">
		{#if children}
			{@render children()}
		{:else}
			{label}
		{/if}
	</span>
</label>

<style lang="scss">
	.el-checkbox {
		color: #606266;
		font-weight: 500;
		font-size: 14px;
		position: relative;
		cursor: pointer;
		display: inline-flex;
		align-items: center;
		white-space: nowrap;
		user-select: none;
		margin-right: 30px;

		&:last-child {
			margin-right: 0;
		}

		// 选中状态
		&.is-checked {
			:global(.el-checkbox__inner) {
				background-color: #409eff !important;
				border-color: #409eff !important;

				&::after {
					transform: rotate(45deg) scaleY(1) !important;
				}
			}
		}

		// 半选状态
		&.is-indeterminate {
			:global(.el-checkbox__inner) {
				background-color: #409eff !important;
				border-color: #409eff !important;

				&::before {
					content: '';
					position: absolute;
					display: block;
					background-color: #fff !important;
					height: 2px;
					transform: scale(0.5);
					left: 0;
					right: 0;
					top: 5px;
				}

				&::after {
					display: none !important;
				}
			}
		}

		// 禁用状态
		&.is-disabled {
			cursor: not-allowed;
			color: #c0c4cc;

			:global(.el-checkbox__inner) {
				background-color: #edf2fc !important;
				border-color: #dcdfe6 !important;
			}

			&.is-checked {
				:global(.el-checkbox__inner) {
					background-color: #f2f6fc !important;
					border-color: #dcdfe6 !important;

					&::after {
						border-color: #c0c4cc !important;
					}
				}
			}
		}

		// 带边框
		&.is-bordered {
			padding: 9px 20px 9px 10px;
			border-radius: 4px;
			border: 1px solid #dcdfe6;
			box-sizing: border-box;
			line-height: normal;
			height: 40px;

			&.is-checked {
				border-color: #409eff;
			}

			&.is-disabled {
				border-color: #e4e7ed;
				cursor: not-allowed;
			}
		}

		// 尺寸 - 大
		&.el-checkbox--large {
			font-size: 16px;

			:global(.el-checkbox__input) {
				width: 16px;
				height: 16px;
			}

			:global(.el-checkbox__inner) {
				width: 16px;
				height: 16px;
			}

			&.is-bordered {
				padding: 12px 20px 12px 10px;
				height: 44px;
			}
		}

		// 尺寸 - 小
		&.el-checkbox--small {
			font-size: 12px;

			:global(.el-checkbox__input) {
				width: 12px;
				height: 12px;
			}

			:global(.el-checkbox__inner) {
				width: 12px;
				height: 12px;
			}

			&.is-bordered {
				padding: 8px 15px 8px 10px;
				height: 32px;
			}
		}

		// 尺寸 - 迷你
		&.el-checkbox--mini {
			font-size: 12px;

			:global(.el-checkbox__input) {
				width: 12px;
				height: 12px;
			}

			:global(.el-checkbox__inner) {
				width: 12px;
				height: 12px;
			}

			&.is-bordered {
				padding: 6px 15px 6px 10px;
				height: 28px;
			}
		}

		// 基础样式
		:global(.el-checkbox__input) {
			white-space: nowrap;
			cursor: pointer;
			outline: none;
			display: inline-flex;
			align-items: center;
			line-height: 1;
			position: relative;
			vertical-align: middle;

			:global(.el-checkbox__inner) {
				display: inline-block;
				position: relative;
				border: 1px solid #dcdfe6;
				border-radius: 2px;
				box-sizing: border-box;
				width: 14px;
				height: 14px;
				background-color: #fff;
				z-index: 1;
				transition:
					border-color 0.25s cubic-bezier(0.71, -0.46, 0.29, 1.46),
					background-color 0.25s cubic-bezier(0.71, -0.46, 0.29, 1.46);

				&::after {
					box-sizing: content-box;
					content: '';
					border: 1px solid #fff;
					border-left: 0;
					border-top: 0;
					height: 7px;
					left: 4px;
					position: absolute;
					top: 1px;
					transform: rotate(45deg) scaleY(0);
					width: 3px;
					transition: transform 0.15s ease-in 0.05s;
					transform-origin: center;
				}
			}

			:global(.el-checkbox__original) {
				opacity: 0;
				outline: none;
				position: absolute;
				margin: 0;
				width: 0;
				height: 0;
				z-index: -1;
			}
		}

		:global(.el-checkbox__label) {
			display: inline-flex;
			align-items: center;
			font-size: 14px;
			padding-left: 8px;
			line-height: 1;
		}
	}
</style>
