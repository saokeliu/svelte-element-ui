<script lang="ts">
	import DemoBlock from '$lib/component/DemoBlock.svelte';
	import ElRadio from '$lib/element/ElRadio.svelte';
	import ElRadioGroup from '$lib/element/ElRadioGroup.svelte';
	import ElForm from '$lib/element/ElForm.svelte';
	import ElFormItem from '$lib/element/ElFormItem.svelte';

	// ==================== 基础单选框 ====================
	let radioValue = $state('option1');
	let radioDisabled = $state(false);
	let radioBorder = $state(false);
	let currentSize: 'large' | 'medium' | 'small' | 'mini' = $state('medium');

	// ==================== 单选框组 ====================
	let radioGroupValue = $state('male');
	let radioGroupDisabled = $state(false);
	let radioGroupSize: 'large' | 'medium' | 'small' | 'mini' = $state('medium');

	// ==================== 带边框的单选框组 ====================
	let radioBorderGroupValue = $state('beijing');
	let radioBorderGroupDisabled = $state(false);

	// ==================== 按钮样式的单选框组 ====================
	let radioButtonValue = $state('option1');
	let radioButtonDisabled = $state(false);
	let radioButtonSize: 'large' | 'medium' | 'small' | 'mini' = $state('medium');

	// ==================== 表单中的单选框 ====================
	let formData = $state({
		gender: 'male',
		age: 'young',
		city: 'shanghai'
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

<div class="radio_container">
	<!-- 基础单选框 -->
	<DemoBlock title="基础单选框" code={''}>
		<div style="display: flex; flex-direction: column; gap: 16px;">
			<div>
				<p style="margin-bottom: 8px; color: #606266;">默认状态：</p>
				<ElRadio bind:value={radioValue} label="option1">选项1</ElRadio>
				<ElRadio bind:value={radioValue} label="option2">选项2</ElRadio>
				<ElRadio bind:value={radioValue} label="option3">选项3</ElRadio>
				<p style="margin-top: 8px; color: #909399; font-size: 12px;">当前选中值：{radioValue}</p>
			</div>

			<div>
				<p style="margin-bottom: 8px; color: #606266;">禁用状态：</p>
				<ElRadio label="disabled1" disabled>禁用的单选框</ElRadio>
				<ElRadio label="disabled2" disabled checked>禁用的选中状态</ElRadio>
			</div>

			<div>
				<p style="margin-bottom: 8px; color: #606266;">不同尺寸：</p>
				<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap;">
					<ElRadio size="large" bind:value={currentSize} label="large">大尺寸</ElRadio>
					<ElRadio size="medium" bind:value={currentSize} label="medium">中尺寸</ElRadio>
					<ElRadio size="small" bind:value={currentSize} label="small">小尺寸</ElRadio>
					<ElRadio size="mini" bind:value={currentSize} label="mini">迷你尺寸</ElRadio>
				</div>
				<p style="margin-top: 8px; color: #909399; font-size: 12px;">当前选中尺寸：{currentSize}</p>
				
				<div style="margin-top: 16px; padding: 12px; background: #f5f7fa; border-radius: 8px;">
					<p style="margin-bottom: 8px;">{currentSize} 尺寸的 Radio：</p>
					<div style="display: flex; gap: 16px; flex-wrap: wrap;">
						<ElRadio size={currentSize} bind:value={radioValue} label="option1">选项1</ElRadio>
						<ElRadio size={currentSize} bind:value={radioValue} label="option2">选项2</ElRadio>
						<ElRadio size={currentSize} bind:value={radioValue} label="option3">选项3</ElRadio>
					</div>
				</div>
			</div>

			<div>
				<p style="margin-bottom: 8px; color: #606266;">带边框：</p>
				<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap;">
					<ElRadio border={true} bind:value={radioBorder} label="true">边框模式</ElRadio>
					<ElRadio border={false} bind:value={radioBorder} label="false">无边框模式</ElRadio>
				</div>
				<p style="margin-top: 8px; color: #909399; font-size: 12px;">当前边框状态：{radioBorder ? '有边框' : '无边框'}</p>
			</div>

			<div>
				<p style="margin-bottom: 8px; color: #606266;">动态控制禁用：</p>
				<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap;">
					<ElRadio bind:value={radioDisabled} label="true" disabled={radioDisabled}>被禁用的选项</ElRadio>
					<button type="button" onclick={() => radioDisabled = !radioDisabled}>
						{radioDisabled ? '启用' : '禁用'}单选框
					</button>
				</div>
			</div>
		</div>
	</DemoBlock>

	<!-- 单选框组 -->
	<DemoBlock title="单选框组" code={''}>
		<div style="display: flex; flex-direction: column; gap: 16px;">
			<div>
				<p style="margin-bottom: 8px; color: #606266;">基础用法：</p>
				<ElRadioGroup bind:value={radioGroupValue}>
					<ElRadio label="male">男</ElRadio>
					<ElRadio label="female">女</ElRadio>
					<ElRadio label="other">其他</ElRadio>
				</ElRadioGroup>
				<p style="margin-top: 8px; color: #909399; font-size: 12px;">当前选中：{radioGroupValue}</p>
			</div>

			<div>
				<p style="margin-bottom: 8px; color: #606266;">不同尺寸：</p>
				<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap;">
					<ElRadioGroup size="large" bind:value={radioGroupSize}>
						<ElRadio label="large">大尺寸</ElRadio>
						<ElRadio label="medium">中尺寸</ElRadio>
						<ElRadio label="small">小尺寸</ElRadio>
					</ElRadioGroup>
				</div>
				<p style="margin-top: 8px; color: #909399; font-size: 12px;">当前选中尺寸：{radioGroupSize}</p>
			</div>

			<div>
				<p style="margin-bottom: 8px; color: #606266;">禁用整个组：</p>
				<ElRadioGroup bind:value={radioGroupValue} disabled={radioGroupDisabled}>
					<ElRadio label="male">男</ElRadio>
					<ElRadio label="female">女</ElRadio>
					<ElRadio label="other">其他</ElRadio>
				</ElRadioGroup>
				<div style="margin-top: 8px;">
					<button type="button" onclick={() => radioGroupDisabled = !radioGroupDisabled}>
						{radioGroupDisabled ? '启用' : '禁用'}整个组
					</button>
				</div>
			</div>

			<div>
				<p style="margin-bottom: 8px; color: #606266;">带边框的单选框组：</p>
				<ElRadioGroup bind:value={radioBorderGroupValue} border={true}>
					<ElRadio label="beijing">北京</ElRadio>
					<ElRadio label="shanghai">上海</ElRadio>
					<ElRadio label="guangzhou">广州</ElRadio>
					<ElRadio label="shenzhen">深圳</ElRadio>
				</ElRadioGroup>
				<p style="margin-top: 8px; color: #909399; font-size: 12px;">当前选中：{radioBorderGroupValue}</p>
			</div>
		</div>
	</DemoBlock>

	<!-- 按钮样式的单选框组 -->
	<DemoBlock title="按钮样式" code={''}>
		<div style="display: flex; flex-direction: column; gap: 16px;">
			<div>
				<p style="margin-bottom: 8px; color: #606266;">基础按钮样式：</p>
				<div class="radio_button_group">
					<label class="radio_button" class:active={radioButtonValue === 'option1'}>
						<ElRadio bind:value={radioButtonValue} label="option1">按钮1</ElRadio>
					</label>
					<label class="radio_button" class:active={radioButtonValue === 'option2'}>
						<ElRadio bind:value={radioButtonValue} label="option2">按钮2</ElRadio>
					</label>
					<label class="radio_button" class:active={radioButtonValue === 'option3'}>
						<ElRadio bind:value={radioButtonValue} label="option3">按钮3</ElRadio>
					</label>
				</div>
				<p style="margin-top: 8px; color: #909399; font-size: 12px;">当前选中：{radioButtonValue}</p>
			</div>

			<div>
				<p style="margin-bottom: 8px; color: #606266;">不同尺寸的按钮样式：</p>
				<div style="display: flex; gap: 16px; flex-direction: column;">
					<div class="radio_button_group radio_button_group_large">
						<label class="radio_button" class:active={radioButtonSize === 'large'}>
							<ElRadio size="large" bind:value={radioButtonSize} label="large">大尺寸</ElRadio>
						</label>
						<label class="radio_button" class:active={radioButtonSize === 'medium'}>
							<ElRadio size="medium" bind:value={radioButtonSize} label="medium">中尺寸</ElRadio>
						</label>
						<label class="radio_button" class:active={radioButtonSize === 'small'}>
							<ElRadio size="small" bind:value={radioButtonSize} label="small">小尺寸</ElRadio>
						</label>
					</div>
				</div>
			</div>

			<div>
				<p style="margin-bottom: 8px; color: #606266;">禁用按钮样式：</p>
				<div class="radio_button_group">
					<label class="radio_button">
						<ElRadio label="disabled1" disabled>禁用按钮</ElRadio>
					</label>
					<label class="radio_button">
						<ElRadio label="disabled2" disabled checked>禁用选中</ElRadio>
					</label>
				</div>
			</div>
		</div>
	</DemoBlock>

	<!-- 表单中的单选框 -->
	<DemoBlock title="表单中的单选框" code={''}>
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
			<ElFormItem label="性别" prop="gender" required>
				<ElRadioGroup bind:value={formData.gender}>
					<ElRadio label="male">男</ElRadio>
					<ElRadio label="female">女</ElRadio>
				</ElRadioGroup>
			</ElFormItem>

			<ElFormItem label="年龄段" prop="age" required>
				<ElRadioGroup bind:value={formData.age} border>
					<ElRadio label="young">青年</ElRadio>
					<ElRadio label="middle">中年</ElRadio>
					<ElRadio label="old">老年</ElRadio>
				</ElRadioGroup>
			</ElFormItem>

			<ElFormItem label="城市" prop="city" required>
				<ElRadioGroup bind:value={formData.city}>
					<ElRadio label="beijing">北京</ElRadio>
					<ElRadio label="shanghai">上海</ElRadio>
					<ElRadio label="guangzhou">广州</ElRadio>
				</ElRadioGroup>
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
	.radio_container {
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

	// 按钮样式单选框组样式
	.radio_button_group {
		display: inline-flex;
		border: 1px solid #dcdfe6;
		border-radius: 4px;
		overflow: hidden;
		
		.radio_button {
			display: inline-flex;
			margin: 0;
			cursor: pointer;
			transition: all 0.2s;
			
			:global(.el_radio) {
				margin: 0;
				padding: 8px 16px;
				border-radius: 0;
				background-color: #fff;
				
				:global(.el_radio__input) {
					display: none;
				}
				
				:global(.el_radio__label) {
					margin: 0;
					color: #606266;
				}
			}
			
			&:hover {
				background-color: #f5f7fa;
			}
			
			&.active :global(.el_radio__label) {
				color: #409eff;
			}
			
			&:not(:last-child) {
				border-right: 1px solid #dcdfe6;
			}
		}
	}

	.radio_button_group_large {
		.radio_button :global(.el_radio) {
			padding: 10px 20px;
			font-size: 16px;
		}
	}

	// 调整 ElRadio 在按钮模式下的样式
	:global(.el_radio) {
		user-select: none;
	}
</style>