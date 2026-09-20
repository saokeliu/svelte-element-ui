<script lang="ts">
	import { getContext } from 'svelte';

	let {
		value = $bindable(''),
		placeholder = '请输入内容',
		type = 'text',
		disabled: propDisabled = false,
		readonly = false,
		clearable = false,
		showPassword = false,
		size: propSize,
		maxlength,
		minlength,
		rows = 2,
		autosize = false,
		showWordLimit = false,
		prefixIcon = '',
		suffixIcon = '',
		class: className = '',
		children,
		...restProps
	} = $props<{
		value?: string;
		placeholder?: string;
		type?: 'text' | 'textarea' | 'password' | 'number';
		disabled?: boolean;
		readonly?: boolean;
		clearable?: boolean;
		showPassword?: boolean;
		size?: 'large' | 'medium' | 'small' | 'mini';
		maxlength?: number;
		minlength?: number;
		rows?: number;
		autosize?: boolean | { minRows?: number; maxRows?: number };
		showWordLimit?: boolean;
		prefixIcon?: string;
		suffixIcon?: string;
		class?: string;
		[key: string]: any;
	}>();

	// 从表单上下文获取配置
	const formContext = getContext<{ 
		size?: string; 
		disabled?: boolean;
	}>('el-form');

	// 🔑 关键：组件的 disabled 优先级最高
	// 如果组件明确传了 disabled，就使用组件的值
	// 如果没有传，才使用表单的 disabled
	const disabled = propDisabled !== undefined ? propDisabled : (formContext?.disabled ?? false);
	
	// 优先使用组件自身的 size，否则使用表单的 size，默认 medium
	const size = propSize || formContext?.size || 'medium';

	let showPasswordVisible = $state(false);
	let textareaRef: HTMLTextAreaElement | null = $state(null);
	let inputRef: HTMLInputElement | null = $state(null);

	// 判断是否有图标
	let hasPrefix = $derived(!!prefixIcon);
	let hasSuffix = $derived(!!clearable || !!showPassword || !!suffixIcon || showWordLimit);

	// 当前字符长度
	let currentLength = $derived(value?.length || 0);

	// 是否显示字数统计（需要有 maxlength 且 showWordLimit 为 true）
	let showWordLimitUI = $derived(showWordLimit && maxlength !== undefined && maxlength > 0);

	// 解析 autosize 配置
	function getAutosizeConfig() {
		if (typeof autosize === 'boolean') {
			return autosize ? { minRows: rows, maxRows: null } : null;
		}
		if (typeof autosize === 'object') {
			return {
				minRows: autosize.minRows ?? rows,
				maxRows: autosize.maxRows ?? null
			};
		}
		return null;
	}

	// 自适应高度函数
	function autoResize() {
		if (!textareaRef || !getAutosizeConfig()) return;

		const config = getAutosizeConfig();
		if (!config) return;

		textareaRef.style.height = 'auto';

		let height = textareaRef.scrollHeight;

		const lineHeight = parseFloat(getComputedStyle(textareaRef).lineHeight);
		const minHeight = config.minRows ? config.minRows * lineHeight : 0;
		const maxHeight = config.maxRows ? config.maxRows * lineHeight : Infinity;

		height = Math.max(minHeight, Math.min(height, maxHeight));

		textareaRef.style.height = `${height}px`;
	}

	// 处理输入事件
	function handleInput(e: Event) {
		const target = e.target as HTMLInputElement | HTMLTextAreaElement;
		let newValue = target.value;

		// 如果设置了 maxlength，限制长度
		if (maxlength !== undefined && newValue.length > maxlength) {
			newValue = newValue.slice(0, maxlength);
			value = newValue;
		} else {
			value = newValue;
		}

		if (type === 'textarea' && getAutosizeConfig()) {
			autoResize();
		}
	}

	// 监听 value 变化和窗口变化
	$effect(() => {
		if (type === 'textarea' && getAutosizeConfig()) {
			autoResize();
		}
	});

	// 监听窗口大小变化
	$effect(() => {
		if (type !== 'textarea' || !getAutosizeConfig()) return;

		const handleResize = () => autoResize();
		window.addEventListener('resize', handleResize);
		return () => window.removeEventListener('resize', handleResize);
	});
