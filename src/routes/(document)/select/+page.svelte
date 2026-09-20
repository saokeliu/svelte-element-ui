<script lang="ts">
	import DemoBlock from '$lib/component/DemoBlock.svelte';
	import ElSelect from '$lib/element/ElSelect.svelte';

	// 基础单选
	let singleValue = $state('');
	
	// 可清空
	let clearableValue = $state('');
	
	// 可搜索
	let searchableValue = $state('');
	
	// 多选
	let multipleValue = $state<string[]>([]);
	
	// 禁用
	let disabledValue = $state('选项1');
	
	// 不同尺寸
	let sizeValue = $state('');
	
	// 选项数据
	let options = [
		{ value: '1', label: '黄金糕' },
		{ value: '2', label: '双皮奶' },
		{ value: '3', label: '蚵仔煎' },
		{ value: '4', label: '龙须面' },
		{ value: '5', label: '北京烤鸭' },
		{ value: '6', label: '东坡肉', disabled: true },
		{ value: '7', label: '叫花鸡' },
		{ value: '8', label: '西湖醋鱼' }
	];
</script>

<div class="select_container">
	<DemoBlock title="基础用法" code={''}>
		<ElSelect bind:value={singleValue} {options} placeholder="请选择">
			
		</ElSelect>
		<div style="margin-top: 8px; color: #666;">选中的值：{singleValue}</div>
	</DemoBlock>

	<DemoBlock title="可清空" code={''}>
		<ElSelect bind:value={clearableValue} {options} placeholder="可清空" clearable>
			
		</ElSelect>
		<div style="margin-top: 8px; color: #666;">选中的值：{clearableValue}</div>
	</DemoBlock>

	<DemoBlock title="可搜索" code={''}>
		<ElSelect bind:value={searchableValue} {options} placeholder="可搜索" filterable>
	
		</ElSelect>
		<div style="margin-top: 8px; color: #666;">选中的值：{searchableValue}</div>
	</DemoBlock>

	<DemoBlock title="多选" code={''}>
		<ElSelect bind:value={multipleValue} {options} placeholder="多选" multiple clearable>
			
		</ElSelect>
		<div style="margin-top: 8px; color: #666;">
			选中的值：{[...multipleValue].join(', ')}
		</div>
	</DemoBlock>

	<DemoBlock title="禁用状态" code={''}>
		<div style="display: flex; flex-direction: column; gap: 12px;">
			<ElSelect bind:value={disabledValue} {options} placeholder="禁用整个选择器" disabled>

			</ElSelect>
			
			<ElSelect bind:value={singleValue} {options} placeholder="禁用某个选项">

			</ElSelect>
		</div>
	</DemoBlock>

	<DemoBlock title="不同尺寸" code={''}>
		<div style="display: flex; flex-direction: column; gap: 12px;">
			<ElSelect bind:value={sizeValue} {options} size="large" placeholder="large 大尺寸">

			</ElSelect>
			<ElSelect bind:value={sizeValue} {options} size="medium" placeholder="medium 默认尺寸">

			</ElSelect>
			<ElSelect bind:value={sizeValue} {options} size="small" placeholder="small 小尺寸">
	
			</ElSelect>
			<ElSelect bind:value={sizeValue} {options} size="mini" placeholder="mini 迷你尺寸">

			</ElSelect>
		</div>
	</DemoBlock>
</div>

<style lang="scss">
	.select_container {
		max-width: 800px;
		margin: 0 auto;
		display: flex;
		flex-direction: column;
		gap: 16px;
		padding: 20px;
	}
</style>