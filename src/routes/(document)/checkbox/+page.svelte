<script lang="ts">
	import DemoBlock from '$lib/component/DemoBlock.svelte';
	import ElCheckbox from '$lib/element/ElCheckbox.svelte';
	import ElCheckboxGroup from '$lib/element/ElCheckboxGroup.svelte';
	import ElRadio from '$lib/element/ElRadio.svelte';
	import ElForm from '$lib/element/ElForm.svelte';
	import ElFormItem from '$lib/element/ElFormItem.svelte';

	// ==================== 基础复选框 ====================
	let checkboxValue = $state(false);
	let checkboxDisabled = $state(false);
	let checkboxBorder = $state(false);
	let currentSize: 'large' | 'medium' | 'small' | 'mini' = $state('medium');
	let indeterminateValue = $state(false);

	// ==================== 复选框组 ====================
	let checkboxGroupValue = $state<string[]>(['music']);
	let checkboxGroupDisabled = $state(false);
	let checkboxGroupBorder = $state(false);
	let checkboxSizeControl: 'large' | 'medium' | 'small' | 'mini' = $state('medium');

	let groupOptions = [
		{ label: '音乐', value: 'music', disabled: false },
		{ label: '运动', value: 'sports', disabled: false },
		{ label: '阅读', value: 'reading', disabled: true },
		{ label: '旅行', value: 'travel', disabled: false }
	];

	// ==================== 全选/全不选 ====================
	let selectAllValue = $state<string[]>([]);
	let selectAllOptions = [
		{ label: '选项1', value: 'option1' },
		{ label: '选项2', value: 'option2' },
		{ label: '选项3', value: 'option3' }
	];

	const isAllSelected = $derived(selectAllValue.length === selectAllOptions.length);
	const isIndeterminate = $derived(selectAllValue.length > 0 && selectAllValue.length < selectAllOptions.length);

	function handleSelectAll() {
		if (isAllSelected) {
			selectAllValue = [];
		} else {
			selectAllValue = selectAllOptions.map(opt => opt.value);
		}
	}

	// ==================== 表单中的复选框 ====================
	let formData = $state({
		hobbies: ['music'],
		agree: false
	});
	let formDisabled = $state(false);
	let formSize: 'large' | 'medium' | 'small' | 'mini' = $state('medium');
	let formRef: any;

	async function handleSubmit() {
		const valid = await formRef?.validate();
		if (valid) {
			console.log('表单数据：', formData);
			alert('提交成功！');
		} else {
			console.log('验证失败');
		}
	}

	function handleReset() {
		formRef?.resetFields();
	}
</script>