</script>

<!-- svelte-ignore element_invalid_self_closing_tag -->
<!-- svelte-ignore a11y_click_events_have_key_events -->
<!-- svelte-ignore a11y_no_static_element_interactions -->
{#if type === 'textarea'}
	<!-- 文本域 -->
	<div class={['el_textarea', `el_textarea_${size}`, className].filter(Boolean).join(' ')}>
		<textarea
			bind:this={textareaRef}
			class="el_textarea_inner"
			class:is_autosize={!!getAutosizeConfig()}
			{placeholder}
			{disabled}
			{readonly}
			{maxlength}
			{minlength}
			rows={getAutosizeConfig() ? (getAutosizeConfig()?.minRows ?? rows) : rows}
			bind:value
			oninput={handleInput}
			{...restProps}
		/>
		{#if showWordLimitUI}
			<span class="el_input_count">
				{currentLength}/{maxlength}
			</span>
		{/if}
	</div>
{:else}
	<!-- 输入框 -->
	<div
		class={['el_input', `el_input_${size}`, showWordLimitUI ? 'el_input_count' : '', className]
			.filter(Boolean)
			.join(' ')}
	>
		<!-- 前缀图标 -->
		{#if prefixIcon}
			<span class="el_input_prefix">
				<i class={prefixIcon}></i>
			</span>
		{/if}

		<!-- 默认插槽 -->
		{#if children}
			{@render children()}
		{/if}

		<input
			bind:this={inputRef}
			class="el_input_inner"
			class:has_prefix={hasPrefix}
			class:has_suffix={hasSuffix}
			type={showPassword ? (showPasswordVisible ? 'text' : 'password') : type}
			{placeholder}
			{disabled}
			{readonly}
			{maxlength}
			{minlength}
			bind:value
			oninput={handleInput}
			{...restProps}
		/>

		<!-- 后缀区域 -->
		<span class="el_input_suffix">
			<span class="el_input_suffix_inner">
				<!-- 清空按钮 -->
				{#if clearable && value && !disabled}
					<span class="el_input_clear" onclick={() => (value = '')}>
						<i class="el-icon-circle-close"></i>
					</span>
				{/if}

				<!-- 密码显示切换 -->
				{#if showPassword && type === 'password'}
					<span
						class="el_input_password_visible"
						onclick={() => (showPasswordVisible = !showPasswordVisible)}
					>
						<i class={showPasswordVisible ? 'el-icon-view' : 'el-icon-hide'}></i>
					</span>
				{/if}

				<!-- 后缀图标 -->
				{#if suffixIcon}
					<span class="el_input_suffix_icon">
						<i class={suffixIcon}></i>
					</span>
				{/if}
			</span>
		</span>

		<!-- 字数统计（input 框放在外面） -->
		{#if showWordLimitUI}
			<span class="el_input_count">
				{currentLength}/{maxlength}
			</span>
		{/if}
	</div>
{/if}

<style lang="scss">
	.el_input {
		position: relative;
		font-size: 14px;
		display: inline-block;
		width: 100%;

		&_large {
			font-size: 16px;
			.el_input_inner {
				height: 40px;
				line-height: 40px;
			}
		}

		&_medium {
			font-size: 14px;
			.el_input_inner {
				height: 36px;
				line-height: 36px;
			}
		}

		&_small {
			font-size: 13px;
			.el_input_inner {
				height: 32px;
				line-height: 32px;
			}
		}

		&_mini {
			font-size: 12px;
			.el_input_inner {
				height: 28px;
				line-height: 28px;
			}
		}

		// 字数统计样式
		&.el_input_count {
			.el_input_inner {
				padding-right: 70px;
			}
		}

		.el_input_prefix {
			position: absolute;
			left: 10px;
			top: 50%;
			transform: translateY(-50%);
			color: #c0c4cc;
			display: flex;
			align-items: center;
			z-index: 1;

			i {
				font-size: 14px;
			}
		}

		.el_input_inner {
			-webkit-appearance: none;
			appearance: none;
			background-color: #fff;
			background-image: none;
			border-radius: 4px;
			border: 1px solid #dcdfe6;
			box-sizing: border-box;
			color: #606266;
			display: inline-block;
			font-size: inherit;
			outline: none;
			padding: 0 15px;
			transition: border-color 0.2s cubic-bezier(0.645, 0.045, 0.355, 1);
			width: 100%;

			&.has_prefix {
				padding-left: 35px;
			}

			&.has_suffix {
				padding-right: 35px;
			}

			&::-ms-reveal {
				display: none !important;
			}
			&::-webkit-password-toggle {
				display: none !important;
			}

			&:focus {
				outline: none;
				border-color: #409eff;
			}

			&:disabled {
				background-color: #f5f7fa;
				border-color: #e4e7ed;
				color: #c0c4cc;
				cursor: not-allowed;
				opacity: 0.7;
			}

			&[readonly] {
				background-color: #f5f7fa;
				cursor: default;
			}

			&::placeholder {
				color: #c0c4cc;
			}
			&::-webkit-input-placeholder {
				color: #c0c4cc;
			}
			&::-moz-placeholder {
				color: #c0c4cc;
			}
			&:-ms-input-placeholder {
				color: #c0c4cc;
			}
		}

		.el_input_suffix {
			position: absolute;
			right: 10px;
			top: 50%;
			transform: translateY(-50%);
			color: #c0c4cc;
			display: flex;
			align-items: center;
			z-index: 1;

			.el_input_suffix_inner {
				display: flex;
				align-items: center;
				gap: 4px;
			}

			.el_input_clear,
			.el_input_password_visible,
			.el_input_suffix_icon {
				cursor: pointer;
				display: flex;
				align-items: center;
				font-size: 14px;

				&:hover {
					color: #909399;
				}
			}
		}

		// 字数统计
		.el_input_count {
			position: absolute;
			right: 10px;
			bottom: 8px;
			font-size: 12px;
			color: #c0c4cc;
			pointer-events: none;
		}
	}

	// 文本域样式
	.el_textarea {
		position: relative;
		display: inline-block;
		width: 100%;
		vertical-align: bottom;
		font-size: 14px;

		.el_textarea_inner {
			display: block;
			width: 100%;
			padding: 5px 15px;
			padding-bottom: 28px;
			line-height: 1.5;
			box-sizing: border-box;
			font-size: inherit;
			color: #606266;
			background-color: #fff;
			background-image: none;
			border: 1px solid #dcdfe6;
			border-radius: 4px;
			transition: border-color 0.2s cubic-bezier(0.645, 0.045, 0.355, 1);
			font-family: inherit;
			overflow: auto;
			resize: vertical;

			&.is_autosize {
				resize: none;
				overflow: hidden;
			}

			&:focus {
				outline: none;
				border-color: #409eff;
			}

			&:disabled {
				background-color: #f5f7fa;
				border-color: #e4e7ed;
				color: #c0c4cc;
				cursor: not-allowed;
				opacity: 0.7;
			}

			&[readonly] {
				background-color: #f5f7fa;
				cursor: default;
			}

			&::placeholder {
				color: #c0c4cc;
			}
			&::-webkit-input-placeholder {
				color: #c0c4cc;
			}
			&::-moz-placeholder {
				color: #c0c4cc;
			}
			&:-ms-input-placeholder {
				color: #c0c4cc;
			}
		}

		// 文本域字数统计
		.el_input_count {
			position: absolute;
			right: 10px;
			bottom: 8px;
			font-size: 12px;
			color: #c0c4cc;
			pointer-events: none;
		}

		&_large .el_textarea_inner {
			font-size: 16px;
			padding: 7px 15px;
			padding-bottom: 28px;
			line-height: 1.5;
		}

		&_medium .el_textarea_inner {
			font-size: 14px;
			padding: 5px 15px;
			padding-bottom: 28px;
			line-height: 1.5;
		}

		&_small .el_textarea_inner {
			font-size: 13px;
			padding: 3px 15px;
			padding-bottom: 28px;
			line-height: 1.5;
		}

		&_mini .el_textarea_inner {
			font-size: 12px;
			padding: 2px 15px;
			padding-bottom: 28px;
			line-height: 1.5;
		}
	}
</style>