<!-- ElTooltip.svelte -->
<script lang="ts">
	import Portal from "svelte-portal";

	let {
		content = '',
		placement = 'top',
		effect: theme = 'dark',
		disabled = false,
		openDelay = 0,
		closeDelay = 0,
		manual = false,
		visible = false,
		offset = 12,
		enterable = true,
		hideAfter = 0,
		class: className = '',
		children,
		...restProps
	} = $props<{
		content?: string;
		placement?:
			| 'top'
			| 'top-start'
			| 'top-end'
			| 'bottom'
			| 'bottom-start'
			| 'bottom-end'
			| 'left'
			| 'left-start'
			| 'left-end'
			| 'right'
			| 'right-start'
			| 'right-end';
		effect?: 'dark' | 'light';
		disabled?: boolean;
		openDelay?: number;
		closeDelay?: number;
		manual?: boolean;
		visible?: boolean;
		offset?: number;
		enterable?: boolean;
		hideAfter?: number;
		class?: string;
		[key: string]: any;
	}>();

	let triggerRef: HTMLDivElement | null = $state(null);
	let popperRef: HTMLDivElement | null = $state(null);
	let showTooltip = $state(false);
	let timeoutId: ReturnType<typeof setTimeout> | null = $state(null);
	let popperStyle = $state('');

	function clearTimer() {
		if (timeoutId) {
			clearTimeout(timeoutId);
			timeoutId = null;
		}
	}

	function updatePosition() {
		if (!triggerRef || !popperRef) return;

		const triggerRect = triggerRef.getBoundingClientRect();
		const popperRect = popperRef.getBoundingClientRect();
		let top = 0;
		let left = 0;

		const placementMap: Record<string, { top: number; left: number }> = {
			top: {
				top: triggerRect.top - popperRect.height - offset,
				left: triggerRect.left + (triggerRect.width - popperRect.width) / 2
			},
			'top-start': {
				top: triggerRect.top - popperRect.height - offset,
				left: triggerRect.left
			},
			'top-end': {
				top: triggerRect.top - popperRect.height - offset,
				left: triggerRect.right - popperRect.width
			},
			bottom: {
				top: triggerRect.bottom + offset,
				left: triggerRect.left + (triggerRect.width - popperRect.width) / 2
			},
			'bottom-start': {
				top: triggerRect.bottom + offset,
				left: triggerRect.left
			},
			'bottom-end': {
				top: triggerRect.bottom + offset,
				left: triggerRect.right - popperRect.width
			},
			left: {
				top: triggerRect.top + (triggerRect.height - popperRect.height) / 2,
				left: triggerRect.left - popperRect.width - offset
			},
			'left-start': {
				top: triggerRect.top,
				left: triggerRect.left - popperRect.width - offset
			},
			'left-end': {
				top: triggerRect.bottom - popperRect.height,
				left: triggerRect.left - popperRect.width - offset
			},
			right: {
				top: triggerRect.top + (triggerRect.height - popperRect.height) / 2,
				left: triggerRect.right + offset
			},
			'right-start': {
				top: triggerRect.top,
				left: triggerRect.right + offset
			},
			'right-end': {
				top: triggerRect.bottom - popperRect.height,
				left: triggerRect.right + offset
			}
		};

		const pos = placementMap[placement] || placementMap.top;

		let finalTop = pos.top;
		let finalLeft = pos.left;

		if (finalTop < 0) finalTop = 10;
		if (finalLeft < 0) finalLeft = 10;
		if (finalLeft + popperRect.width > window.innerWidth) {
			finalLeft = window.innerWidth - popperRect.width - 10;
		}
		if (finalTop + popperRect.height > window.innerHeight) {
			finalTop = window.innerHeight - popperRect.height - 10;
		}

		popperStyle = `top: ${finalTop}px; left: ${finalLeft}px; visibility: visible;`;
	}

	function show() {
		if (disabled || manual) return;
		clearTimer();
		if (openDelay > 0) {
			timeoutId = setTimeout(() => {
				showTooltip = true;
			}, openDelay);
		} else {
			showTooltip = true;
		}
	}

	function hide() {
		if (disabled || manual) return;
		clearTimer();
		if (closeDelay > 0) {
			timeoutId = setTimeout(() => {
				showTooltip = false;
			}, closeDelay);
		} else {
			showTooltip = false;
		}
	}

	function handleMouseEnter() {
		if (!enterable && showTooltip) return;
		show();
	}

	function handleMouseLeave() {
		if (hideAfter > 0) return;
		hide();
	}

	function handlePopperMouseEnter() {
		if (enterable) {
			clearTimer();
			showTooltip = true;
		}
	}

	function handlePopperMouseLeave() {
		if (enterable) {
			hide();
		}
	}

	$effect(() => {
		if (manual) {
			showTooltip = visible;
		}
	});

	$effect(() => {
		if (showTooltip) {
			setTimeout(() => {
				updatePosition();
			}, 10);
		}
	});

	$effect(() => {
		if (!showTooltip) return;

		const handleUpdate = () => updatePosition();
		window.addEventListener('scroll', handleUpdate, true);
		window.addEventListener('resize', handleUpdate);

		return () => {
			window.removeEventListener('scroll', handleUpdate, true);
			window.removeEventListener('resize', handleUpdate);
		};
	});

	$effect(() => {
		if (showTooltip && hideAfter > 0) {
			timeoutId = setTimeout(() => {
				showTooltip = false;
			}, hideAfter);
			return () => clearTimer();
		}
	});
