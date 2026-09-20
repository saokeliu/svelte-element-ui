<!-- 父组件 -->
<script lang="ts">
	import DemoBlock from '$lib/component/DemoBlock.svelte';
	import ElInput from '$lib/element/ElInput.svelte';

	let val1 = $state('');
	let val2 = $state('带清空默认值');
	let val3 = $state('');
	let val4 = $state('禁用状态');
	let input1 = $state('');
	let input2 = $state('');
	let input3 = $state('');
	let textarea = $state('');
	let textarea1 = $state('');
	let textarea2 = $state('');
	let textarea3 = $state('');
	let password = $state('');
	let text1 = $state('');
	let password2 = $state('');
	let text2 = $state('');
</script>

<div class="input_container">
	<DemoBlock title="基础输入框" code={''}>
		<ElInput bind:value={val1} placeholder="请输入内容" />
		<div style="margin-top: 8px; color: #666;">输入的内容：{val1}</div>
	</DemoBlock>

	<DemoBlock title="可清空输入框" code={''}>
		<ElInput bind:value={val2} placeholder="可清除内容" clearable />
		<div style="margin-top: 8px; color: #666;">输入的内容：{val2}</div>
	</DemoBlock>

	<DemoBlock title="密码框" code={''}>
		<ElInput bind:value={password} type="password" showPassword placeholder="请输入密码" />
		<div style="margin-top: 8px; color: #666;">密码：{password}</div>
	</DemoBlock>

	<DemoBlock title="三种尺寸" code={''}>
		<div style="display:flex;gap:12px;flex-wrap:wrap;">
			<ElInput bind:value={val3} size="large" placeholder="large大尺寸" />
			<ElInput bind:value={val3} size="medium" placeholder="medium默认" />
			<ElInput bind:value={val3} size="small" placeholder="small小尺寸" />
			<ElInput bind:value={val3} size="mini" placeholder="mini迷你尺寸" />
		</div>
		<div style="margin-top: 8px; color: #666;">输入的内容：{val3}</div>
	</DemoBlock>

	<DemoBlock title="禁用状态" code={''}>
		<ElInput bind:value={val4} disabled placeholder="禁止输入" />
	</DemoBlock>

	<DemoBlock title="前缀图标" code={''}>
		<ElInput prefixIcon="el-icon-search" placeholder="搜索内容" bind:value={input2} clearable />
		<div style="margin-top: 8px; color: #666;">搜索内容：{input2}</div>
	</DemoBlock>

	<!-- ==================== 后缀图标 ==================== -->
	<DemoBlock title="后缀图标" code={''}>
		<ElInput suffixIcon="el-icon-date" placeholder="请选择日期" bind:value={input3} />
		<div style="margin-top: 8px; color: #666;">日期：{input3}</div>
	</DemoBlock>

	<!-- ==================== 图标 + 清空组合 ==================== -->
	<DemoBlock title="图标 + 清空组合" code={''}>
		<div style="display:flex; flex-direction:column; gap:12px;">
			<ElInput
				prefixIcon="el-icon-search"
				suffixIcon="el-icon-edit"
				placeholder="搜索并编辑"
				clearable
				bind:value={input1}
			/>
			<ElInput
				type="password"
				showPassword
				prefixIcon="el-icon-lock"
				placeholder="请输入密码"
				bind:value={password}
			/>
		</div>
	</DemoBlock>

	<DemoBlock title="基础文本域" code={''}>
		<ElInput type="textarea" rows={2} bind:value={textarea1} placeholder="请输入内容" />
		<div style="margin-top: 8px; color: #666;">输入的内容：{textarea1}</div>
	</DemoBlock>

	<DemoBlock title="不同行数" code={''}>
		<ElInput type="textarea" rows={4} bind:value={textarea2} placeholder="4行文本域" />
	</DemoBlock>
	<DemoBlock title="基础自适应：最小高度为 2 行" code={''}>
		<ElInput type="textarea" autosize placeholder="请输入内容" bind:value={textarea1} />
	</DemoBlock>
	<DemoBlock title="自定义最小2行，最大4行" code={''}>
		<ElInput
			type="textarea"
			autosize={{ minRows: 2, maxRows: 4 }}
			placeholder="请输入内容"
			bind:value={textarea2}
		/>
	</DemoBlock>
	<DemoBlock title="指定最小3行，最大6行" code={''}>
		<ElInput
			type="textarea"
			autosize={{ minRows: 3, maxRows: 6 }}
			placeholder="输入多行文本，高度会自动变化"
			bind:value={textarea3}
		/>
	</DemoBlock>

	<DemoBlock title="文本域尺寸" code={''}>
		<div style="display:flex; flex-direction:column; gap:12px;">
			<ElInput
				type="textarea"
				size="large"
				rows={2}
				bind:value={textarea3}
				placeholder="large大尺寸"
			/>
			<ElInput
				type="textarea"
				size="medium"
				rows={2}
				bind:value={textarea3}
				placeholder="medium默认"
			/>
			<ElInput
				type="textarea"
				size="small"
				rows={2}
				bind:value={textarea3}
				placeholder="small小尺寸"
			/>
			<ElInput
				type="textarea"
				size="mini"
				rows={2}
				bind:value={textarea3}
				placeholder="mini迷你尺寸"
			/>
		</div>
	</DemoBlock>

	<DemoBlock title="禁用状态" code={''}>
		<ElInput type="textarea" rows={2} value="禁用的文本域" disabled placeholder="禁止输入" />
	</DemoBlock>

	<DemoBlock title="只读状态" code={''}>
		<ElInput type="textarea" rows={2} value="只读的文本域内容" readonly placeholder="只读状态" />
	</DemoBlock>

	<DemoBlock title="输入框字数统计" code={''}>
		<ElInput type="text" placeholder="请输入内容" bind:value={text1} maxlength={10} showWordLimit />
	</DemoBlock>
	<DemoBlock title="文本域字数统计 " code={''}>
		<ElInput
			type="textarea"
			placeholder="请输入内容"
			bind:value={textarea}
			maxlength={30}
			showWordLimit
		/>
	</DemoBlock>
	<DemoBlock title="组合使用：可清空 + 字数统计" code={''}>
		<ElInput
			type="text"
			placeholder="可清空并限制长度"
			bind:value={text2}
			maxlength={20}
			showWordLimit
			clearable
		/>
	</DemoBlock>
	<DemoBlock title="密码框 + 字数统计" code={''}>
		<ElInput
			type="password"
			placeholder="请输入密码"
			bind:value={password2}
			maxlength={16}
			showWordLimit
			showPassword
		/>
	</DemoBlock>
</div>

<style lang="scss" type="text/scss">
	.input_container {
		max-width: 800px;
		margin: 0 auto;
		display: flex;
		flex-direction: column;
		gap: 16px;
		padding: 20px;
	}
</style>
