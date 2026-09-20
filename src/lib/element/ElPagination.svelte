<script lang="ts">
	// 不再使用 createEventDispatcher，改用回调 props
	let {
		total = 0,
		currentPage = 1,
		pageSize = 10,
		pageSizes = [10, 20, 50, 100] as number[],
		layout = 'total, sizes, prev, pager, next, jumper',
		disabled = false,
		class: cls = '',
		onCurrentChange,
		onSizeChange,
		...rest
	} = $props<{
		total?: number;
		currentPage?: number;
		pageSize?: number;
		pageSizes?: number[];
		layout?: string;
		disabled?: boolean;
		class?: string;
		onCurrentChange?: (page: number) => void;
		onSizeChange?: (size: number) => void;
		[key: string]: any;
	}>();

	let jumperInput = $state('');
	let sizesDropdownOpen = $state(false);
	let sizesSelectorRef = $state<HTMLDivElement>();
	let dropdownRef = $state<HTMLUListElement>();
	let dropdownStyleString = $state('');

	const totalPage = $derived(Math.max(1, Math.ceil(total / pageSize)));
	const layoutArr = $derived(layout.split(',').map((i: string) => i.trim()));

	// 生成页码列表的函数
	function generatePageList(): (number | string)[] {
		const arr: (number | string)[] = [];
		const showMax = 7;
		if (totalPage <= showMax) {
			for (let i = 1; i <= totalPage; i++) arr.push(i);
		} else {
			const side = Math.floor((showMax - 3) / 2);
			let start = currentPage - side;
			let end = currentPage + side;
			if (start < 2) {
				start = 2;
				end = showMax - 1;
			}
			if (end > totalPage - 1) {
				end = totalPage - 1;
				start = totalPage - (showMax - 2);
			}
			arr.push(1);
			if (start > 2) arr.push('...');
			for (let i = start; i <= end; i++) arr.push(i);
			if (end < totalPage - 1) arr.push('...');
			arr.push(totalPage);
		}
		return arr;
	}

	// 响应式数据
	const pageList = $derived(generatePageList());

	function changePage(page: number) {
		if (disabled || page < 1 || page > totalPage || page === currentPage) return;
		currentPage = page;
		onCurrentChange?.(page);
	}

	function changeSize(size: number) {
		if (disabled || size === pageSize) return;
		pageSize = size;
		if (currentPage > Math.ceil(total / size)) currentPage = 1;
		onSizeChange?.(size);
		sizesDropdownOpen = false;
	}

	function prevPage() {
		changePage(currentPage - 1);
	}
	function nextPage() {
		changePage(currentPage + 1);
	}

	function jumpConfirm() {
		const num = parseInt(jumperInput);
		if (!Number.isNaN(num)) changePage(num);
		jumperInput = '';
	}

	function handleKeydown(e: KeyboardEvent) {
		if (e.key === 'Enter') {
			jumpConfirm();
		}
	}

	// 计算下拉框应该显示的位置（不依赖实际 DOM）
	function calculateDropdownPosition(): { top: number; left: number; minWidth: number } {
		if (sizesSelectorRef) {
			const rect = sizesSelectorRef.getBoundingClientRect();

			// 预估高度（基于选项数量）
			const estimatedHeight = pageSizes.length * 32 + 8; // 每个选项约32px，加上padding
			const spaceBelow = window.innerHeight - rect.bottom;
			const spaceAbove = rect.top;

			let top: number;

			if (spaceBelow >= estimatedHeight) {
				// 下方空间足够，显示在下方
				top = rect.bottom + 4;
			} else if (spaceAbove >= estimatedHeight) {
				// 上方空间足够，显示在上方
				top = rect.top - estimatedHeight - 4;
			} else {
				// 两边都不够，优先显示在下方
				top = rect.bottom + 4;
			}

			return {
				top,
				left: rect.left,
				minWidth: rect.width
			};
		}
		return { top: 0, left: 0, minWidth: 0 };
	}

	// 更新下拉框样式字符串
	function updateDropdownStyle() {
		const { top, left, minWidth } = calculateDropdownPosition();
		dropdownStyleString = `position: fixed; top: ${top}px; left: ${left}px; min-width: ${minWidth}px; z-index: 9999;`;
	}

	// 切换下拉框 - 先计算位置再打开
	function toggleSizesDropdown() {
		if (!disabled) {
			if (!sizesDropdownOpen) {
				// 先计算位置
				updateDropdownStyle();
				// 再打开
				sizesDropdownOpen = true;
			} else {
				sizesDropdownOpen = false;
			}
		}
	}

	// 点击外部关闭下拉框
	function handleClickOutside(e: MouseEvent) {
		if (sizesSelectorRef && !sizesSelectorRef.contains(e.target as Node)) {
			sizesDropdownOpen = false;
		}
	}

	// 监听滚动和窗口变化更新位置
	$effect(() => {
		if (sizesDropdownOpen) {
			const handleUpdate = () => {
				updateDropdownStyle();
			};
			window.addEventListener('scroll', handleUpdate, true);
			window.addEventListener('resize', handleUpdate);
			document.addEventListener('click', handleClickOutside);

			return () => {
				window.removeEventListener('scroll', handleUpdate, true);
				window.removeEventListener('resize', handleUpdate);
				document.removeEventListener('click', handleClickOutside);
			};
		}
	});
</script>