</script>

<!-- svelte-ignore a11y_no_static_element_interactions -->
<div class={['el-tooltip', className].filter(Boolean).join(' ')} {...restProps}>
	<div
		class="el-tooltip__trigger"
		bind:this={triggerRef}
		onmouseenter={handleMouseEnter}
		onmouseleave={handleMouseLeave}
	>
		{@render children?.()}
	</div>

	{#if showTooltip && content}
		<Portal target="body">
			<div
				bind:this={popperRef}
				class={['el-tooltip__popper', `el-tooltip--${theme}`, `el-tooltip--${placement}`]
					.filter(Boolean)
					.join(' ')}
				style={popperStyle}
				data-placement={placement}
				onmouseenter={handlePopperMouseEnter}
				onmouseleave={handlePopperMouseLeave}
			>
				<div class="el-tooltip__content">{content}</div>
				<div class="el-tooltip__arrow"></div>
			</div>
		</Portal>
	{/if}
</div>

<style lang="scss">
	.el-tooltip {
		display: inline-block;

		&__trigger {
			display: inline-block;
			cursor: pointer;
		}

		&__popper {
			position: fixed;
			z-index: 999999; // 极高的 z-index 确保在顶层
			max-width: 300px;
			padding: 8px 12px;
			border-radius: 4px;
			font-size: 12px;
			line-height: 1.5;
			transition: opacity 0.3s;
			word-wrap: break-word;
			white-space: normal;
			box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
			pointer-events: auto;

			&.el-tooltip--dark {
				background-color: #303133;
				color: #fff;
			}

			&.el-tooltip--light {
				background-color: #fff;
				color: #303133;
				border: 1px solid #e4e7ed;
			}
		}

		&__content {
			position: relative;
			z-index: 1;
		}

		&__arrow {
			position: absolute;
			width: 0;
			height: 0;
			border-width: 6px;
			border-style: solid;
		}

		// 上方箭头
		[data-placement^='top'] &__arrow {
			bottom: -12px;
			left: 50%;
			margin-left: -6px;
			border-left-color: transparent;
			border-right-color: transparent;
			border-bottom-color: transparent;
			border-top-color: #303133;
		}

		[data-placement='top-start'] &__arrow {
			left: 10px;
			margin-left: 0;
		}

		[data-placement='top-end'] &__arrow {
			right: 10px;
			left: auto;
			margin-left: 0;
		}

		// 下方箭头
		[data-placement^='bottom'] &__arrow {
			top: -12px;
			left: 50%;
			margin-left: -6px;
			border-left-color: transparent;
			border-right-color: transparent;
			border-top-color: transparent;
			border-bottom-color: #303133;
		}

		[data-placement='bottom-start'] &__arrow {
			left: 10px;
			margin-left: 0;
		}

		[data-placement='bottom-end'] &__arrow {
			right: 10px;
			left: auto;
			margin-left: 0;
		}

		// 左侧箭头
		[data-placement^='left'] &__arrow {
			right: -12px;
			top: 50%;
			margin-top: -6px;
			border-top-color: transparent;
			border-bottom-color: transparent;
			border-right-color: transparent;
			border-left-color: #303133;
		}

		[data-placement='left-start'] &__arrow {
			top: 10px;
			margin-top: 0;
		}

		[data-placement='left-end'] &__arrow {
			bottom: 10px;
			top: auto;
			margin-top: 0;
		}

		// 右侧箭头
		[data-placement^='right'] &__arrow {
			left: -12px;
			top: 50%;
			margin-top: -6px;
			border-top-color: transparent;
			border-bottom-color: transparent;
			border-left-color: transparent;
			border-right-color: #303133;
		}

		[data-placement='right-start'] &__arrow {
			top: 10px;
			margin-top: 0;
		}

		[data-placement='right-end'] &__arrow {
			bottom: 10px;
			top: auto;
			margin-top: 0;
		}

		// 浅色主题箭头颜色
		.el-tooltip--light {
			[data-placement^='top'] &__arrow {
				border-top-color: #e4e7ed;
			}
			[data-placement^='bottom'] &__arrow {
				border-bottom-color: #e4e7ed;
			}
			[data-placement^='left'] &__arrow {
				border-left-color: #e4e7ed;
			}
			[data-placement^='right'] &__arrow {
				border-right-color: #e4e7ed;
			}
		}
	}
</style>