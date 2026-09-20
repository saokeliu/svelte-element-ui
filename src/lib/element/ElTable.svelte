<script lang="ts">
	import type { Snippet } from "svelte";
	import { onMount, onDestroy } from "svelte";
	import ElLoading from "./ElLoading.svelte";

	type ColType = "index" | "selection" | any;
	type ColumnFixed = boolean | "left" | "right" | any;
	type SortOrder = "ascending" | "descending" | null;
	type SortableType = boolean | "custom" | any;

	export type TableColumn = {
		type?: ColType;
		prop?: string;
		label?: string;
		width?: number | string;
		slot?: string;
		align?: "left" | "center" | "right";
		fixed?: ColumnFixed;
		sortable?: SortableType;
		formatter?: (row: Record<string, unknown>, column: TableColumn) => string;
		children?: TableColumn[];
		selectable?: (row: Record<string, unknown>) => boolean; // 新增 selectable 函数
	};

	type RowClassNameFunc = (params: { row: Record<string, unknown>; rowIndex: number }) => string;
	type CurrentChange = (row: Record<string, unknown> | null, index: number | null) => void;
	type SelectionChange = (rows: Record<string, unknown>[]) => void;
	type SortChange = (prop: string, order: SortOrder) => void;

	type DefaultSort = {
		prop: string;
		order: SortOrder;
	};

	// 扁平化的列结构
	type FlatColumn = {
		level: number;
		col: TableColumn;
		colspan: number;
		rowspan: number;
		visibleIndex: number;
	};

	let {
		data = [],
		columns = [],
		border = false,
		class: cls = "",
		row_class_name,
		height,
		maxHeight,
		highlightCurrentRow = false,
		defaultSort,
		loading = false,
		loadingText = "加载中...",
		loadingSpinner = "default",
		onCurrentChange,
		onSelectionChange,
		onSortChange,
		children,
		...rest
	} = $props<{
		data?: Record<string, unknown>[];
		columns?: TableColumn[];
		border?: boolean;
		class?: string;
		row_class_name?: RowClassNameFunc;
		height?: number | string;
		maxHeight?: number | string;
		highlightCurrentRow?: boolean;
		defaultSort?: DefaultSort;
		loading?: boolean;
		loadingText?: string;
		loadingSpinner?: "default" | "dots" | "wave";
		onCurrentChange?: CurrentChange;
		onSelectionChange?: SelectionChange;
		onSortChange?: SortChange;
		children?: Snippet<[row: Record<string, unknown>, col: TableColumn]>;
		[key: string]: any;
	}>();

	let scrollEl: HTMLDivElement;
	let tableEl: HTMLTableElement;
	let leftShadowVisible = $state(false);
	let rightShadowVisible = $state(false);

	// 排序状态
	let activeSortProp = $state<string | null>(null);
	let activeSortOrder = $state<SortOrder>(null);

	// 单选
	let currentIndex = $state<number | null>(null);
	// 多选选中项
	let selectedRows = $state<Record<string, unknown>[]>([]);

	// 原始数据源
	let sourceData = $state<Record<string, unknown>[]>([]);
	// 表格实际渲染数据
	let renderData = $state<Record<string, unknown>[]>([]);

	// 行索引映射
	type RowItem = { row: Record<string, unknown>; index: number };
	let rowList = $state<RowItem[]>([]);

	// 初始化默认排序标记（替代initDone）
	let firstInit = $state(true);

	// 获取 selection 列的 selectable 函数
	let selectionColumn = $derived(columns.find((col: any) => col.type === "selection"));

	// 判断行是否可选择
	function isRowSelectable(row: Record<string, unknown>): boolean {
		if (selectionColumn?.selectable) {
			return selectionColumn.selectable(row);
		}
		return true;
	}

	// 获取所有可选择的行
	function getSelectableRows(rows: Record<string, unknown>[]): Record<string, unknown>[] {
		return rows.filter((row) => isRowSelectable(row));
	}

	// ========== 多级表头处理函数 ==========

	// 计算列的 colspan
	function getColspan(cols: TableColumn[]): number {
		let count = 0;
		for (const col of cols) {
			if (col.children?.length) {
				count += getColspan(col.children);
			} else {
				count += 1;
			}
		}
		return count;
	}

	// 收集所有叶子列
	function collectLeafColumns(cols: TableColumn[]): TableColumn[] {
		const result: TableColumn[] = [];
		for (const col of cols) {
			if (col.children?.length) {
				result.push(...collectLeafColumns(col.children));
			} else {
				result.push(col);
			}
		}
		return result;
	}

	// 处理多级表头，生成扁平化的列结构
	function processHeaderColumns(
		cols: TableColumn[],
		level: number = 0,
	): {
		flatColumns: FlatColumn[];
		maxLevel: number;
	} {
		let flatColumns: FlatColumn[] = [];
		let maxLevel = level;

		for (const col of cols) {
			if (col.children?.length) {
				const childResult = processHeaderColumns(col.children, level + 1);
				flatColumns.push({
					level,
					col,
					colspan: getColspan(col.children),
					rowspan: 1,
					visibleIndex: -1,
				});
				flatColumns.push(...childResult.flatColumns);
				maxLevel = Math.max(maxLevel, childResult.maxLevel);
			} else {
				flatColumns.push({
					level,
					col,
					colspan: 1,
					rowspan: 0,
					visibleIndex: -1,
				});
				maxLevel = Math.max(maxLevel, level);
			}
		}

		return { flatColumns, maxLevel };
	}

	// 计算 rowspan
	function calculateRowspans(flatColumns: FlatColumn[], maxLevel: number): FlatColumn[] {
		const leafRowspan = maxLevel + 1;
		return flatColumns.map((flat) => {
			if (flat.colspan > 1) {
				return { ...flat, rowspan: 1 };
			} else {
				return { ...flat, rowspan: leafRowspan - flat.level };
			}
		});
	}

	// 生成表头行的函数
	function generateHeaderRows(): FlatColumn[][] {
		if (!columns.length) return [];

		const { flatColumns, maxLevel } = processHeaderColumns(columns);
		const flatWithRowspan = calculateRowspans(flatColumns, maxLevel);

		// 为叶子列分配可见索引
		const leaves = collectLeafColumns(columns);
		const leafIndexMap = new Map<TableColumn, number>();
		leaves.forEach((leaf, idx) => leafIndexMap.set(leaf, idx));

		for (const flat of flatWithRowspan) {
			if (flat.colspan === 1) {
				flat.visibleIndex = leafIndexMap.get(flat.col) ?? -1;
			}
		}

		// 按 level 分组构建行
		const rows: FlatColumn[][] = [];
		for (let i = 0; i <= maxLevel; i++) {
			rows.push([]);
		}

		for (const flat of flatWithRowspan) {
			rows[flat.level].push(flat);
		}

		return rows;
	}

	// 计算固定列偏移量
	function generateFixedLeftOffsets(): (number | null)[] {
		const offsets: (number | null)[] = [];
		let accumulateWidth = 0;
		for (let i = 0; i < leafColumns.length; i++) {
			const col = leafColumns[i];
			const isFixedLeft = col.fixed === "left" || col.fixed === true;
			if (isFixedLeft) {
				offsets[i] = accumulateWidth;
				const width = col.width ? parseFloat(col.width as string) : 0;
				accumulateWidth += width;
			} else {
				offsets[i] = null;
			}
		}
		return offsets;
	}

	function generateFixedRightOffsets(): (number | null)[] {
		const offsets: (number | null)[] = [];
		let accumulateWidth = 0;
		for (let i = leafColumns.length - 1; i >= 0; i--) {
			const col = leafColumns[i];
			const isFixedRight = col.fixed === "right";
			if (isFixedRight) {
				offsets[i] = accumulateWidth;
				const width = col.width ? parseFloat(col.width as string) : 0;
				accumulateWidth += width;
			} else {
				offsets[i] = null;
			}
		}
		return offsets;
	}

	// 响应式数据
	let leafColumns = $derived(collectLeafColumns(columns));
	let headerRows = $derived(generateHeaderRows());
	let fixedLeftOffsets = $derived(generateFixedLeftOffsets());
	let fixedRightOffsets = $derived(generateFixedRightOffsets());

	// =====【修改分区：拆分3个effect，移除initDone】=====
	// 1、源数据同步：data变化就赋值源数据
	$effect(() => {
		sourceData = [...data];
	});

	// 2、首次挂载执行默认排序，只跑一次
	$effect(() => {
		if (!firstInit) return;
		firstInit = false;
		if (defaultSort?.prop) {
			activeSortProp = defaultSort.prop;
			activeSortOrder = defaultSort.order;
			handleLocalSort(defaultSort.prop, defaultSort.order);
		} else {
			renderData = [...sourceData];
		}
	});

	//3、数据源更新：有激活排序就复用排序，无则直接赋值（新接口数据自动刷新表格）
	$effect(() => {
		if (activeSortProp && activeSortOrder !== null) {
			handleLocalSort(activeSortProp, activeSortOrder);
		} else {
			renderData = [...sourceData];
		}
	});

	// 渲染数据变化时更新行索引
	$effect(() => {
		rowList = renderData.map((row, index) => ({ row, index }));
	});

	// ========== 单选方法 ==========
	export function setCurrentRow(row?: Record<string, unknown>) {
		if (!row) {
			currentIndex = null;
			onCurrentChange?.(null, null);
			return;
		}
		const idx = renderData.findIndex((item) => item === row);
		currentIndex = idx > -1 ? idx : null;
		onCurrentChange?.(currentIndex !== null ? renderData[currentIndex] : null, currentIndex);
	}

	function handleRowClick(row: Record<string, unknown>, index: number) {
		if (!highlightCurrentRow) return;
		currentIndex = currentIndex === index ? null : index;
		onCurrentChange?.(currentIndex !== null ? renderData[currentIndex] : null, currentIndex);
	}

	// ========== 多选方法 ==========
	export function toggleRowSelection(row: Record<string, unknown>) {
		// 如果行不可选择，直接返回
		if (!isRowSelectable(row)) return;

		const existIndex = selectedRows.findIndex((item) => item === row);
		if (existIndex > -1) {
			selectedRows.splice(existIndex, 1);
		} else {
			selectedRows.push(row);
		}
		onSelectionChange?.([...selectedRows]);
	}

	export function toggleSelection(rows?: Record<string, unknown>[]) {
		if (!rows || rows.length === 0) {
			selectedRows = [];
			onSelectionChange?.([]);
			return;
		}
		// 只选择可被选中的行
		const selectableRows = rows.filter((row) => isRowSelectable(row));
		selectableRows.forEach((row) => {
			if (!selectedRows.includes(row)) {
				selectedRows.push(row);
			}
		});
		onSelectionChange?.([...selectedRows]);
	}

	export function clearSelection() {
		selectedRows = [];
		onSelectionChange?.([]);
	}

	function isRowSelected(row: Record<string, unknown>) {
		return selectedRows.some((item) => item === row);
	}

	// 判断是否有可被选中的行
	function hasSelectableRows(): boolean {
		return renderData.some((row) => isRowSelectable(row));
	}

	// 判断是否所有可选择的行都被选中
	function isAllSelectableRowsSelected(): boolean {
		const selectableRows = renderData.filter((row) => isRowSelectable(row));
		if (selectableRows.length === 0) return false;
		return selectableRows.every((row) => selectedRows.includes(row));
	}

	function handleSelectAll() {
		// 如果没有任何可被选中的行，直接返回
		if (!hasSelectableRows()) return;

		const selectableRows = renderData.filter((row) => isRowSelectable(row));

		if (isAllSelectableRowsSelected()) {
			// 全选状态：取消所有选中
			selectedRows = selectedRows.filter((row) => !selectableRows.includes(row));
		} else {
			// 非全选状态：选中所有可被选中的行
			selectableRows.forEach((row) => {
				if (!selectedRows.includes(row)) {
					selectedRows.push(row);
				}
			});
		}
		onSelectionChange?.([...selectedRows]);
	}

	// ========== 本地排序 ==========
	function handleLocalSort(prop: string, order: SortOrder) {
		if (!prop || !order) {
			renderData = [...sourceData];
			return;
		}
		renderData = [...sourceData].sort((a, b) => {
			const valA = a[prop] ?? "";
			const valB = b[prop] ?? "";
			if (typeof valA === "number" && typeof valB === "number") {
				return order === "ascending"
					? (valA as number) - (valB as number)
					: (valB as number) - (valA as number);
			}
			const strA = String(valA);
			const strB = String(valB);
			return order === "ascending"
				? strA.localeCompare(strB, "zh-CN")
				: strB.localeCompare(strA, "zh-CN");
		});
	}

	// ========== 表头排序切换 ==========
	function handleHeaderSort(col: TableColumn | undefined) {
		if (
			!col ||
			col.type === "selection" ||
			col.type === "index" ||
			!col.sortable ||
			!col.prop
		) {
			return;
		}

		let nextOrder: SortOrder;
		if (activeSortProp !== col.prop) {
			activeSortProp = col.prop;
			nextOrder = "ascending";
		} else {
			if (activeSortOrder === "ascending") {
				nextOrder = "descending";
			} else if (activeSortOrder === "descending") {
				nextOrder = null;
				activeSortProp = null;
			} else {
				nextOrder = "ascending";
			}
		}
		activeSortOrder = nextOrder;

		onSortChange?.(col.prop, nextOrder);

		if (col.sortable !== "custom") {
			handleLocalSort(col.prop, nextOrder);
		}
	}

	// ========== 事件委托 ==========
	function delegateClick(e: MouseEvent) {
		const target = e.target as HTMLElement;

		// 如果点击的是 checkbox 区域，直接返回，不触发行点击
		if (target.closest(".checkbox_wrapper")) {
			return;
		}

		const isInCustomSlot = target.closest('[data-slot-content="true"]');
		if (isInCustomSlot) {
			// 只执行可能需要的 checkbox/排序逻辑，不触发行选中
			const selectAll = target.closest(".table_select_all");
			if (selectAll) {
				e.stopPropagation();
				handleSelectAll();
				return;
			}

			const itemCheck = target.closest(".table_select_item");
			if (itemCheck) {
				e.stopPropagation();
				const tr: any = itemCheck.closest("tr[data-row-index]");
				if (!tr) return;
				const idx = Number(tr.dataset.rowIndex);
				const row = rowList[idx]?.row;
				if (row && isRowSelectable(row)) toggleRowSelection(row);
				return;
			}

			const sortTh = target.closest(".sortable-th");
			if (sortTh) {
				e.stopPropagation();
				for (const row of headerRows) {
					for (let i = 0; i < row.length; i++) {
						const th = sortTh.parentElement?.children[i] as HTMLElement;
						if (th === sortTh) {
							const flatCol = row[i];
							if (flatCol && flatCol.colspan === 1) {
								handleHeaderSort(flatCol.col);
							}
							break;
						}
					}
				}
			}
			return;
		}

		const selectAll = target.closest(".table_select_all");
		if (selectAll) {
			e.stopPropagation();
			handleSelectAll();
			return;
		}

		const itemCheck = target.closest(".table_select_item");
		if (itemCheck) {
			e.stopPropagation();
			const tr: any = itemCheck.closest("tr[data-row-index]");
			if (!tr) return;
			const idx = Number(tr.dataset.rowIndex);
			const row = rowList[idx]?.row;
			if (row && isRowSelectable(row)) toggleRowSelection(row);
			return;
		}

		const sortTh = target.closest(".sortable-th");
		if (sortTh) {
			e.stopPropagation();
			for (const row of headerRows) {
				for (let i = 0; i < row.length; i++) {
					const th = sortTh.parentElement?.children[i] as HTMLElement;
					if (th === sortTh) {
						const flatCol = row[i];
						if (flatCol && flatCol.colspan === 1) {
							handleHeaderSort(flatCol.col);
						}
						break;
					}
				}
			}
			return;
		}

		const tr: any = target.closest("tr[data-row-index]");
		if (tr) {
			const idx = Number(tr.dataset.rowIndex);
			const row = rowList[idx]?.row;
			if (row) handleRowClick(row, idx);
		}
	}

	// 全选框状态同步
	$effect(() => {
		const selectAll = tableEl?.querySelector(".table_select_all") as HTMLInputElement;
		if (!selectAll || !renderData.length) return;

		const selectableRows = renderData.filter((row) => isRowSelectable(row));
		const selectedSelectableCount = selectableRows.filter((row) =>
			selectedRows.includes(row),
		).length;

		selectAll.checked =
			selectedSelectableCount === selectableRows.length && selectableRows.length > 0;
		selectAll.indeterminate =
			selectedSelectableCount > 0 && selectedSelectableCount < selectableRows.length;
	});

	// 滚动监听
	onMount(() => {
		if (!scrollEl || !tableEl) return;

		tableEl.addEventListener("click", delegateClick);

		const handleScroll = () => {
			const { scrollLeft, scrollWidth, clientWidth } = scrollEl;
			leftShadowVisible = scrollLeft > 0;
			rightShadowVisible = scrollLeft < scrollWidth - clientWidth;
		};
		scrollEl.addEventListener("scroll", handleScroll);
		handleScroll();

		onDestroy(() => {
			tableEl?.removeEventListener("click", delegateClick);
			scrollEl?.removeEventListener("scroll", handleScroll);
		});
	});

	// 单元格格式化
	function getCellValue(row: Record<string, unknown>, col: TableColumn) {
		if (col.formatter) {
			return col.formatter(row, col);
		}
		return row[col.prop || ""] ?? "";
	}
