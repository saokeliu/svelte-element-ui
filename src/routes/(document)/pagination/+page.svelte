<script lang="ts">
	import DemoBlock from '$lib/component/DemoBlock.svelte';
	import ElPagination from '$lib/element/ElPagination.svelte';

	// ========== 示例1：基础用法 ==========
	let currentPage1 = 1;
	let pageSize1 = 10;
	let total1 = 100;

	function handleCurrentChange1(page: number) {
		currentPage1 = page;
		console.log('示例1 - 当前页:', page);
	}

	function handleSizeChange1(size: number) {
		pageSize1 = size;
		console.log('示例1 - 每页条数:', size);
	}

	// ========== 示例2：自定义每页条数选项 ==========
	let currentPage2 = 1;
	let pageSize2 = 20;
	let total2 = 500;
	const pageSizes2 = [10, 20, 50, 100, 200];

	function handleCurrentChange2(page: number) {
		currentPage2 = page;
		console.log('示例2 - 当前页:', page);
	}

	function handleSizeChange2(size: number) {
		pageSize2 = size;
		currentPage2 = 1;
		console.log('示例2 - 每页条数:', size);
	}

	// ========== 示例3：自定义布局 ==========
	let currentPage3 = 1;
	let pageSize3 = 10;
	let total3 = 1000;
	// 可选组件：total(总数), sizes(每页条数), prev(上一页), pager(页码), next(下一页), jumper(跳转)
	const layout3 = 'total, sizes, prev, pager, next, jumper';

	function handleCurrentChange3(page: number) {
		currentPage3 = page;
		console.log('示例3 - 当前页:', page);
	}

	// ========== 示例4：简化布局 ==========
	let currentPage4 = 1;
	let pageSize4 = 10;
	let total4 = 200;
	const layout4 = 'prev, pager, next';

	// ========== 示例5：禁用状态 ==========
	let currentPage5 = 1;
	let pageSize5 = 10;
	let total5 = 150;
	let disabled5 = false;

	function toggleDisabled() {
		disabled5 = !disabled5;
	}

	// ========== 示例6：模拟异步加载 ==========
	let currentPage6 = 1;
	let pageSize6 = 10;
	let total6 = 0;
	let loading6 = false;
	let dataList6: string[] = [];

	async function loadData6() {
		loading6 = true;
		// 模拟 API 调用
		await new Promise(resolve => setTimeout(resolve, 500));
		
		// 模拟总条数
		total6 = 100;
		
		// 模拟数据
		const start = (currentPage6 - 1) * pageSize6;
		dataList6 = Array.from({ length: pageSize6 }, (_, i) => `第 ${start + i + 1} 条数据`);
		
		loading6 = false;
	}

	function handleCurrentChange6(page: number) {
		currentPage6 = page;
		loadData6();
	}

	function handleSizeChange6(size: number) {
		pageSize6 = size;
		currentPage6 = 1;
		loadData6();
	}

	// 初始加载
	loadData6();

	// ========== 示例7：暗色主题 ==========
	let currentPage7 = 1;
	let pageSize7 = 10;
	let total7 = 300;

	// ========== 示例8：右侧对齐 ==========
	let currentPage8 = 1;
	let pageSize8 = 10;
	let total8 = 250;
</script>