<!-- svelte-ignore a11y_click_events_have_key_events -->
<!-- svelte-ignore a11y_no_static_element_interactions -->
<!-- svelte-ignore a11y_no_noninteractive_element_interactions -->
<div class={`el_pagination ${cls}`} class:disabled {...rest}>
	{#each layoutArr as item}
		{#if item === 'total'}
			<span class="el_pagination_total">共 {total} 条</span>
		{:else if item === 'sizes'}
			<div class="el_pagination_sizes">
				<div class="sizes_selector" bind:this={sizesSelectorRef} onclick={toggleSizesDropdown}>
					<span class="sizes_text">{pageSize}条/页</span>
					<span class="sizes_arrow" class:open={sizesDropdownOpen}>▼</span>
				</div>
				{#if sizesDropdownOpen}
					<ul class="sizes_dropdown_fixed" bind:this={dropdownRef} style={dropdownStyleString}>
						{#each pageSizes as s}
							<li
								class="sizes_option"
								class:selected={s === pageSize}
								onclick={() => changeSize(s)}
							>
								{s}条/页
							</li>
						{/each}
					</ul>
				{/if}
			</div>
		{:else if item === 'prev'}
			<button class="el_pagination_prev" onclick={prevPage} disabled={disabled || currentPage <= 1}
				>‹</button
			>
		{:else if item === 'pager'}
			<span class="el_pagination_pager">
				{#each pageList as p}
					{#if p === '...'}
						<span class="el_pagination_dots">...</span>
					{:else}
						<button
							class="el_pagination_page"
							class:active={p === currentPage}
							onclick={() => changePage(p as number)}
							{disabled}>{p}</button
						>
					{/if}
				{/each}
			</span>
		{:else if item === 'next'}
			<button
				class="el_pagination_next"
				onclick={nextPage}
				disabled={disabled || currentPage >= totalPage}>›</button
			>
		{:else if item === 'jumper'}
			<span class="el_pagination_jumper">
				前往<input
					bind:value={jumperInput}
					onkeydown={handleKeydown}
					onblur={jumpConfirm}
					{disabled}
				/>页
			</span>
		{/if}
	{/each}
</div>

<style lang="scss">
	.el_pagination {
		display: inline-flex;
		align-items: center;
		gap: 8px;
		font-size: 14px;
		color: #606266;
	}
	.el_pagination.disabled {
		opacity: 0.6;
		pointer-events: none;
	}
	.el_pagination_total {
		color: #606266;
	}

	// 自定义下拉选择器样式
	.el_pagination_sizes {
		position: relative;
		display: inline-block;

		.sizes_selector {
			display: flex;
			align-items: center;
			justify-content: space-between;
			gap: 8px;
			min-width: 90px;
			padding: 3px 8px;
			border: 1px solid #dcdfe6;
			border-radius: 4px;
			background: #fff;
			cursor: pointer;
			font-size: 13px;

			&:hover {
				border-color: #409eff;
			}

			.sizes_text {
				color: #606266;
			}

			.sizes_arrow {
				font-size: 10px;
				color: #c0c4cc;
				transition: transform 0.2s ease;

				&.open {
					transform: rotate(180deg);
				}
			}
		}
	}

	// fixed 定位的下拉框
	.sizes_dropdown_fixed {
		margin: 0;
		padding: 4px 0;
		background: #fff;
		border: 1px solid #e4e7ed;
		border-radius: 4px;
		box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.1);
		list-style: none;
		max-height: 200px;
		overflow-y: auto;

		.sizes_option {
			list-style: none;
			padding: 6px 12px;
			cursor: pointer;
			font-size: 13px;
			color: #606266;
			transition: background-color 0.2s;
			white-space: nowrap;

			&:hover {
				background-color: #f5f7fa;
			}

			&.selected {
				color: #409eff;
				background-color: #ecf5ff;
			}
		}
	}

	.el_pagination_prev,
	.el_pagination_next {
		padding: 3px 8px;
		border: 1px solid #dcdfe6;
		background: #fff;
		border-radius: 4px;
		cursor: pointer;
	}
	.el_pagination_prev:not(:disabled):hover,
	.el_pagination_next:not(:disabled):hover {
		border-color: #409eff;
		color: #409eff;
	}
	.el_pagination_prev:disabled,
	.el_pagination_next:disabled {
		color: #c0c4cc;
		cursor: not-allowed;
	}
	.el_pagination_pager {
		display: flex;
		gap: 4px;
		align-items: center;
	}
	.el_pagination_dots {
		padding: 0 4px;
		color: #c0c4cc;
	}
	.el_pagination_page {
		min-width: 28px;
		height: 28px;
		border: 1px solid #dcdfe6;
		background: #fff;
		border-radius: 4px;
		cursor: pointer;
	}
	.el_pagination_page:not(:disabled):hover {
		border-color: #409eff;
		color: #409eff;
	}
	.el_pagination_page.active {
		background: #409eff;
		color: #fff;
		border-color: #409eff;
	}
	.el_pagination_jumper {
		display: flex;
		align-items: center;
		justify-content: center;
		gap: 0.2rem;
	}
	.el_pagination_jumper input {
		width: 40px;
		height: 28px;
		border: 1px solid #dcdfe6;
		border-radius: 4px;
		text-align: center;
		outline: none;
	}
	.el_pagination_jumper input:focus {
		border-color: #409eff;
	}
</style>
