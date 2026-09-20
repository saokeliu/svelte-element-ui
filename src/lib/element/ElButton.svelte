<script lang="ts">
	import { getContext } from 'svelte';

	let {
		type = 'default',
		size: propSize = 'medium',
		plain = false,
		round = false,
		circle = false,
		loading = false,
		disabled = false,
		icon = '',
		color = '',
		bgColor = '',
		borderColor = '',
		nativeType = 'button',
		class: className = '',
		children,
		onclick,
		...restProps
	} = $props<{
		type?: 'primary' | 'success' | 'warning' | 'danger' | 'info' | 'default' | 'text' | any;
		size?: 'large' | 'medium' | 'small' | 'mini';
		plain?: boolean;
		round?: boolean;
		circle?: boolean;
		loading?: boolean;
		disabled?: boolean;
		icon?: string;
		color?: string;
		bgColor?: string;
		borderColor?: string;
		nativeType?: 'button' | 'submit' | 'reset';
		class?: string;
		onclick?: (e: MouseEvent) => void;
		[key: string]: any;
	}>();

	// 从表单上下文获取尺寸和禁用状态
	const formContext = getContext<{ size?: string; disabled?: boolean }>('el-form');
	const formSize = $derived(formContext?.size || 'medium');
	const isFormDisabled = $derived(formContext?.disabled || false);
	const finalSize = $derived(propSize || formSize);
	const finalDisabled = $derived(disabled || isFormDisabled);

	const buttonSize = $derived(
		finalSize === 'large' ? 'large' : finalSize === 'small' ? 'small' : finalSize === 'mini' ? 'mini' : 'medium'
	);

	// 自定义样式
	const customStyle = $derived(() => {
		if (!color && !bgColor && !borderColor) return '';
		
		const styles: string[] = [];
		if (color) styles.push(`color: ${color};`);
		if (bgColor) styles.push(`background: ${bgColor};`);
		if (borderColor) styles.push(`border-color: ${borderColor};`);
		
		// 如果是朴素按钮且没有指定背景色，只改变颜色和边框
		if (plain && !bgColor && color) {
			return `color: ${color}; border-color: ${color};`;
		}
		
		// 如果指定了背景色但没有指定边框色，边框色使用背景色
		if (bgColor && !borderColor) {
			styles.push(`border-color: ${bgColor};`);
		}
		
		return styles.join(' ');
	});

	function handleClick(e: MouseEvent) {
		if (finalDisabled || loading) return;
		onclick?.(e);
	}
</script>

<button
	class={[
		'el-button',
		type !== 'default' && !color ? `el-button--${type}` : '',
		`el-button--${buttonSize}`,
		plain ? 'is-plain' : '',
		round ? 'is-round' : '',
		circle ? 'is-circle' : '',
		loading ? 'is-loading' : '',
		finalDisabled ? 'is-disabled' : '',
		color && !type ? 'is-custom' : '',
		className
	].filter(Boolean).join(' ')}
	disabled={finalDisabled}
	type={nativeType}
	style={customStyle()}
	onclick={handleClick}
	{...restProps}
