<script lang="ts">
	import type { Snippet } from 'svelte';
	import Portal from 'svelte-portal';

	let {
		title = '',
		content = '',
		placement = 'bottom',
		disabled = false,
		width = 200,
		trigger = 'click',
		hideAfter = 0,
		showArrow = true,
		class: className = '',
		children,
		customBody,
		onOpen,
		onClose,
		...restProps
	} = $props<{
		title?: string;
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
		disabled?: boolean;
		width?: number;
		trigger?: 'click' | 'hover';
		hideAfter?: number;
		showArrow?: boolean;
		class?: string;
		children: Snippet;
		customBody?: Snippet;
		onOpen?: () => void;
		onClose?: () => void;
		[key: string]: any;
	}>();

	let triggerRef: HTMLDivElement | null = $state(null);
	let popoverRef: HTMLDivElement | null = $state(null);
	let showPopover = $state(false);
	let timeoutId: ReturnType<typeof setTimeout> | null = $state(null);
	let popoverStyle = $state('');
	let arrowStyle = $state('');
	// svelte-ignore state_referenced_locally
	let finalPlacement = $state(placement);

	const MARGIN = 12;
	const EDGE_SAFE_DISTANCE = 10;

	function clearTimer() {
		if (timeoutId) {
			clearTimeout(timeoutId);
			timeoutId = null;
		}
	}

	function updatePosition() {
		if (!triggerRef || !popoverRef) return;

		const triggerRect = triggerRef.getBoundingClientRect();
		const popoverRect = popoverRef.getBoundingClientRect();

		let top = 0;
		let left = 0;
		let arrowLeft = '50%';
		let arrowTop = 'auto';
		let arrowRight = 'auto';
		let arrowBottom = 'auto';

		let actualPlacement = placement;
		const isTriggerVisible = triggerRect.bottom > 0 && triggerRect.top < window.innerHeight;

		if (isTriggerVisible) {
			if (['bottom', 'bottom-start', 'bottom-end'].includes(placement)) {
				const spaceBelow = window.innerHeight - triggerRect.bottom;
				if (spaceBelow < popoverRect.height + MARGIN) {
					actualPlacement =
						placement === 'bottom' ? 'top' : placement === 'bottom-start' ? 'top-start' : 'top-end';
				}
			} else if (['top', 'top-start', 'top-end'].includes(placement)) {
				const spaceAbove = triggerRect.top;
				if (spaceAbove < popoverRect.height + MARGIN) {
					actualPlacement =
						placement === 'top'
							? 'bottom'
							: placement === 'top-start'
								? 'bottom-start'
								: 'bottom-end';
				}
			}
		}

		finalPlacement = actualPlacement;

		switch (finalPlacement) {
			case 'top':
				top = triggerRect.top - popoverRect.height - MARGIN;
				left = triggerRect.left + (triggerRect.width - popoverRect.width) / 2;
				arrowLeft = '50%';
				arrowBottom = '-6px';
				arrowTop = 'auto';
				break;
			case 'top-start':
				top = triggerRect.top - popoverRect.height - MARGIN;
				left = triggerRect.left;
				arrowLeft = '10px';
				arrowBottom = '-6px';
				arrowTop = 'auto';
				break;
			case 'top-end':
				top = triggerRect.top - popoverRect.height - MARGIN;
				left = triggerRect.right - popoverRect.width;
				arrowLeft = 'auto';
				arrowRight = '10px';
				arrowBottom = '-6px';
				arrowTop = 'auto';
				break;
			case 'bottom':
				top = triggerRect.bottom + MARGIN;
				left = triggerRect.left + (triggerRect.width - popoverRect.width) / 2;
				arrowLeft = '50%';
				arrowTop = '-6px';
				arrowBottom = 'auto';
				break;
			case 'bottom-start':
				top = triggerRect.bottom + MARGIN;
				left = triggerRect.left;
				arrowLeft = '10px';
				arrowTop = '-6px';
				arrowBottom = 'auto';
				break;
			case 'bottom-end':
				top = triggerRect.bottom + MARGIN;
				left = triggerRect.right - popoverRect.width;
				arrowLeft = 'auto';
				arrowRight = '10px';
				arrowTop = '-6px';
				arrowBottom = 'auto';
				break;
			case 'left':
				top = triggerRect.top + (triggerRect.height - popoverRect.height) / 2;
				left = triggerRect.left - popoverRect.width - MARGIN;
				arrowTop = '50%';
				arrowRight = '-6px';
				arrowLeft = 'auto';
				break;
			case 'left-start':
				top = triggerRect.top;
				left = triggerRect.left - popoverRect.width - MARGIN;
				arrowTop = '10px';
				arrowRight = '-6px';
				arrowLeft = 'auto';
				break;
			case 'left-end':
				top = triggerRect.bottom - popoverRect.height;
				left = triggerRect.left - popoverRect.width - MARGIN;
				arrowTop = 'auto';
				arrowBottom = '10px';
				arrowRight = '-6px';
				arrowLeft = 'auto';
				break;
			case 'right':
				top = triggerRect.top + (triggerRect.height - popoverRect.height) / 2;
				left = triggerRect.right + MARGIN;
				arrowTop = '50%';
				arrowLeft = '-6px';
				arrowRight = 'auto';
				break;
			case 'right-start':
				top = triggerRect.top;
				left = triggerRect.right + MARGIN;
				arrowTop = '10px';
				arrowLeft = '-6px';
				arrowRight = 'auto';
				break;
			case 'right-end':
				top = triggerRect.bottom - popoverRect.height;
				left = triggerRect.right + MARGIN;
				arrowTop = 'auto';
				arrowBottom = '10px';
				arrowLeft = '-6px';
				arrowRight = 'auto';
				break;
		}

		if (left < EDGE_SAFE_DISTANCE) left = EDGE_SAFE_DISTANCE;
		if (left + popoverRect.width > window.innerWidth - EDGE_SAFE_DISTANCE) {
			left = window.innerWidth - popoverRect.width - EDGE_SAFE_DISTANCE;
		}

		popoverStyle = `top: ${top}px; left: ${left}px; visibility: visible; width: ${width}px;`;
		arrowStyle = `left: ${arrowLeft}; right: ${arrowRight}; top: ${arrowTop}; bottom: ${arrowBottom};`;
	}

	function open() {
		if (disabled || showPopover) return;
		clearTimer();
		showPopover = true;
		onOpen?.();
		setTimeout(() => updatePosition(), 10);
	}

	function close() {
		clearTimer();
		if (showPopover) {
			showPopover = false;
			onClose?.();
		}
	}

	function toggle() {
		if (disabled) return;
		showPopover ? close() : open();
	}

	function handleMouseLeave() {
		if (trigger !== 'hover') return;
		timeoutId = setTimeout(() => close(), 200);
	}

	$effect(() => {
		if (!showPopover) return;

		function handleClickOutside(e: MouseEvent) {
			if (
				popoverRef &&
				!popoverRef.contains(e.target as Node) &&
				triggerRef &&
				!triggerRef.contains(e.target as Node)
			) {
				close();
			}
		}

		setTimeout(() => document.addEventListener('click', handleClickOutside), 0);
		return () => document.removeEventListener('click', handleClickOutside);
	});

	$effect(() => {
		if (showPopover) updatePosition();
	});

	$effect(() => {
		if (!showPopover) return;

		let rafId: number | null = null;
		const handleUpdate = () => {
			if (rafId) return;
			rafId = requestAnimationFrame(() => {
				updatePosition();
				rafId = null;
			});
		};

		window.addEventListener('scroll', handleUpdate, true);
		window.addEventListener('resize', handleUpdate);

		return () => {
			if (rafId) cancelAnimationFrame(rafId);
			window.removeEventListener('scroll', handleUpdate, true);
			window.removeEventListener('resize', handleUpdate);
		};
	});

	$effect(() => {
		if (showPopover && hideAfter > 0) {
			timeoutId = setTimeout(() => close(), hideAfter);
			return () => clearTimer();
		}
	});
