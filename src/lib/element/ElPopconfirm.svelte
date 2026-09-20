<script lang="ts">
	import { onMount } from "svelte";
	import Portal from "svelte-portal";
	import ElButton from "./ElButton.svelte";

	let {
		title = "确定执行此操作吗？",
		content = "",
		confirmText = "确定",
		cancelText = "取消",
		confirmType = "primary",
		cancelType = "default",
		placement = "bottom",
		disabled = false,
		icon = "el-icon-warning",
		iconColor = "#e6a23c",
		width = 200,
		hideAfter = 0,
		confirmButtonDisabled = false,
		cancelButtonDisabled = false,
		class: className = "",
		children,
		onConfirm,
		onCancel,
		...restProps
	} = $props<{
		title?: string;
		content?: string;
		confirmText?: string;
		cancelText?: string;
		confirmType?: "primary" | "success" | "warning" | "danger" | "info" | "default" | "text";
		cancelType?: "primary" | "success" | "warning" | "danger" | "info" | "default" | "text";
		placement?:
			| "top"
			| "top-start"
			| "top-end"
			| "bottom"
			| "bottom-start"
			| "bottom-end"
			| "left"
			| "left-start"
			| "left-end"
			| "right"
			| "right-start"
			| "right-end";
		disabled?: boolean;
		icon?: string;
		iconColor?: string;
		width?: number;
		hideAfter?: number;
		confirmButtonDisabled?: boolean;
		cancelButtonDisabled?: boolean;
		class?: string;
		onConfirm?: () => void;
		onCancel?: () => void;
		[key: string]: any;
	}>();

	let triggerRef: HTMLDivElement | null = $state(null);
	let popoverRef: HTMLDivElement | null = $state(null);
	let showPopconfirm = $state(false);
	let timeoutId: ReturnType<typeof setTimeout> | null = $state(null);
	let popoverStyle = $state("");
	let arrowStyle = $state("");
	// svelte-ignore state_referenced_locally
	let finalPlacement = $state(placement);

	// 边距常量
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
		let arrowLeft = "50%";
		let arrowTop = "auto";
		let arrowRight = "auto";
		let arrowBottom = "auto";

		// 根据空间自动调整位置
		let actualPlacement = placement;

		const isTriggerVisible = triggerRect.bottom > 0 && triggerRect.top < window.innerHeight;

		if (isTriggerVisible) {
			if (
				placement === "bottom" ||
				placement === "bottom-start" ||
				placement === "bottom-end"
			) {
				const spaceBelow = window.innerHeight - triggerRect.bottom;
				if (spaceBelow < popoverRect.height + MARGIN) {
					actualPlacement =
						placement === "bottom"
							? "top"
							: placement === "bottom-start"
								? "top-start"
								: "top-end";
				}
			} else if (
				placement === "top" ||
				placement === "top-start" ||
				placement === "top-end"
			) {
				const spaceAbove = triggerRect.top;
				if (spaceAbove < popoverRect.height + MARGIN) {
					actualPlacement =
						placement === "top"
							? "bottom"
							: placement === "top-start"
								? "bottom-start"
								: "bottom-end";
				}
			}
		}

		finalPlacement = actualPlacement;

		switch (finalPlacement) {
			case "top":
				top = triggerRect.top - popoverRect.height - MARGIN;
				left = triggerRect.left + (triggerRect.width - popoverRect.width) / 2;
				arrowLeft = "50%";
				arrowBottom = "-6px";
				arrowTop = "auto";
				break;
			case "top-start":
				top = triggerRect.top - popoverRect.height - MARGIN;
				left = triggerRect.left;
				arrowLeft = "10px";
				arrowBottom = "-6px";
				arrowTop = "auto";
				break;
			case "top-end":
				top = triggerRect.top - popoverRect.height - MARGIN;
				left = triggerRect.right - popoverRect.width;
				arrowLeft = "auto";
				arrowRight = "10px";
				arrowBottom = "-6px";
				arrowTop = "auto";
				break;
			case "bottom":
				top = triggerRect.bottom + MARGIN;
				left = triggerRect.left + (triggerRect.width - popoverRect.width) / 2;
				arrowLeft = "50%";
				arrowTop = "-6px";
				arrowBottom = "auto";
				break;
			case "bottom-start":
				top = triggerRect.bottom + MARGIN;
				left = triggerRect.left;
				arrowLeft = "10px";
				arrowTop = "-6px";
				arrowBottom = "auto";
				break;
			case "bottom-end":
				top = triggerRect.bottom + MARGIN;
				left = triggerRect.right - popoverRect.width;
				arrowLeft = "auto";
				arrowRight = "10px";
				arrowTop = "-6px";
				arrowBottom = "auto";
				break;
			case "left":
				top = triggerRect.top + (triggerRect.height - popoverRect.height) / 2;
				left = triggerRect.left - popoverRect.width - MARGIN;
				arrowTop = "50%";
				arrowRight = "-6px";
				arrowLeft = "auto";
				break;
			case "left-start":
				top = triggerRect.top;
				left = triggerRect.left - popoverRect.width - MARGIN;
				arrowTop = "10px";
				arrowRight = "-6px";
				arrowLeft = "auto";
				break;
			case "left-end":
				top = triggerRect.bottom - popoverRect.height;
				left = triggerRect.left - popoverRect.width - MARGIN;
				arrowTop = "auto";
				arrowBottom = "10px";
				arrowRight = "-6px";
				arrowLeft = "auto";
				break;
			case "right":
				top = triggerRect.top + (triggerRect.height - popoverRect.height) / 2;
				left = triggerRect.right + MARGIN;
				arrowTop = "50%";
				arrowLeft = "-6px";
				arrowRight = "auto";
				break;
			case "right-start":
				top = triggerRect.top;
				left = triggerRect.right + MARGIN;
				arrowTop = "10px";
				arrowLeft = "-6px";
				arrowRight = "auto";
				break;
			case "right-end":
				top = triggerRect.bottom - popoverRect.height;
				left = triggerRect.right + MARGIN;
				arrowTop = "auto";
				arrowBottom = "10px";
				arrowLeft = "-6px";
				arrowRight = "auto";
				break;
		}

		if (left < EDGE_SAFE_DISTANCE) {
			left = EDGE_SAFE_DISTANCE;
		}

		if (left + popoverRect.width > window.innerWidth - EDGE_SAFE_DISTANCE) {
			left = window.innerWidth - popoverRect.width - EDGE_SAFE_DISTANCE;
		}

		popoverStyle = `top: ${top}px; left: ${left}px; visibility: visible; width: ${width}px;`;
		arrowStyle = `left: ${arrowLeft}; right: ${arrowRight}; top: ${arrowTop}; bottom: ${arrowBottom};`;
	}

	function toggle() {
		if (disabled) return;
		clearTimer();
		showPopconfirm = !showPopconfirm;
		if (showPopconfirm) {
			setTimeout(() => updatePosition(), 10);
		}
	}

	function hide() {
		clearTimer();
		showPopconfirm = false;
	}

	function handleConfirm() {
		if (confirmButtonDisabled) return;
		onConfirm?.();
		hide();
	}

	function handleCancel() {
		if (cancelButtonDisabled) return;
		onCancel?.();
		hide();
	}

	// 点击外部关闭
	$effect(() => {
		if (!showPopconfirm) return;

		function handleClickOutside(e: MouseEvent) {
			if (
				popoverRef &&
				!popoverRef.contains(e.target as Node) &&
				triggerRef &&
				!triggerRef.contains(e.target as Node)
			) {
				showPopconfirm = false;
			}
		}

		setTimeout(() => {
			document.addEventListener("click", handleClickOutside);
		}, 0);

		return () => {
			document.removeEventListener("click", handleClickOutside);
		};
	});

	// 当 popconfirm 显示时更新位置
	$effect(() => {
		if (showPopconfirm) {
			updatePosition();
		}
	});

	// 监听滚动和窗口大小变化 - 跟随移动
	$effect(() => {
		if (!showPopconfirm) return;

		let rafId: number | null = null;

		const handleUpdate = () => {
			if (rafId) return;
			rafId = requestAnimationFrame(() => {
				updatePosition();
				rafId = null;
			});
		};

		window.addEventListener("scroll", handleUpdate, true);
		window.addEventListener("resize", handleUpdate);

		return () => {
			if (rafId) {
				cancelAnimationFrame(rafId);
			}
			window.removeEventListener("scroll", handleUpdate, true);
			window.removeEventListener("resize", handleUpdate);
		};
	});

	// 自动隐藏
	$effect(() => {
		if (showPopconfirm && hideAfter > 0) {
			timeoutId = setTimeout(() => {
				showPopconfirm = false;
			}, hideAfter);
			return () => clearTimer();
		}
	});
