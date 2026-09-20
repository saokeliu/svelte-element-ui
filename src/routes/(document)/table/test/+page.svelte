<script lang="ts">
	import DemoBlock from '$lib/component/DemoBlock.svelte';
	import ElTable from '$lib/element/ElTable.svelte';

	const columns = [
    {
      type: 'selection' as const,
      width: 50,
      fixed: 'left' as const
    },
    {
      prop: 'date',
      label: '日期',
      width: 150,
      sortable: true
    },
    {
      label: '配送信息',
      children: [
        {
          prop: 'name',
          label: '姓名',
          width: 120,
          sortable: true
        },
        {
          label: '地址',
          children: [
            { prop: 'province', label: '省份', width: 120 },
            { prop: 'city', label: '市区', width: 120 },
            { prop: 'address', label: '详细地址', width: 300 },
            { prop: 'zip', label: '邮编', width: 100 }
          ]
        }
      ]
    },
    {
      prop: 'amount',
      label: '金额',
      width: 120,
      sortable: true,
      align: 'right' as const,
      formatter: (row: any) => `¥${row.amount}`
    }
  ];
  
  const tableData = [
    { date: '2016-05-03', name: '王小虎', province: '上海市', city: '普陀区', address: '金沙江路 1518 弄', zip: 200333, amount: 299 },
    { date: '2016-05-02', name: '张三', province: '北京市', city: '朝阳区', address: '建国门外大街 1 号', zip: 100020, amount: 459.5 },
    { date: '2016-05-04', name: '李四', province: '广东省', city: '深圳市', address: '南山区科技园 10 号', zip: 518057, amount: 189 }
  ];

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
		border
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
		max-width: 1300px;
		margin: 0 auto;
	}
</style>
