<script lang="ts">
	import Table from '$lib/element/ElTable.svelte';
	import type { TableColumn } from '$lib/element/ElTable.svelte';
    import ElLoading from '$lib/element/ElLoading.svelte';

	let loading = $state(false);
	let tableData = $state<any[]>([]);
    function showLoading() {
		loading = true;
		setTimeout(() => loading = false, 2000);
	}

	const columns: TableColumn[] = [
		{ prop: 'date', label: '日期', width: 180 },
		{ prop: 'name', label: '姓名', width: 180 },
		{ prop: 'address', label: '地址' }
	];

	async function loadData() {
		loading = true;
		// 模拟 API 请求
		await new Promise(resolve => setTimeout(resolve, 1500));
		tableData = [
			{ date: '2016-05-03', name: '王小虎', address: '上海市普陀区金沙江路 1518 弄' },
			{ date: '2016-05-02', name: '王小虎', address: '上海市普陀区金沙江路 1518 弄' },
			{ date: '2016-05-04', name: '王小虎', address: '上海市普陀区金沙江路 1518 弄' }
		];
		loading = false;
	}

	// 初始加载
	loadData();
</script>

<!-- 全屏加载 -->
<button onclick={showLoading}>显示全屏加载</button>
<ElLoading visible={loading} text="加载中..." fullscreen />

<!-- 区域加载 -->
<div style="position: relative; min-height: 200px;">
	<ElLoading visible={loading} text="加载中..." spinner="dots" />
	<!-- 内容区域 -->
</div>
<!-- 基础用法 -->
<Table
	data={tableData}
	{columns}
	{loading}
	loadingText="数据加载中..."
	border
/>

<!-- 不同动画效果 -->
<Table
	data={tableData}
	{columns}
	{loading}
	loadingSpinner="dots"
	loadingText="拼命加载中..."
	border
/>

<Table
	data={tableData}
	{columns}
	{loading}
	loadingSpinner="wave"
	loadingText="加载中..."
	border
/>