</script>

<div class={["el-popconfirm", className].filter(Boolean).join(" ")} {...restProps}>
	<!-- svelte-ignore a11y_click_events_have_key_events -->
	<!-- svelte-ignore a11y_no_static_element_interactions -->
	<div class="el-popconfirm__trigger" bind:this={triggerRef} onclick={toggle}>
		{@render children?.()}
	</div>

	{#if showPopconfirm}
		<Portal target="body">
			<div
				bind:this={popoverRef}
				class={["el-popconfirm__popover", `el-popconfirm--${finalPlacement}`]
					.filter(Boolean)
					.join(" ")}
				style={popoverStyle}
				data-placement={finalPlacement}
			>
				<div class="el-popconfirm__content">
					<div class="el-popconfirm__main">
						<div class="el-popconfirm__icon" style={`color: ${iconColor};`}>
							<i class={icon}></i>
						</div>
						<div class="el-popconfirm__title">
							{title}
							{#if content}
								<div class="el-popconfirm__description">{content}</div>
							{/if}
						</div>
					</div>
					<div class="el-popconfirm__actions">
						<ElButton size="small" type={cancelType} onclick={handleCancel}>
							{cancelText}
						</ElButton>
						<ElButton size="small" type={confirmType} onclick={handleConfirm}>
							{confirmText}
						</ElButton>
					</div>
				</div>
				<div class="el-popconfirm__arrow" style={arrowStyle}></div>
			</div>
		</Portal>
	{/if}
</div>

<style lang="scss">
	.el-popconfirm {
		display: inline-block;

		&__trigger {
			display: inline-block;
			cursor: pointer;
		}

		&__popover {
			position: fixed;
			z-index: 999999;
			background-color: #fff;
			border-radius: 4px;
			border: 1px solid #e4e7ed;
			box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.1);
			padding: 12px;
			box-sizing: border-box;
		}

		&__content {
			display: flex;
			flex-direction: column;
			gap: 12px;
		}

		&__main {
			display: flex;
			align-items: center;
			gap: 8px;
		}

		&__icon {
			font-size: 18px;
			display: inline-flex;
			align-items: center;
			justify-content: center;

			i {
				font-size: 18px;
			}
		}

		&__title {
			font-size: 14px;
			color: #303133;
			font-weight: 500;
			flex: 1;
		}

		&__description {
			font-size: 12px;
			color: #909399;
			font-weight: normal;
			margin-top: 4px;
		}

		&__actions {
			display: flex;
			gap: 8px;
			justify-content: flex-end;
			margin-top: 4px;
		}

		// 箭头样式
		&__arrow {
			position: absolute;
			width: 0;
			height: 0;
			border-width: 6px;
			border-style: solid;
		}

		// 上方箭头
		[data-placement^="top"] &__arrow {
			bottom: -12px;
			border-left-color: transparent;
			border-right-color: transparent;
			border-bottom-color: transparent;
			border-top-color: #fff;

			&::after {
				content: "";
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

		[data-placement="top-start"] &__arrow {
			left: 10px;
			margin-left: 0;
		}
		[data-placement="top"] &__arrow {
			left: 50%;
			margin-left: -6px;
		}
		[data-placement="top-end"] &__arrow {
			right: 10px;
			left: auto;
			margin-left: 0;
		}

		// 下方箭头
		[data-placement^="bottom"] &__arrow {
			top: -12px;
			border-left-color: transparent;
			border-right-color: transparent;
			border-top-color: transparent;
			border-bottom-color: #fff;

			&::after {
				content: "";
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

		[data-placement="bottom-start"] &__arrow {
			left: 10px;
			margin-left: 0;
		}
		[data-placement="bottom"] &__arrow {
			left: 50%;
			margin-left: -6px;
		}
		[data-placement="bottom-end"] &__arrow {
			right: 10px;
			left: auto;
			margin-left: 0;
		}

		// 左侧箭头
		[data-placement^="left"] &__arrow {
			right: -12px;
			border-top-color: transparent;
			border-bottom-color: transparent;
			border-right-color: transparent;
			border-left-color: #fff;

			&::after {
				content: "";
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

		[data-placement="left-start"] &__arrow {
			top: 10px;
			margin-top: 0;
		}
		[data-placement="left"] &__arrow {
			top: 50%;
			margin-top: -6px;
		}
		[data-placement="left-end"] &__arrow {
			bottom: 10px;
			top: auto;
			margin-top: 0;
		}

		// 右侧箭头
		[data-placement^="right"] &__arrow {
			left: -12px;
			border-top-color: transparent;
			border-bottom-color: transparent;
			border-left-color: transparent;
			border-right-color: #fff;

			&::after {
				content: "";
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

		[data-placement="right-start"] &__arrow {
			top: 10px;
			margin-top: 0;
		}
		[data-placement="right"] &__arrow {
			top: 50%;
			margin-top: -6px;
		}
		[data-placement="right-end"] &__arrow {
			bottom: 10px;
			top: auto;
			margin-top: 0;
		}
	}
</style>
