<script lang="ts">
	import DemoBlock from '$lib/component/DemoBlock.svelte';
	import ElForm from '$lib/element/ElForm.svelte';
	import ElFormItem from '$lib/element/ElFormItem.svelte';
	import ElInput from '$lib/element/ElInput.svelte';
	import ElSelect from '$lib/element/ElSelect.svelte';

	// ==================== 基础表单 ====================
	let baseForm = $state({
		name: '',
		region: '',
		desc: ''
	});

	let regionOptions = [
		{ value: 'shanghai', label: '上海' },
		{ value: 'beijing', label: '北京' },
		{ value: 'guangzhou', label: '广州' },
		{ value: 'shenzhen', label: '深圳' }
	];

	let baseRules = {
		name: [
			{ required: true, message: '请输入活动名称', trigger: 'blur' },
			{ min: 3, max: 20, message: '长度在 3 到 20 个字符', trigger: 'blur' }
		],
		region: [{ required: true, message: '请选择活动区域', trigger: 'change' }],
		desc: [{ required: true, message: '请填写活动形式', trigger: 'blur' }]
	};

	let baseFormRef: any;

	async function handleBaseSubmit() {
		const valid = await baseFormRef?.validate();
		if (valid) {
			console.log('基础表单提交成功', baseForm);
			alert('提交成功！');
		} else {
			console.log('验证失败');
		}
	}

	function handleBaseReset() {
        console.log('baseFormRef :>> ', baseFormRef);
		baseFormRef?.resetFields();
	}

	// ==================== 带初始值的表单（测试重置） ====================
	let initForm = $state({
		name: '夏日音乐节',
		region: 'shanghai',
		desc: '这是一个盛大的音乐节活动'
	});

	let initFormRef: any;

	function handleInitReset() {
		console.log('initFormRef :>> ', initFormRef);
		initFormRef?.resetFields();
	}

	// ==================== 可清空表单 ====================
	let clearableForm = $state({
		username: '',
		email: '',
		city: ''
	});

	let cityOptions = [
		{ value: 'beijing', label: '北京' },
		{ value: 'shanghai', label: '上海' },
		{ value: 'guangzhou', label: '广州' },
		{ value: 'shenzhen', label: '深圳' }
	];

	let clearableRules = {
		username: [{ required: true, message: '请输入用户名', trigger: 'blur' }],
		email: [
			{ required: true, message: '请输入邮箱', trigger: 'blur' },
			{ pattern: /^[^\s@]+@([^\s@]+\.)+[^\s@]+$/, message: '请输入正确的邮箱格式', trigger: 'blur' }
		],
		city: [{ required: true, message: '请选择城市', trigger: 'change' }]
	};

	let clearableFormRef: any;

	function handleClearableReset() {
		clearableFormRef?.resetFields();
	}

	// ==================== 可搜索表单 ====================
	let searchableForm = $state({
		product: '',
		category: ''
	});

	let productOptions = [
		{ value: '1', label: 'iPhone 15 Pro' },
		{ value: '2', label: 'MacBook Pro M3' },
		{ value: '3', label: 'AirPods Pro 2' },
		{ value: '4', label: 'iPad Air' },
		{ value: '5', label: 'Apple Watch Series 9' }
	];

	let categoryOptions = [
		{ value: 'phone', label: '手机' },
		{ value: 'computer', label: '电脑' },
		{ value: 'audio', label: '音频设备' },
		{ value: 'tablet', label: '平板电脑' },
		{ value: 'watch', label: '智能手表' }
	];

	let searchableRules = {
		product: [{ required: true, message: '请选择商品', trigger: 'change' }],
		category: [{ required: true, message: '请选择分类', trigger: 'change' }]
	};

	let searchableFormRef: any;

	function handleSearchableReset() {
		searchableFormRef?.resetFields();
	}

	// ==================== 行内表单 ====================
	let inlineForm = $state({
		keyword: '',
		status: ''
	});

	let statusOptions = [
		{ value: 'active', label: '进行中' },
		{ value: 'completed', label: '已完成' },
		{ value: 'cancelled', label: '已取消' }
	];

	let inlineFormRef: any;

	async function handleSearch() {
		console.log('搜索', inlineForm);
		alert(`搜索关键词：${inlineForm.keyword || '全部'}，状态：${inlineForm.status || '全部'}`);
	}

	function handleInlineReset() {
		inlineFormRef?.resetFields();
	}

	// ==================== 不同尺寸的表单 ====================
	let sizeLargeForm = $state({ name: '', email: '' });
	let sizeMediumForm = $state({ name: '', email: '' });
	let sizeSmallForm = $state({ name: '', email: '' });
	let sizeMiniForm = $state({ name: '', email: '' });

	let sizeRules = {
		name: [{ required: true, message: '请输入姓名', trigger: 'blur' }],
		email: [{ required: true, message: '请输入邮箱', trigger: 'blur' }]
	};

	// ==================== 自定义验证规则 ====================
	let customForm = $state({
		phone: '',
		password: '',
		confirmPassword: ''
	});

	function validatePhone(rule: any, value: string) {
		const phoneRegex = /^1[3-9]\d{9}$/;
		if (!phoneRegex.test(value)) {
			throw new Error('请输入正确的11位手机号码');
		}
	}

	function validateConfirmPassword(rule: any, value: string) {
		if (value !== customForm.password) {
			throw new Error('两次输入的密码不一致');
		}
	}

	let customRules = {
		phone: [
			{ required: true, message: '请输入手机号', trigger: 'blur' },
			{ validator: validatePhone, trigger: 'blur' }
		],
		password: [
			{ required: true, message: '请输入密码', trigger: 'blur' },
			{ min: 6, max: 20, message: '密码长度在 6 到 20 个字符', trigger: 'blur' }
		],
		confirmPassword: [
			{ required: true, message: '请再次输入密码', trigger: 'blur' },
			{ validator: validateConfirmPassword, trigger: 'blur' }
		]
	};

	let customFormRef: any;

	async function handleCustomSubmit() {
		const valid = await customFormRef?.validate();
		if (valid) {
			console.log('自定义表单提交成功', customForm);
			alert('验证成功！');
		}
	}

	function handleCustomReset() {
		customFormRef?.resetFields();
	}

	// ==================== 动态添加表单项 ====================
	let dynamicForm = $state({
		items: [{ name: '', value: '' }]
	});

	function addItem() {
		dynamicForm.items = [...dynamicForm.items, { name: '', value: '' }];
	}

	function removeItem(index: number) {
		dynamicForm.items = dynamicForm.items.filter((_, i) => i !== index);
	}

	// ==================== 不同标签位置 ====================
	let leftLabelForm = $state({ username: 'testuser', email: 'test@example.com' });
	let rightLabelForm = $state({ username: 'testuser', email: 'test@example.com' });
	let topLabelForm = $state({ username: 'testuser', email: 'test@example.com' });

	// ==================== 表单校验触发方式 ====================
	let triggerForm = $state({
		blurField: '',
		changeField: '',
		bothField: ''
	});

	let triggerRules = {
		blurField: [{ required: true, message: '失去焦点时验证', trigger: 'blur' }],
		changeField: [{ required: true, message: '值改变时验证', trigger: 'change' }],
		bothField: [
			{ required: true, message: '失去焦点和值改变时都验证', trigger: ['blur', 'change'] }
		]
	};