</script>

<!-- svelte-ignore a11y_click_events_have_key_events -->
<!-- svelte-ignore a11y_no_static_element_interactions -->
<!-- 触发器容器 - 没有任何样式 -->
<div class={className} {...restProps}>
	<div
		bind:this={triggerRef}
		style="display: inline-block;"
		onclick={trigger === 'click' ? toggle : undefined}
		onmouseenter={trigger === 'hover' ? open : undefined}
		onmouseleave={handleMouseLeave}
	>
		{@render children?.()}
	</div>
</div>

<!-- svelte-ignore a11y_click_events_have_key_events -->
<!-- svelte-ignore a11y_no_static_element_interactions -->
<!-- 弹窗组件 - 所有样式都在这里 -->
{#if showPopover}
	<Portal target="body">
		<div
			bind:this={popoverRef}
			class={['el-popover__popper', `el-popover--${finalPlacement}`].filter(Boolean).join(' ')}
			style={popoverStyle}
			data-placement={finalPlacement}
			onmouseenter={trigger === 'hover' ? clearTimer : undefined}
			onmouseleave={handleMouseLeave}
		>
			<div class="el-popover__content">
				{#if title}
					<div class="el-popover__title">{title}</div>
				{/if}
				{#if content}
					<div class="el-popover__text">{content}</div>
				{/if}
				{#if !title && !content}
					{@render customBody?.()}
				{/if}
			</div>

			{#if showArrow}
				<div class="el-popover__arrow" style={arrowStyle}></div>
			{/if}
		</div>
	</Portal>
{/if}

<style lang="scss">
	// 只有弹窗的样式
	.el-popover__popper {
		position: fixed;
		z-index: 999999;
		background: #fff;
		border-radius: 4px;
		border: 1px solid #e4e7ed;
		box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.1);
		box-sizing: border-box;

		.el-popover__content {
			padding: 12px;
		}

		.el-popover__title {
			font-size: 14px;
			color: #303133;
			font-weight: 500;
			margin-bottom: 8px;
		}

		.el-popover__text {
			font-size: 13px;
			color: #606266;
			line-height: 1.5;
		}

		// 箭头样式
		.el-popover__arrow {
			position: absolute;
			width: 0;
			height: 0;
			border-width: 6px;
			border-style: solid;
		}
	}

	// 上方箭头
	.el-popover--top .el-popover__arrow,
	.el-popover--top-start .el-popover__arrow,
	.el-popover--top-end .el-popover__arrow {
		bottom: -12px;
		border-left-color: transparent;
		border-right-color: transparent;
		border-bottom-color: transparent;
		border-top-color: #fff;

		&::after {
			content: '';
			position: absolute;
			top: 0px;
			left: -5px;
			border-width: 6px;
			border-style: solid;
			border-left-color: transparent;
			border-right-color: transparent;
			border-bottom-color: transparent;
			border-top-color: #d3cbcb;
		}
	}

	.el-popover--top-start .el-popover__arrow {
		left: 10px;
		margin-left: 0;
	}
	.el-popover--top .el-popover__arrow {
		left: 50%;
		margin-left: -6px;
	}
	.el-popover--top-end .el-popover__arrow {
		right: 10px;
		left: auto;
		margin-left: 0;
	}

	// 下方箭头
	.el-popover--bottom .el-popover__arrow,
	.el-popover--bottom-start .el-popover__arrow,
	.el-popover--bottom-end .el-popover__arrow {
		top: -12px;
		border-left-color: transparent;
		border-right-color: transparent;
		border-top-color: transparent;
		border-bottom-color: #fff;

		&::after {
			content: '';
			position: absolute;
			top: -11px;
			left: -5px;
			border-width: 6px;
			border-style: solid;
			border-left-color: transparent;
			border-right-color: transparent;
			border-top-color: transparent;
			border-bottom-color: #d3cbcb;
		}
	}

	.el-popover--bottom-start .el-popover__arrow {
		left: 10px;
		margin-left: 0;
	}
	.el-popover--bottom .el-popover__arrow {
		left: 50%;
		margin-left: -6px;
	}
	.el-popover--bottom-end .el-popover__arrow {
		right: 10px;
		left: auto;
		margin-left: 0;
	}

	// 左侧箭头
	.el-popover--left .el-popover__arrow,
	.el-popover--left-start .el-popover__arrow,
	.el-popover--left-end .el-popover__arrow {
		right: -12px;
		border-top-color: transparent;
		border-bottom-color: transparent;
		border-right-color: transparent;
		border-left-color: #fff;

		&::after {
			content: '';
			position: absolute;
			top: -5px;
			left: 0px;
			border-width: 6px;
			border-style: solid;
			border-top-color: transparent;
			border-bottom-color: transparent;
			border-right-color: transparent;
			border-left-color: #d3cbcb;
		}
	}

	.el-popover--left-start .el-popover__arrow {
		top: 10px;
		margin-top: 0;
	}
	.el-popover--left .el-popover__arrow {
		top: 50%;
		margin-top: -6px;
	}
	.el-popover--left-end .el-popover__arrow {
		bottom: 10px;
		top: auto;
		margin-top: 0;
	}

	// 右侧箭头
	.el-popover--right .el-popover__arrow,
	.el-popover--right-start .el-popover__arrow,
	.el-popover--right-end .el-popover__arrow {
		left: -12px;
		border-top-color: transparent;
		border-bottom-color: transparent;
		border-left-color: transparent;
		border-right-color: #fff;

		&::after {
			content: '';
			position: absolute;
			top: -5px;
			left: -11px;
			border-width: 6px;
			border-style: solid;
			border-top-color: transparent;
			border-bottom-color: transparent;
			border-left-color: transparent;
			border-right-color: #d3cbcb;
		}
	}

	.el-popover--right-start .el-popover__arrow {
		top: 10px;
		margin-top: 0;
	}
	.el-popover--right .el-popover__arrow {
		top: 50%;
		margin-top: -6px;
	}
	.el-popover--right-end .el-popover__arrow {
		bottom: 10px;
		top: auto;
		margin-top: 0;
	}
</style>
