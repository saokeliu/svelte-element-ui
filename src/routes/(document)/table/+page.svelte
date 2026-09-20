<script lang="ts">
	import DemoBlock from '$lib/component/DemoBlock.svelte';
	import ElTable from '$lib/element/ElTable.svelte';

	// 表格列配置（对应 el-table-column）
	const columns = [
		{ type: 'selection', width: 55,fixed: 'left' },
		{ prop: 'date', label: '日期', width: 150, fixed: true, sortable: true },
		{ prop: 'name', label: '姓名', width: 120 },
		{ prop: 'province', label: '省份', width: 120 },
		{ prop: 'city', label: '市区', width: 120 },
		{ prop: 'address', label: '地址', formatter },
		{ prop: 'zip', label: '邮编', width: 120 },
		// 右侧固定，字符串写法完全通过 TS 校验
		{ label: '操作', width: 100, fixed: 'right', slot: 'operate' }
	];

	// 表格数据
	let tableData = $state([
		{
			date: '2016-05-02',
			name: '王小虎',
			province: '上海',
			city: '普陀区',
			address: '上海市普陀区金沙江路 1518 弄',
			zip: 200333
		},
		{
			date: '2016-05-03',
			name: '王小虎',
			province: '上海',
			city: '普陀区',
			address: '上海市普陀区金沙江路 1518 弄sssssssssssssssss',
			zip: 200333
		},
		{
			date: '2016-05-04',
			name: '王小虎',
			province: '上海',
			city: '普陀区',
			address: '上海市普陀区金沙江路 1518 弄',
			zip: 200333
		},
		{
			date: '2016-05-05',
			name: '王小虎',
			province: '上海',
			city: '普陀区',
			address: '上海市普陀区金沙江路 1518 弄',
			zip: 200333
		},
		{
			date: '2016-05-06',
			name: '王小虎',
			province: '上海',
			city: '普陀区',
			address: '上海市普陀区金沙江路 1518 弄',
			zip: 200333
		},

		{
			date: '2016-05-07',
			name: '王小虎',
			province: '上海',
			city: '普陀区',
			address: '上海市普陀区金沙江路 1518 弄',
			zip: 200333
		},
		{
			date: '2016-05-08',
			name: '王小虎',
			province: '上海',
			city: '普陀区',
			address: '上海市普陀区金沙江路 1518 弄',
			zip: 200333
		},

		{
			date: '2016-05-09',
			name: '王小虎',
			province: '上海',
			city: '普陀区',
			address: '上海市普陀区金沙江路 1518 弄',
			zip: 200333
		}
	]);

	function tableRowClassName({ rowIndex }: { row: unknown; rowIndex: number }) {
		if (rowIndex === 1) {
			return 'warning-row';
		} else if (rowIndex === 3) {
			return 'success-row';
		}
		return '';
	}

	function formatter(row: Record<string, unknown>) {
		return `地址：${row.address}`;
	}

	function handleClick(row: Record<string, unknown>) {
		console.log(row);
	}

	function handleCurrentChange(row: any, index: any) {
		console.log('选中行：', row, index);
	}
    function handleSortChange(prop: string, order: 'ascending' | 'descending' | null) {
		console.log('排序字段：', prop, '排序顺序：', order);
		// 此处可请求后端接口
	}

</script>

<div class="table_container">
	<ElTable
		data={tableData}
		{columns}
		height={350}
		highlightCurrentRow={true}
		defaultSort={{ prop: 'date', order: 'descending' }}
		onCurrentChange={handleCurrentChange}
		row_class_name={tableRowClassName}
        onSortChange={handleSortChange}
	>
		{#snippet children(row, col)}
			{#if col.slot === 'operate'}
				<button onclick={() => handleClick(row)}>查看</button>
				<button>编辑</button>
			{/if}
		{/snippet}
	</ElTable>
</div>

<style lang="scss" type="text/scss">
	.table_container {
		max-width: 800px;
		margin: 0 auto;
	}
</style>