>
	{#if loading}
		<i class="el-icon-loading"></i>
	{:else if icon}
		<i class={icon}></i>
	{/if}
	
	{#if children}
		<span class="el-button__text">
			{@render children()}
		</span>
	{/if}
</button>

<style lang="scss">
	.el-button {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		line-height: 1;
		cursor: pointer;
		background-color: #fff;
		border: 1px solid #dcdfe6;
		border-radius: 4px;
		box-sizing: border-box;
		color: #606266;
		font-size: 14px;
		font-weight: 500;
		padding: 8px 15px;
		transition: 0.1s;
		user-select: none;
		outline: none;
		white-space: nowrap;

		// 正常状态的 hover/active 效果（排除禁用和加载状态）
		&:hover:not(.is-disabled):not(.is-loading) {
			border-color: #c6e2ff;
			background-color: #ecf5ff;
			// 不改变 color
		}

		&:active:not(.is-disabled):not(.is-loading) {
			border-color: #3a8ee6;
			background-color: #ecf5ff;
			// 不改变 color
		}

		// 禁用状态 - 保持原有颜色，只降低透明度并禁用交互
		&.is-disabled {
			cursor: not-allowed;
			opacity: 0.6;
			// 确保禁用状态下没有任何 hover/active 效果
			&:hover,
			&:active {
				// 不做任何样式变化，保持原样
				transform: none;
			}
		}

		// 加载状态
		&.is-loading {
			cursor: default;
			pointer-events: none;
		}

		// 朴素按钮（非禁用状态）
		&.is-plain:not(.is-disabled) {
			&:hover {
				background-color: #fff;
				border-color: #409eff;
				// 不改变 color
			}
		}

		// 自定义颜色按钮的 hover 效果（非禁用状态）
		&.is-custom:not(.is-disabled) {
			&:hover {
				filter: brightness(0.9);
			}
		}

		// 圆角按钮
		&.is-round {
			border-radius: 20px;
			padding: 8px 20px;
		}

		// 圆形按钮
		&.is-circle {
			border-radius: 50%;
			padding: 8px;
			width: 32px;
			height: 32px;
			
			i {
				margin: 0;
			}
		}

		// 不同类型的基础样式（不区分禁用状态，让禁用时保持颜色）
		&.el-button--primary {
			color: #fff;
			background-color: #409eff;
			border-color: #409eff;

			&:hover:not(.is-disabled):not(.is-loading) {
				background-color: #66b1ff;
				border-color: #66b1ff;
				// 保持 color: #fff
			}
			&:active:not(.is-disabled):not(.is-loading) {
				background-color: #3a8ee6;
				border-color: #3a8ee6;
			}
			&.is-plain {
				color: #409eff;
				background-color: #ecf5ff;
				border-color: #b3d8ff;

				&:hover:not(.is-disabled):not(.is-loading) {
					background-color: #409eff;
					border-color: #409eff;
					color: #fff;
				}
			}
		}

		&.el-button--success {
			color: #fff;
			background-color: #67c23a;
			border-color: #67c23a;

			&:hover:not(.is-disabled):not(.is-loading) {
				background-color: #85ce61;
				border-color: #85ce61;
				// 保持 color: #fff
			}
			&:active:not(.is-disabled):not(.is-loading) {
				background-color: #5daf34;
				border-color: #5daf34;
			}
			&.is-plain {
				color: #67c23a;
				background-color: #f0f9eb;
				border-color: #c2e7b0;

				&:hover:not(.is-disabled):not(.is-loading) {
					background-color: #67c23a;
					border-color: #67c23a;
					color: #fff;
				}
			}
		}

		&.el-button--warning {
			color: #fff;
			background-color: #e6a23c;
			border-color: #e6a23c;

			&:hover:not(.is-disabled):not(.is-loading) {
				background-color: #ebb563;
				border-color: #ebb563;
				// 保持 color: #fff
			}
			&:active:not(.is-disabled):not(.is-loading) {
				background-color: #cf9236;
				border-color: #cf9236;
			}
			&.is-plain {
				color: #e6a23c;
				background-color: #fdf6ec;
				border-color: #f5dab1;

				&:hover:not(.is-disabled):not(.is-loading) {
					background-color: #e6a23c;
					border-color: #e6a23c;
					color: #fff;
				}
			}
		}

		&.el-button--danger {
			color: #fff;
			background-color: #f56c6c;
			border-color: #f56c6c;

			&:hover:not(.is-disabled):not(.is-loading) {
				background-color: #f78989;
				border-color: #f78989;
				// 保持 color: #fff
			}
			&:active:not(.is-disabled):not(.is-loading) {
				background-color: #dd6161;
				border-color: #dd6161;
			}
			&.is-plain {
				color: #f56c6c;
				background-color: #fef0f0;
				border-color: #fbc4c4;

				&:hover:not(.is-disabled):not(.is-loading) {
					background-color: #f56c6c;
					border-color: #f56c6c;
					color: #fff;
				}
			}
		}

		&.el-button--info {
			color: #fff;
			background-color: #909399;
			border-color: #909399;

			&:hover:not(.is-disabled):not(.is-loading) {
				background-color: #a6a9ad;
				border-color: #a6a9ad;
				// 保持 color: #fff
			}
			&:active:not(.is-disabled):not(.is-loading) {
				background-color: #82848a;
				border-color: #82848a;
			}
			&.is-plain {
				color: #909399;
				background-color: #f4f4f5;
				border-color: #d3d4d6;

				&:hover:not(.is-disabled):not(.is-loading) {
					background-color: #909399;
					border-color: #909399;
					color: #fff;
				}
			}
		}

		&.el-button--text {
			color: #409eff;
			background: transparent;
			border-color: transparent;
			padding-left: 0;
			padding-right: 0;

			&:hover:not(.is-disabled):not(.is-loading) {
				color: #66b1ff;
				background-color: transparent;
				border-color: transparent;
			}
			&:active:not(.is-disabled):not(.is-loading) {
				color: #3a8ee6;
			}
			&.is-disabled {
				color: #c0c4cc;
				background: transparent;
				border-color: transparent;
				opacity: 0.6;
			}
		}

		// 尺寸 - 大
		&.el-button--large {
			padding: 12px 19px;
			font-size: 16px;
			border-radius: 4px;
			
			i {
				font-size: 16px;
			}
			
			&.is-circle {
				width: 40px;
				height: 40px;
				padding: 12px;
			}
		}

		// 尺寸 - 中
		&.el-button--medium {
			padding: 10px 15px;
			font-size: 12px;
			
			&.is-circle {
				width: 32px;
				height: 32px;
				padding: 8px;
			}
		}

		// 尺寸 - 小
		&.el-button--small {
			padding: 5px 11px;
			font-size: 12px;
			
			i {
				font-size: 12px;
			}
			
			&.is-circle {
				width: 28px;
				height: 28px;
				padding: 5px;
			}
		}

		// 尺寸 - 迷你
		&.el-button--mini {
			padding: 4px 7px;
			font-size: 10px;
			
			i {
				font-size: 12px;
			}
			
			&.is-circle {
				width: 24px;
				height: 24px;
				padding: 3px;
			}
		}

		// 图标间距
		i + .el-button__text,
		.el-button__text + i {
			margin-left: 5px;
		}
	}
</style>