<div class="pagination-demo">
	<!-- 示例1：基础用法 -->
	<DemoBlock title="基础用法" code={''}>
		<ElPagination
			total={total1}
			currentPage={currentPage1}
			pageSize={pageSize1}
			onCurrentChange={handleCurrentChange1}
			onSizeChange={handleSizeChange1}
		/>
		<div class="info">
			当前第 {currentPage1} 页，每页 {pageSize1} 条
		</div>
	</DemoBlock>

	<!-- 示例2：自定义每页条数 -->
	<DemoBlock title="自定义每页条数" code={''}>
		<ElPagination
			total={total2}
			currentPage={currentPage2}
			pageSize={pageSize2}
			pageSizes={pageSizes2}
			onCurrentChange={handleCurrentChange2}
			onSizeChange={handleSizeChange2}
		/>
		<div class="info">
			当前第 {currentPage2} 页，每页 {pageSize2} 条
		</div>
	</DemoBlock>

	<!-- 示例3：完整布局 -->
	<DemoBlock title="完整布局" code={''}>
		<ElPagination
			total={total3}
			currentPage={currentPage3}
			pageSize={pageSize3}
			layout={layout3}
			onCurrentChange={handleCurrentChange3}
		/>
	</DemoBlock>

	<!-- 示例4：简化布局 -->
	<DemoBlock title="简化布局" code={''}>
		<ElPagination
			total={total4}
			currentPage={currentPage4}
			pageSize={pageSize4}
			layout={layout4}
			onCurrentChange={(page) => currentPage4 = page}
		/>
	</DemoBlock>

	<!-- 示例5：禁用状态 -->
	<DemoBlock title="禁用状态" code={''}>
		<button class="toggle-btn" on:click={toggleDisabled}>
			{disabled5 ? '启用' : '禁用'}分页
		</button>
		<ElPagination
			total={total5}
			currentPage={currentPage5}
			pageSize={pageSize5}
			disabled={disabled5}
			onCurrentChange={(page) => currentPage5 = page}
		/>
	</DemoBlock>

	<!-- 示例6：异步加载 -->
	<DemoBlock title="异步加载"code={''}>
		<div class="loading-info">
			{#if loading6}
				<span class="loading">加载中...</span>
			{:else}
				<div class="data-list">
					{#each dataList6 as item}
						<div class="data-item">{item}</div>
					{/each}
				</div>
			{/if}
		</div>
		<ElPagination
			total={total6}
			currentPage={currentPage6}
			pageSize={pageSize6}
			onCurrentChange={handleCurrentChange6}
			onSizeChange={handleSizeChange6}
		/>
	</DemoBlock>

	<!-- 示例7：暗色主题 -->
	<DemoBlock title="暗色主题" code={''}>
		<div class="dark-theme">
			<ElPagination
				total={total7}
				currentPage={currentPage7}
				pageSize={pageSize7}
				onCurrentChange={(page) => currentPage7 = page}
			/>
		</div>
	</DemoBlock>

	<!-- 示例8：右侧对齐 -->
	<DemoBlock title="右侧对齐" code={''}>
		<div class="right-align">
			<ElPagination
				total={total8}
				currentPage={currentPage8}
				pageSize={pageSize8}
				onCurrentChange={(page) => currentPage8 = page}
			/>
		</div>
	</DemoBlock>
</div>

<style lang="scss">
	.pagination-demo {
		max-width: 1200px;
		margin: 0 auto;
		padding: 20px;
		
		.info {
			margin-top: 15px;
			padding: 10px;
			background: #f5f7fa;
			border-radius: 4px;
			font-size: 14px;
			color: #606266;
		}
		
		.toggle-btn {
			margin-bottom: 15px;
			padding: 8px 16px;
			background: #409eff;
			color: white;
			border: none;
			border-radius: 4px;
			cursor: pointer;
			
			&:hover {
				background: #66b1ff;
			}
		}
		
		.loading-info {
			min-height: 200px;
			margin-bottom: 15px;
			
			.loading {
				display: flex;
				align-items: center;
				justify-content: center;
				height: 200px;
				color: #909399;
			}
			
			.data-list {
				border: 1px solid #e4e7ed;
				border-radius: 4px;
				
				.data-item {
					padding: 12px 16px;
					border-bottom: 1px solid #e4e7ed;
					
					&:last-child {
						border-bottom: none;
					}
					
					&:hover {
						background: #f5f7fa;
					}
				}
			}
		}
		
		.dark-theme {
			padding: 20px;
			background: #1e1e1e;
			border-radius: 8px;
			
			:global(.el_pagination),
			:global(.el_pagination_total) {
				color: #e4e7ed;
			}
			
			:global(.el_pagination_page),
			:global(.el_pagination_prev),
			:global(.el_pagination_next) {
				background: #2d2d2d;
				border-color: #404040;
				color: #e4e7ed;
				
				&:hover:not(:disabled) {
					border-color: #409eff;
					color: #409eff;
				}
			}
			
			:global(.el_pagination_page.active) {
				background: #409eff;
				color: #fff;
			}
			
			:global(.el_pagination_sizes select) {
				background: #2d2d2d;
				border-color: #404040;
				color: #e4e7ed;
			}
			
			:global(.el_pagination_jumper input) {
				background: #2d2d2d;
				border-color: #404040;
				color: #e4e7ed;
			}
		}
		
		.right-align {
			display: flex;
			justify-content: flex-end;
		}
	}
</style>