</script>

<div class="form_container">
	<!-- 基础表单 -->
	<DemoBlock title="基础表单" code={''}>
		<ElForm
			bind:this={baseFormRef}
			bind:model={baseForm}
			rules={baseRules}
			labelWidth="100px"
			labelPosition="right"
		>
			<ElFormItem label="活动名称" prop="name" required>
				<ElInput bind:value={baseForm.name} placeholder="请输入活动名称" clearable />
			</ElFormItem>

			<ElFormItem label="活动区域" prop="region" required>
				<ElSelect
					bind:value={baseForm.region}
					options={regionOptions}
					placeholder="请选择活动区域"
					clearable
				/>
			</ElFormItem>

			<ElFormItem label="活动形式" prop="desc" required>
				<ElInput type="textarea" rows={3} bind:value={baseForm.desc} placeholder="请输入活动形式" />
			</ElFormItem>

			<ElFormItem>
				<div style="display: flex; gap: 12px;">
					<button type="button" onclick={handleBaseSubmit}>提交</button>
					<button type="button" onclick={handleBaseReset}>重置</button>
				</div>
			</ElFormItem>
		</ElForm>

		<div class="form_data_preview">
			<p>表单数据：</p>
			<pre>{JSON.stringify(baseForm, null, 2)}</pre>
		</div>
	</DemoBlock>

	<!-- 带初始值的表单（测试重置功能） -->
	<DemoBlock title="带初始值的表单" code={''}>
		<ElForm bind:this={initFormRef} bind:model={initForm} labelWidth="100px" labelPosition="right">
			<ElFormItem label="活动名称" prop="name">
				<ElInput bind:value={initForm.name} placeholder="请输入活动名称" clearable />
			</ElFormItem>
			<ElFormItem label="活动区域" prop="region">
				<ElSelect
					bind:value={initForm.region}
					options={regionOptions}
					placeholder="请选择活动区域"
					clearable
				/>
			</ElFormItem>
			<ElFormItem label="活动形式" prop="desc">
				<ElInput type="textarea" rows={3} bind:value={initForm.desc} placeholder="请输入活动形式" />
			</ElFormItem>
			<ElFormItem>
				<button type="button" onclick={handleInitReset}>重置</button>
				<span class="tip_text">点击重置应恢复为初始值</span>
			</ElFormItem>
		</ElForm>
		<div class="form_data_preview">
			<p>表单数据：</p>
			<pre>{JSON.stringify(initForm, null, 2)}</pre>
		</div>
	</DemoBlock>

	<!-- 可清空表单 -->
	<DemoBlock title="可清空表单项" code={''}>
		<ElForm
			bind:this={clearableFormRef}
			bind:model={clearableForm}
			rules={clearableRules}
			labelWidth="80px"
			labelPosition="right"
		>
			<ElFormItem label="用户名" prop="username" required>
				<ElInput bind:value={clearableForm.username} placeholder="请输入用户名" clearable />
			</ElFormItem>

			<ElFormItem label="邮箱" prop="email" required>
				<ElInput bind:value={clearableForm.email} placeholder="请输入邮箱" clearable />
			</ElFormItem>

			<ElFormItem label="城市" prop="city" required>
				<ElSelect
					bind:value={clearableForm.city}
					options={cityOptions}
					placeholder="请选择城市"
					clearable
				/>
			</ElFormItem>

			<ElFormItem>
				<div style="display: flex; gap: 12px;">
					<button  type="button" onclick={() => clearableFormRef?.validate()}>验证</button>
					<button  type="button" onclick={handleClearableReset}>重置</button>
				</div>
			</ElFormItem>
		</ElForm>
	</DemoBlock>

	<!-- 可搜索表单 -->
	<DemoBlock title="可搜索下拉选择" code={''}>
		<ElForm
			bind:this={searchableFormRef}
			bind:model={searchableForm}
			rules={searchableRules}
			labelWidth="100px"
			labelPosition="right"
		>
			<ElFormItem label="商品分类" prop="category" required>
				<ElSelect
					bind:value={searchableForm.category}
					options={categoryOptions}
					placeholder="请选择分类"
					filterable
					clearable
				/>
			</ElFormItem>

			<ElFormItem label="商品名称" prop="product" required>
				<ElSelect
					bind:value={searchableForm.product}
					options={productOptions}
					placeholder="请选择商品"
					filterable
					clearable
				/>
			</ElFormItem>

			<ElFormItem>
				<div style="display: flex; gap: 12px;">
					<button type="button" onclick={() => searchableFormRef?.validate()}>提交</button>
					<button type="button" onclick={handleSearchableReset}>重置</button>
				</div>
			</ElFormItem>
		</ElForm>
	</DemoBlock>

	<!-- 行内表单 -->
	<DemoBlock title="行内表单（搜索表单）" code={''}>
		<ElForm
			bind:this={inlineFormRef}
			bind:model={inlineForm}
			inline
			labelWidth="50px"
			labelPosition="right"
		>
			<ElFormItem label="关键词">
				<ElInput bind:value={inlineForm.keyword} placeholder="请输入关键词" clearable />
			</ElFormItem>

			<ElFormItem label="状态">
				<ElSelect
					bind:value={inlineForm.status}
					options={statusOptions}
					placeholder="全部"
					clearable
				/>
			</ElFormItem>

			<ElFormItem>
				<div style="display: flex; gap: 8px;">
					<button type="button" onclick={handleSearch}>搜索</button>
					<button type="button" onclick={handleInlineReset}>重置</button>
				</div>
			</ElFormItem>
		</ElForm>
	</DemoBlock>

	<!-- 不同尺寸的表单 -->
	<DemoBlock title="表单尺寸" code={''}>
		<div style="display: flex; flex-direction: column; gap: 24px;">
			<div>
				<h4>Large 尺寸</h4>
				<ElForm
					bind:model={sizeLargeForm}
					rules={sizeRules}
					labelWidth="80px"
					size="large"
					labelPosition="right"
				>
					<ElFormItem label="姓名" prop="name">
						<ElInput bind:value={sizeLargeForm.name} placeholder="请输入姓名" clearable />
					</ElFormItem>
					<ElFormItem label="邮箱" prop="email">
						<ElInput bind:value={sizeLargeForm.email} placeholder="请输入邮箱" clearable />
					</ElFormItem>
				</ElForm>
			</div>

			<div>
				<h4>Medium 尺寸（默认）</h4>
				<ElForm
					bind:model={sizeMediumForm}
					rules={sizeRules}
					labelWidth="80px"
					size="medium"
					labelPosition="right"
				>
					<ElFormItem label="姓名" prop="name">
						<ElInput bind:value={sizeMediumForm.name} placeholder="请输入姓名" clearable />
					</ElFormItem>
					<ElFormItem label="邮箱" prop="email">
						<ElInput bind:value={sizeMediumForm.email} placeholder="请输入邮箱" clearable />
					</ElFormItem>
				</ElForm>
			</div>

			<div>
				<h4>Small 尺寸</h4>
				<ElForm
					bind:model={sizeSmallForm}
					rules={sizeRules}
					labelWidth="80px"
					size="small"
					labelPosition="right"
				>
					<ElFormItem label="姓名" prop="name">
						<ElInput bind:value={sizeSmallForm.name} placeholder="请输入姓名" clearable />
					</ElFormItem>
					<ElFormItem label="邮箱" prop="email">
						<ElInput bind:value={sizeSmallForm.email} placeholder="请输入邮箱" clearable />
					</ElFormItem>
				</ElForm>
			</div>

			<div>
				<h4>Mini 尺寸</h4>
				<ElForm
					bind:model={sizeMiniForm}
					rules={sizeRules}
					labelWidth="80px"
					size="mini"
					labelPosition="right"
				>
					<ElFormItem label="姓名" prop="name">
						<ElInput bind:value={sizeMiniForm.name} placeholder="请输入姓名" clearable />
					</ElFormItem>
					<ElFormItem label="邮箱" prop="email">
						<ElInput bind:value={sizeMiniForm.email} placeholder="请输入邮箱" clearable />
					</ElFormItem>
				</ElForm>
			</div>
		</div>
	</DemoBlock>

	<!-- 标签位置对比 -->
	<DemoBlock title="标签位置" code={''}>
		<div style="display: flex; flex-direction: column; gap: 32px;">
			<div>
				<h4>左对齐 (label-position="left")</h4>
				<ElForm bind:model={leftLabelForm} labelWidth="100px" labelPosition="left">
					<ElFormItem label="用户名">
						<ElInput bind:value={leftLabelForm.username} placeholder="请输入用户名" clearable />
					</ElFormItem>
					<ElFormItem label="邮箱">
						<ElInput bind:value={leftLabelForm.email} placeholder="请输入邮箱" clearable />
					</ElFormItem>
				</ElForm>
			</div>

			<div>
				<h4>右对齐 (label-position="right")</h4>
				<ElForm bind:model={rightLabelForm} labelWidth="100px" labelPosition="right">
					<ElFormItem label="用户名">
						<ElInput bind:value={rightLabelForm.username} placeholder="请输入用户名" clearable />
					</ElFormItem>
					<ElFormItem label="邮箱">
						<ElInput bind:value={rightLabelForm.email} placeholder="请输入邮箱" clearable />
					</ElFormItem>
				</ElForm>
			</div>

			<div>
				<h4>顶部对齐 (label-position="top")</h4>
				<ElForm bind:model={topLabelForm} labelWidth="100px" labelPosition="top">
					<ElFormItem label="用户名">
						<ElInput bind:value={topLabelForm.username} placeholder="请输入用户名" clearable />
					</ElFormItem>
					<ElFormItem label="邮箱">
						<ElInput bind:value={topLabelForm.email} placeholder="请输入邮箱" clearable />
					</ElFormItem>
				</ElForm>
			</div>
		</div>
	</DemoBlock>

	<!-- 自定义验证规则 -->
	<DemoBlock title="自定义验证规则" code={''}>
		<ElForm
			bind:this={customFormRef}
			bind:model={customForm}
			rules={customRules}
			labelWidth="100px"
			labelPosition="right"
		>
			<ElFormItem label="手机号" prop="phone" required>
				<ElInput bind:value={customForm.phone} placeholder="请输入11位手机号" clearable />
				<span class="tip_text">格式：1开头的11位数字</span>
			</ElFormItem>

			<ElFormItem label="密码" prop="password" required>
				<ElInput
					type="password"
					showPassword
					bind:value={customForm.password}
					placeholder="请输入密码"
				/>
				<span class="tip_text">长度6-20个字符</span>
			</ElFormItem>

			<ElFormItem label="确认密码" prop="confirmPassword" required>
				<ElInput
					type="password"
					showPassword
					bind:value={customForm.confirmPassword}
					placeholder="请再次输入密码"
				/>
			</ElFormItem>

			<ElFormItem>
				<div style="display: flex; gap: 12px;">
					<button type="button" onclick={handleCustomSubmit}>验证</button>
					<button type="button" onclick={handleCustomReset}>重置</button>
				</div>
			</ElFormItem>
		</ElForm>
	</DemoBlock>

	<!-- 校验触发方式 -->
	<DemoBlock title="校验触发方式" code={''}>
		<ElForm bind:model={triggerForm} rules={triggerRules} labelWidth="120px" labelPosition="right">
			<ElFormItem label="失去焦点验证" prop="blurField" required>
				<ElInput bind:value={triggerForm.blurField} placeholder="失去焦点时验证" clearable />
				<span class="tip_text">trigger: 'blur'</span>
			</ElFormItem>

			<ElFormItem label="值改变验证" prop="changeField" required>
				<ElSelect
					bind:value={triggerForm.changeField}
					options={statusOptions.slice(0, 3)}
					placeholder="请选择"
					clearable
				/>
				<span class="tip_text">trigger: 'change'</span>
			</ElFormItem>

			<ElFormItem label="两者都验证" prop="bothField" required>
				<ElInput
					bind:value={triggerForm.bothField}
					placeholder="失去焦点或值改变时验证"
					clearable
				/>
				<span class="tip_text">trigger: ['blur', 'change']</span>
			</ElFormItem>
		</ElForm>
	</DemoBlock>

	<!-- 动态表单项 -->
	<DemoBlock title="动态表单项" code={''}>
		<ElForm bind:model={dynamicForm} labelWidth="100px" labelPosition="right">
			{#each dynamicForm.items as item, index (index)}
				<ElFormItem label={index === 0 ? '配置项' : ''}>
					<div style="display: flex; gap: 8px; align-items: center; width: 100%;">
						<ElInput bind:value={item.name} placeholder="名称" style="flex: 1;" clearable />
						<ElInput bind:value={item.value} placeholder="值" style="flex: 1;" clearable />
						<button onclick={() => removeItem(index)}>删除</button>
					</div>
				</ElFormItem>
			{/each}
			<ElFormItem>
				<button onclick={addItem}>+ 添加配置项</button>
			</ElFormItem>
		</ElForm>
		<div class="form_data_preview">
			<p>配置数据：</p>
			<pre>{JSON.stringify(dynamicForm.items, null, 2)}</pre>
		</div>
	</DemoBlock>

	<!-- 禁用表单 -->
	<DemoBlock title="禁用整个表单" code={''}>
		<ElForm bind:model={baseForm} labelWidth="100px" disabled labelPosition="right">
			<ElFormItem label="活动名称">
				<ElInput value="禁用的输入框" placeholder="请输入" />
			</ElFormItem>
			<ElFormItem label="活动区域">
				<ElSelect value="shanghai" options={regionOptions} placeholder="请选择" />
			</ElFormItem>
			<ElFormItem label="活动形式">
				<ElInput type="textarea" rows={2} value="禁用的文本域" />
			</ElFormItem>
			<ElFormItem>
				<button disabled>提交</button>
				<button disabled style="margin-left: 8px;">重置</button>
			</ElFormItem>
		</ElForm>
	</DemoBlock>
</div>

<style lang="scss">
	.form_container {
		max-width: 900px;
		margin: 0 auto;
		display: flex;
		flex-direction: column;
		gap: 20px;
		padding: 20px;

		h4 {
			margin: 0 0 12px 0;
			color: #606266;
			font-size: 14px;
			font-weight: 500;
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

		.tip_text {
			margin-left: 8px;
			font-size: 12px;
			color: #909399;
		}
	}
</style>