</script>

<!-- svelte-ignore a11y_click_events_have_key_events -->
<!-- svelte-ignore a11y_no_noninteractive_element_interactions -->
<div
	class={`el_table_wrapper ${cls}`}
	style:height={height ? `${height}px` : "auto"}
	style:max-height={maxHeight ? `${maxHeight}px` : "none"}
	{...rest}
>
	<ElLoading visible={loading} text={loadingText} spinner={loadingSpinner} />
	<div
		class="table_scroll"
		bind:this={scrollEl}
		style:height={height ? `${height}px` : "auto"}
		style:max-height={maxHeight ? `${maxHeight}px` : "auto"}
	>
		<table bind:this={tableEl} class="el_table" class:is-border={border}>
			<thead>
				{#each headerRows as row}
					<tr>
						{#each row as flatCol}
							{@const leftOffset =
								flatCol.visibleIndex !== -1
									? fixedLeftOffsets[flatCol.visibleIndex]
									: null}
							{@const rightOffset =
								flatCol.visibleIndex !== -1
									? fixedRightOffsets[flatCol.visibleIndex]
									: null}
							<th
								colspan={flatCol.colspan}
								rowspan={flatCol.rowspan}
								class:fixed-left={flatCol.col.fixed === "left" ||
									flatCol.col.fixed === true}
								class:fixed-right={flatCol.col.fixed === "right"}
								class:sortable-th={!!flatCol.col.sortable && flatCol.colspan === 1}
								style:width={flatCol.col.width ? `${flatCol.col.width}px` : "auto"}
								style:text-align={flatCol.col.align ?? "center"}
								style:left={leftOffset !== null ? `${leftOffset}px` : undefined}
								style:right={rightOffset !== null ? `${rightOffset}px` : undefined}
								data-shadow-left={flatCol.col.type !== "selection" &&
									leftShadowVisible}
								data-shadow-right={flatCol.col.type !== "selection" &&
									rightShadowVisible}
							>
								{#if flatCol.col.type === "selection"}
									<label
										class="checkbox_wrapper"
										onclick={(e) => e.stopPropagation()}
									>
										<input
											type="checkbox"
											class="table_select_all"
											onchange={handleSelectAll}
											disabled={!hasSelectableRows()}
										/>
										<span class="checkbox_custom"></span>
									</label>
								{:else if flatCol.col.type === "index"}
									{""}
								{:else}
									<div class="header_inner">
										<span class="label">{flatCol.col.label}</span>
										{#if flatCol.col.sortable && flatCol.colspan === 1}
											<span class="sort_icons">
												<span
													class="arrow up"
													class:active={activeSortProp ===
														flatCol.col.prop &&
														activeSortOrder === "ascending"}
												></span>
												<span
													class="arrow down"
													class:active={activeSortProp ===
														flatCol.col.prop &&
														activeSortOrder === "descending"}
												></span>
											</span>
										{/if}
									</div>
								{/if}
							</th>
						{/each}
					</tr>
				{/each}
			</thead>

			<tbody>
				{#if renderData.length === 0}
					<tr class="empty_row">
						<td
							colspan={leafColumns.length}
							style="text-align: center; padding: 40px 0;"
						>
							暂无数据
						</td>
					</tr>
				{:else}
					{#each renderData as row, rowIndex}
						{@const rowSelectable = isRowSelectable(row)}
						<tr
							data-row-index={rowIndex}
							class={row_class_name?.({ row, rowIndex }) ?? ""}
							class:current-row={highlightCurrentRow && currentIndex === rowIndex}
						>
							{#each leafColumns as col, colIndex}
								{@const leftOffset = fixedLeftOffsets[colIndex]}
								{@const rightOffset = fixedRightOffsets[colIndex]}
								<td
									class:fixed-left={col.fixed === "left" || col.fixed === true}
									class:fixed-right={col.fixed === "right"}
									style:width={col.width ? `${col.width}px` : "auto"}
									style:text-align={col.align ?? "center"}
									style:left={leftOffset !== null ? `${leftOffset}px` : undefined}
									style:right={rightOffset !== null
										? `${rightOffset}px`
										: undefined}
									data-shadow-left={col.type !== "selection" && leftShadowVisible}
									data-shadow-right={col.type !== "selection" &&
										rightShadowVisible}
								>
									{#if col.type === "selection"}
										<label
											class="checkbox_wrapper"
											onclick={(e) => e.stopPropagation()}
										>
											<input
												type="checkbox"
												class="table_select_item"
												checked={isRowSelected(row)}
												disabled={!rowSelectable}
												onchange={() => toggleRowSelection(row)}
											/>
											<span class="checkbox_custom"></span>
										</label>
									{:else if col.type === "index"}
										{rowIndex + 1}
									{:else if col.slot && children}
										<div data-slot-content="true">
											{@render children(row, col)}
										</div>
									{:else}
										{@html getCellValue(row, col)}
									{/if}
								</td>
							{/each}
						</tr>
					{/each}
				{/if}
			</tbody>
		</table>
	</div>
</div>

<style lang="scss">
	.el_table_wrapper {
		width: 100%;
		position: relative;
		overflow: hidden;
		box-sizing: border-box;
	}

	.table_scroll {
		width: 100%;
		overflow: auto;
		-webkit-overflow-scrolling: touch;
		box-sizing: border-box;
		max-height: inherit;
	}

	.el_table {
		width: max-content;
		min-width: 100%;
		background-color: #fff;
		font-size: 14px;
		color: #333;
		border-collapse: separate;
		border-spacing: 0;
		box-sizing: border-box;

		th,
		td {
			padding: 12px 8px;
			border-bottom: 1px solid #ebeef5;
			position: relative;
			box-sizing: border-box;
		}

		th {
			background: #f5f7fa;
			user-select: none;
			&.sortable-th {
				cursor: pointer;
				&:hover {
					background: #eef1f6;
				}
			}
		}

		/* 表头吸顶 - 所有表头行都吸顶，但通过 top:0 让它们堆叠 */
		thead tr th {
			position: sticky;
			top: 0;
			z-index: 22;
		}

		/* 左侧固定列 */
		thead th.fixed-left,
		tbody td.fixed-left {
			position: sticky;
			z-index: 23;
		}

		/* 右侧固定列 */
		thead th.fixed-right,
		tbody td.fixed-right {
			position: sticky;
			z-index: 23;
		}

		/* 表体固定列 */
		tbody td.fixed-left,
		tbody td.fixed-right {
			z-index: 21;
		}

		/* ========== 行样式优先级 ========== */
		tbody td {
			background-color: #fff;
		}

		tbody td.fixed-left,
		tbody td.fixed-right {
			background-color: #fff;
		}

		/* 自定义行样式 */
		tbody tr.success-row {
			background-color: #f0f9eb;
		}
		tbody tr.warning-row {
			background-color: oldlace;
		}
		tbody tr.info-row {
			background-color: #f4f4f5;
		}
		tbody tr.danger-row {
			background-color: #fef0f0;
		}

		/* 自定义行所有单元格继承行背景 */
		tbody tr.success-row td,
		tbody tr.success-row td.fixed-left,
		tbody tr.success-row td.fixed-right {
			background-color: inherit;
		}
		tbody tr.warning-row td,
		tbody tr.warning-row td.fixed-left,
		tbody tr.warning-row td.fixed-right {
			background-color: inherit;
		}
		tbody tr.info-row td,
		tbody tr.info-row td.fixed-left,
		tbody tr.info-row td.fixed-right {
			background-color: inherit;
		}
		tbody tr.danger-row td,
		tbody tr.danger-row td.fixed-left,
		tbody tr.danger-row td.fixed-right {
			background-color: inherit;
		}

		/* 悬停效果 */
		tbody tr:hover {
			background-color: #fafafa !important;
		}
		tbody tr:hover td,
		tbody tr:hover td.fixed-left,
		tbody tr:hover td.fixed-right {
			background-color: inherit !important;
		}

		/* 当前选中行 */
		tbody tr.current-row {
			background-color: #ecf5ff !important;
		}
		tbody tr.current-row td,
		tbody tr.current-row td.fixed-left,
		tbody tr.current-row td.fixed-right {
			background-color: inherit !important;
		}

		/* 固定列阴影 */
		.fixed-left {
			&::after {
				content: "";
				position: absolute;
				top: 0;
				right: 0;
				width: 10px;
				height: 100%;
				background: linear-gradient(to right, rgba(0, 0, 0, 0.12), transparent);
				opacity: 0;
				pointer-events: none;
				z-index: 22;
			}
			&[data-shadow-left="true"]::after {
				opacity: 1;
			}
		}

		.fixed-right {
			&::before {
				content: "";
				position: absolute;
				top: 0;
				left: 0;
				width: 10px;
				height: 100%;
				background: linear-gradient(to left, rgba(0, 0, 0, 0.12), transparent);
				opacity: 0;
				pointer-events: none;
				z-index: 22;
			}
			&[data-shadow-right="true"]::before {
				opacity: 1;
			}
		}

		/* 边框模式 */
		&.is-border {
			th,
			td {
				border: 1px solid #ebeef5;
			}
		}

		/* 空数据行 */
		.empty_row td {
			color: #999;
			padding: 24px 0;
			text-align: center;
		}

		/* 表头内部布局 */
		.header_inner {
			display: flex;
			align-items: center;
			justify-content: center;
			gap: 6px;
		}

		/* 排序图标 */
		.sort_icons {
			display: inline-flex;
			flex-direction: column;
			gap: 2px;
			line-height: 1;
		}

		.arrow {
			width: 0;
			height: 0;
			border-left: 4px solid transparent;
			border-right: 4px solid transparent;
			opacity: 0.4;
			transition: all 0.2s ease;

			&.up {
				border-bottom: 4px solid #c0c4cc;
			}
			&.down {
				border-top: 4px solid #c0c4cc;
			}
			&.active {
				opacity: 1;
				&.up {
					border-bottom-color: #409eff;
				}
				&.down {
					border-top-color: #409eff;
				}
			}
		}

		.sortable-th:hover .arrow {
			opacity: 0.9;
		}

		/* 复选框样式 */
		.checkbox_wrapper {
			display: inline-block;
			position: relative;
			width: 15px;
			height: 15px;
			cursor: pointer;
			margin: 0 auto;

			input:disabled {
				cursor: not-allowed;
				& + .checkbox_custom {
					background-color: #f5f7fa;
					border-color: #e4e7ed;
					cursor: not-allowed;
				}
			}
		}
		.checkbox_wrapper input {
			position: absolute;
			opacity: 0;
			width: 100%;
			height: 100%;
			cursor: pointer;
		}
		.checkbox_wrapper input:disabled {
			cursor: not-allowed;
		}
		.checkbox_custom {
			display: block;
			width: 100%;
			height: 100%;
			border: 1px solid #dcdfe6;
			border-radius: 2px;
			background-color: #fff;
			transition: all 0.2s;
			box-sizing: border-box;
			&::after {
				content: "";
				position: absolute;
				top: 1px;
				left: 5px;
				width: 5px;
				height: 10px;
				border: 2px solid #fff;
				border-top: none;
				border-left: none;
				transform: rotate(45deg) scale(0);
				transition: all 0.2s cubic-bezier(0.12, 0.4, 0.29, 1.46);
				opacity: 0;
				box-sizing: border-box;
			}
		}
		.checkbox_wrapper input:checked + .checkbox_custom {
			background-color: #409eff;
			border-color: #409eff;
			&::after {
				transform: rotate(45deg) scale(1);
				opacity: 1;
			}
		}
		.checkbox_wrapper input:indeterminate + .checkbox_custom {
			background-color: #409eff;
			border-color: #409eff;
			&::after {
				border: none;
				background-color: #fff;
				width: 8px;
				height: 2px;
				top: 50%;
				left: 50%;
				transform: translate(-50%, -50%) scale(1);
				opacity: 1;
			}
		}
		.checkbox_wrapper:hover .checkbox_custom {
			border-color: #409eff;
		}
		.checkbox_wrapper input:disabled:checked + .checkbox_custom,
		.checkbox_wrapper input:disabled + .checkbox_custom {
			background-color: #f5f7fa;
			border-color: #e4e7ed;
			&::after {
				border-color: #c0c4cc;
			}
		}
	}
</style>