<div class="checkbox_container">
	<!-- 基础复选框 -->
	<DemoBlock title="基础复选框" code={''}>
		<div style="display: flex; flex-direction: column; gap: 16px;">
			<div>
				<p style="margin-bottom: 8px; color: #606266;">默认状态：</p>
				<ElCheckbox bind:value={checkboxValue} label="checkbox1">复选框</ElCheckbox>
				<p style="margin-top: 8px; color: #909399; font-size: 12px;">当前选中：{checkboxValue ? '是' : '否'}</p>
			</div>

			<div>
				<p style="margin-bottom: 8px; color: #606266;">禁用状态：</p>
				<ElCheckbox label="disabled1" disabled>禁用的复选框</ElCheckbox>
				<ElCheckbox label="disabled2" disabled checked>禁用的选中状态</ElCheckbox>
			</div>

			<div>
				<p style="margin-bottom: 8px; color: #606266;">不同尺寸：</p>
				<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap;">
					<ElCheckbox size="large" bind:value={currentSize} label="large">大尺寸</ElCheckbox>
					<ElCheckbox size="medium" bind:value={currentSize} label="medium">中尺寸</ElCheckbox>
					<ElCheckbox size="small" bind:value={currentSize} label="small">小尺寸</ElCheckbox>
					<ElCheckbox size="mini" bind:value={currentSize} label="mini">迷你尺寸</ElCheckbox>
				</div>
				<p style="margin-top: 8px; color: #909399; font-size: 12px;">当前选中尺寸：{currentSize}</p>
				
				<div style="margin-top: 16px; padding: 12px; background: #f5f7fa; border-radius: 8px;">
					<p style="margin-bottom: 8px;">{currentSize} 尺寸的 Checkbox：</p>
					<div style="display: flex; gap: 16px; flex-wrap: wrap;">
						<ElCheckbox size={currentSize} bind:value={checkboxValue} label="option1">选项1</ElCheckbox>
						<ElCheckbox size={currentSize} bind:value={checkboxValue} label="option2">选项2</ElCheckbox>
						<ElCheckbox size={currentSize} bind:value={checkboxValue} label="option3">选项3</ElCheckbox>
					</div>
				</div>
			</div>

			<div>
				<p style="margin-bottom: 8px; color: #606266;">带边框：</p>
				<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap;">
					<ElCheckbox border={true} bind:value={checkboxBorder} label="true">边框模式</ElCheckbox>
					<ElCheckbox border={false} bind:value={checkboxBorder} label="false">无边框模式</ElCheckbox>
				</div>
				<p style="margin-top: 8px; color: #909399; font-size: 12px;">当前边框状态：{checkboxBorder ? '有边框' : '无边框'}</p>
			</div>

			<div>
				<p style="margin-bottom: 8px; color: #606266;">半选状态：</p>
				<ElCheckbox bind:value={indeterminateValue} indeterminate>半选状态</ElCheckbox>
				<p style="margin-top: 8px; color: #909399; font-size: 12px;">半选效果需要通过 JS 控制，通常用于全选场景</p>
			</div>

			<div>
				<p style="margin-bottom: 8px; color: #606266;">动态控制禁用：</p>
				<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap;">
					<ElCheckbox bind:value={checkboxDisabled} label="true" disabled={checkboxDisabled}>被禁用的选项</ElCheckbox>
					<button type="button" onclick={() => checkboxDisabled = !checkboxDisabled}>
						{checkboxDisabled ? '启用' : '禁用'}复选框
					</button>
				</div>
			</div>
		</div>
	</DemoBlock>

	<!-- 复选框组 -->
	<DemoBlock title="复选框组" code={''}>
		<div style="display: flex; flex-direction: column; gap: 16px;">
			<div>
				<p style="margin-bottom: 8px; color: #606266;">基础用法：</p>
				<ElCheckboxGroup bind:value={checkboxGroupValue}>
					<ElCheckbox label="music">音乐</ElCheckbox>
					<ElCheckbox label="sports">运动</ElCheckbox>
					<ElCheckbox label="reading">阅读</ElCheckbox>
					<ElCheckbox label="travel">旅行</ElCheckbox>
				</ElCheckboxGroup>
				<p style="margin-top: 8px; color: #909399; font-size: 12px;">当前选中：{checkboxGroupValue.join(', ') || '无'}</p>
			</div>

			<div>
				<p style="margin-bottom: 8px; color: #606266;">不同尺寸：</p>
				<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap;">
					<ElRadio size="large" bind:value={checkboxSizeControl} label="large">大尺寸</ElRadio>
					<ElRadio size="medium" bind:value={checkboxSizeControl} label="medium">中尺寸</ElRadio>
					<ElRadio size="small" bind:value={checkboxSizeControl} label="small">小尺寸</ElRadio>
					<ElRadio size="mini" bind:value={checkboxSizeControl} label="mini">迷你尺寸</ElRadio>
				</div>
				<p style="margin-top: 8px; color: #909399; font-size: 12px;">当前选中尺寸：{checkboxSizeControl}</p>
				<div style="margin-top: 12px;">
					<ElCheckboxGroup size={checkboxSizeControl} bind:value={checkboxGroupValue}>
						<ElCheckbox label="music">音乐</ElCheckbox>
						<ElCheckbox label="sports">运动</ElCheckbox>
						<ElCheckbox label="reading">阅读</ElCheckbox>
					</ElCheckboxGroup>
				</div>
			</div>

			<div>
				<p style="margin-bottom: 8px; color: #606266;">禁用整个组：</p>
				<ElCheckboxGroup bind:value={checkboxGroupValue} disabled={checkboxGroupDisabled}>
					<ElCheckbox label="music">音乐</ElCheckbox>
					<ElCheckbox label="sports">运动</ElCheckbox>
					<ElCheckbox label="reading">阅读</ElCheckbox>
				</ElCheckboxGroup>
				<div style="margin-top: 8px;">
					<button type="button" onclick={() => checkboxGroupDisabled = !checkboxGroupDisabled}>
						{checkboxGroupDisabled ? '启用' : '禁用'}整个组
					</button>
				</div>
			</div>

			<div>
				<p style="margin-bottom: 8px; color: #606266;">带边框的复选框组：</p>
				<ElCheckboxGroup bind:value={checkboxGroupValue} border={checkboxGroupBorder}>
					<ElCheckbox label="music">音乐</ElCheckbox>
					<ElCheckbox label="sports">运动</ElCheckbox>
					<ElCheckbox label="reading">阅读</ElCheckbox>
				</ElCheckboxGroup>
				<div style="margin-top: 8px;">
					<button type="button" onclick={() => checkboxGroupBorder = !checkboxGroupBorder}>
						{checkboxGroupBorder ? '移除边框' : '添加边框'}
					</button>
				</div>
			</div>

			<div>
				<p style="margin-bottom: 8px; color: #606266;">使用 options 配置：</p>
				<ElCheckboxGroup bind:value={checkboxGroupValue} options={groupOptions} />
				<p style="margin-top: 8px; color: #909399; font-size: 12px;">当前选中：{checkboxGroupValue.join(', ') || '无'}</p>
			</div>
		</div>
	</DemoBlock>

	<!-- 全选/半选示例 -->
	<DemoBlock title="全选/半选示例" code={''}>
		<div style="display: flex; flex-direction: column; gap: 16px;">
			<div>
				<ElCheckbox checked={isAllSelected} indeterminate={isIndeterminate} onclick={handleSelectAll}>
					全选
				</ElCheckbox>
			</div>
			<div style="display: flex; gap: 16px; flex-wrap: wrap; padding-left: 24px;">
				<ElCheckboxGroup bind:value={selectAllValue}>
					{#each selectAllOptions as option}
						<ElCheckbox label={option.value}>{option.label}</ElCheckbox>
					{/each}
				</ElCheckboxGroup>
			</div>
			<p style="margin-top: 8px; color: #909399; font-size: 12px;">当前选中：{selectAllValue.join(', ') || '无'}</p>
		</div>
	</DemoBlock>

	<!-- 表单中的复选框 -->
	<DemoBlock title="表单中的复选框" code={''}>
		<div style="margin-bottom: 16px;">
			<div style="display: flex; gap: 16px; margin-bottom: 16px;">
				<button type="button" onclick={() => formDisabled = !formDisabled}>
					{formDisabled ? '启用表单' : '禁用表单'}
				</button>
				<button type="button" onclick={handleSubmit}>提交</button>
				<button type="button" onclick={handleReset}>重置</button>
			</div>
			<div style="display: flex; gap: 16px; margin-bottom: 16px;">
				<label><input type="radio" bind:group={formSize} value="large" /> large</label>
				<label><input type="radio" bind:group={formSize} value="medium" /> medium</label>
				<label><input type="radio" bind:group={formSize} value="small" /> small</label>
				<label><input type="radio" bind:group={formSize} value="mini" /> mini</label>
			</div>
		</div>

		<ElForm
			bind:this={formRef}
			bind:model={formData}
			labelWidth="100px"
			labelPosition="right"
			disabled={formDisabled}
			size={formSize}
		>
			<ElFormItem label="兴趣爱好" prop="hobbies" required>
				<ElCheckboxGroup bind:value={formData.hobbies}>
					<ElCheckbox label="music">音乐</ElCheckbox>
					<ElCheckbox label="sports">运动</ElCheckbox>
					<ElCheckbox label="reading">阅读</ElCheckbox>
				</ElCheckboxGroup>
			</ElFormItem>

			<ElFormItem label="同意协议" prop="agree" required>
				<ElCheckbox bind:value={formData.agree}>我已阅读并同意用户协议</ElCheckbox>
			</ElFormItem>

			<ElFormItem>
				<div style="display: flex; gap: 12px;">
					<button type="button" onclick={handleSubmit}>提交</button>
					<button type="button" onclick={handleReset}>重置</button>
				</div>
			</ElFormItem>
		</ElForm>

		<div class="form_data_preview">
			<p>表单数据：</p>
			<pre>{JSON.stringify(formData, null, 2)}</pre>
		</div>
	</DemoBlock>
</div>

<style lang="scss">
	.checkbox_container {
		max-width: 900px;
		margin: 0 auto;
		display: flex;
		flex-direction: column;
		gap: 20px;
		padding: 20px;
	}

	.form_data_preview {
		margin-top: 12px;
		padding: 12px;
		background: #f5f7fa;
		border-radius: 4px;

		p {
			margin: 0 0 8px 0;
			font-size: 12px;
			color: #606266;
			font-weight: 500;
		}

		pre {
			font-size: 12px;
			margin: 0;
			color: #909399;
		}
	}
</style>