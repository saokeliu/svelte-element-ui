<script lang="ts">
	import DemoBlock from '$lib/component/DemoBlock.svelte';
	import ElSwitch from '$lib/element/ElSwitch.svelte';
	import ElForm from '$lib/element/ElForm.svelte';
	import ElFormItem from '$lib/element/ElFormItem.svelte';

	// ==================== 基础开关 ====================
	let switchValue = $state(false);
	let switchDisabled = $state(false);
	let currentSize: 'large' | 'medium' | 'small' | 'mini' = $state('medium');

	// ==================== 带文字的开关 ====================
	let switchTextValue = $state(true);
	let switchTextDisabled = $state(false);

	// ==================== 自定义颜色的开关 ====================
	let switchColorValue = $state(false);
	let switchColorActive = $state('#13ce66');
	let switchColorInactive = '#ff4949';

	// ==================== 自定义值的开关 ====================
	let switchCustomValue = $state('on');
	let switchCustomDisabled = $state(false);

	// ==================== 不同尺寸对比 ====================
	let sizeCompareValue = $state(false);

	// ==================== 表单中的开关 ====================
	let formData = $state({
		enabled: true,
		notify: false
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

<div class="switch_container">
	<!-- 基础开关 -->
	<DemoBlock title="基础开关" code={''}>
		<div style="display: flex; flex-direction: column; gap: 16px;">
			<div>
				<p style="margin-bottom: 8px; color: #606266;">默认状态：</p>
				<ElSwitch bind:value={switchValue} />
				<p style="margin-top: 8px; color: #909399; font-size: 12px;">当前状态：{switchValue ? '开' : '关'}</p>
			</div>

			<div>
				<p style="margin-bottom: 8px; color: #606266;">禁用状态：</p>
				<ElSwitch value={true} disabled style="margin-right: 16px;" />
				<ElSwitch value={false} disabled />
				<p style="margin-top: 8px; color: #909399; font-size: 12px;">禁用状态的开关不可交互</p>
			</div>

			<div>
				<p style="margin-bottom: 8px; color: #606266;">不同尺寸：</p>
				<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap;">
					<div>
						<ElSwitch size="large" bind:value={currentSize} label="large" />
						<span style="margin-left: 8px;">大尺寸 (large)</span>
					</div>
					<div>
						<ElSwitch size="medium" bind:value={currentSize} label="medium" />
						<span style="margin-left: 8px;">中尺寸 (medium)</span>
					</div>
					<div>
						<ElSwitch size="small" bind:value={currentSize} label="small" />
						<span style="margin-left: 8px;">小尺寸 (small)</span>
					</div>
					<div>
						<ElSwitch size="mini" bind:value={currentSize} label="mini" />
						<span style="margin-left: 8px;">迷你尺寸 (mini)</span>
					</div>
				</div>
				<p style="margin-top: 8px; color: #909399; font-size: 12px;">当前选中尺寸：{currentSize}</p>
			</div>

			<div>
				<p style="margin-bottom: 8px; color: #606266;">动态控制禁用：</p>
				<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap;">
					<ElSwitch bind:value={switchDisabled} disabled={switchDisabled} />
					<button type="button" onclick={() => switchDisabled = !switchDisabled}>
						{switchDisabled ? '启用' : '禁用'}开关
					</button>
				</div>
			</div>
		</div>
	</DemoBlock>

	<!-- 带文字的开关 -->
	<DemoBlock title="带文字的开关" code={''}>
		<div style="display: flex; flex-direction: column; gap: 16px;">
			<div>
				<p style="margin-bottom: 8px; color: #606266;">基础文字：</p>
				<ElSwitch 
					bind:value={switchTextValue} 
					activeText="开" 
					inactiveText="关" 
				/>
				<p style="margin-top: 8px; color: #909399; font-size: 12px;">当前状态：{switchTextValue ? '开' : '关'}</p>
			</div>

			<div>
				<p style="margin-bottom: 8px; color: #606266;">自定义文字：</p>
				<ElSwitch 
					bind:value={switchTextValue} 
					activeText="启用" 
					inactiveText="禁用" 
				/>
				<p style="margin-top: 8px; color: #909399; font-size: 12px;">当前状态：{switchTextValue ? '启用' : '禁用'}</p>
			</div>

			<div>
				<p style="margin-bottom: 8px; color: #606266;">禁用状态的带文字开关：</p>
				<ElSwitch 
					value={true} 
					disabled 
					activeText="开" 
					inactiveText="关" 
					style="margin-right: 16px;"
				/>
				<ElSwitch 
					value={false} 
					disabled 
					activeText="开" 
					inactiveText="关" 
				/>
			</div>
		</div>
	</DemoBlock>

	<!-- 自定义颜色的开关 -->
	<DemoBlock title="自定义颜色" code={''}>
		<div style="display: flex; flex-direction: column; gap: 16px;">
			<div>
				<p style="margin-bottom: 8px; color: #606266;">自定义颜色：</p>
				<ElSwitch 
					bind:value={switchColorValue} 
					activeColor="#13ce66" 
					inactiveColor="#ff4949" 
					activeText="绿" 
					inactiveText="红" 
				/>
				<p style="margin-top: 8px; color: #909399; font-size: 12px;">
					开启时绿色，关闭时红色
				</p>
			</div>

			<div>
				<p style="margin-bottom: 8px; color: #606266;">动态切换颜色：</p>
				<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap;">
					<ElSwitch 
						bind:value={switchColorValue} 
						activeColor={switchColorActive} 
						inactiveColor={switchColorInactive}
					/>
					<div style="display: flex; gap: 8px;">
						<button type="button" onclick={() => switchColorActive = '#13ce66'}>绿色</button>
						<button type="button" onclick={() => switchColorActive = '#409eff'}>蓝色</button>
						<button type="button" onclick={() => switchColorActive = '#e6a23c'}>橙色</button>
					</div>
				</div>
				<p style="margin-top: 8px; color: #909399; font-size: 12px;">
					当前开启颜色：{switchColorActive}
				</p>
			</div>
		</div>
	</DemoBlock>

	<!-- 自定义值的开关 -->
	<DemoBlock title="自定义值" code={''}>
		<div style="display: flex; flex-direction: column; gap: 16px;">
			<div>
				<p style="margin-bottom: 8px; color: #606266;">自定义开关值：</p>
				<ElSwitch 
					bind:value={switchCustomValue} 
					activeValue="on" 
					inactiveValue="off"
					activeText="开启" 
					inactiveText="关闭" 
				/>
				<p style="margin-top: 8px; color: #909399; font-size: 12px;">当前值：{switchCustomValue}</p>
			</div>

			<div>
				<p style="margin-bottom: 8px; color: #606266;">数字类型值：</p>
				<ElSwitch 
					bind:value={switchCustomValue} 
					activeValue={1} 
					inactiveValue={0}
					activeText="启用" 
					inactiveText="禁用" 
				/>
				<p style="margin-top: 8px; color: #909399; font-size: 12px;">当前值：{switchCustomValue}</p>
			</div>

			<div>
				<p style="margin-bottom: 8px; color: #606266;">禁用状态：</p>
				<ElSwitch 
					value="on" 
					disabled 
					activeValue="on" 
					inactiveValue="off"
					activeText="开启" 
					inactiveText="关闭" 
				/>
			</div>
		</div>
	</DemoBlock>

	<!-- 不同尺寸对比 -->
	<DemoBlock title="尺寸对比" code={''}>
		<div style="display: flex; flex-direction: column; gap: 16px;">
			<div style="display: flex; gap: 24px; align-items: center; flex-wrap: wrap;">
				<div>
					<p style="margin-bottom: 8px;">Large</p>
					<ElSwitch size="large" bind:value={sizeCompareValue} />
				</div>
				<div>
					<p style="margin-bottom: 8px;">Medium (默认)</p>
					<ElSwitch size="medium" bind:value={sizeCompareValue} />
				</div>
				<div>
					<p style="margin-bottom: 8px;">Small</p>
					<ElSwitch size="small" bind:value={sizeCompareValue} />
				</div>
				<div>
					<p style="margin-bottom: 8px;">Mini</p>
					<ElSwitch size="mini" bind:value={sizeCompareValue} />
				</div>
			</div>
			<div style="display: flex; gap: 24px; align-items: center; flex-wrap: wrap; margin-top: 16px;">
				<div>
					<p style="margin-bottom: 8px;">Large + 文字</p>
					<ElSwitch size="large" activeText="开启" inactiveText="关闭" bind:value={sizeCompareValue} />
				</div>
				<div>
					<p style="margin-bottom: 8px;">Small + 文字</p>
					<ElSwitch size="small" activeText="开启" inactiveText="关闭" bind:value={sizeCompareValue} />
				</div>
			</div>
		</div>
	</DemoBlock>

	<!-- 表单中的开关 -->
	<DemoBlock title="表单中的开关" code={''}>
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
			<ElFormItem label="启用状态" prop="enabled" required>
				<ElSwitch bind:value={formData.enabled} activeText="启用" inactiveText="禁用" />
			</ElFormItem>

			<ElFormItem label="消息通知" prop="notify">
				<ElSwitch bind:value={formData.notify} activeText="开" inactiveText="关" />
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
	.switch_container {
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