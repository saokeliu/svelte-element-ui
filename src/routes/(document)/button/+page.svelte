<script lang="ts">
	import DemoBlock from '$lib/component/DemoBlock.svelte';
	import ElButton from '$lib/element/ElButton.svelte';
	import ElForm from '$lib/element/ElForm.svelte';
	import ElFormItem from '$lib/element/ElFormItem.svelte';

	// ==================== 基础按钮 ====================
	let loadingValue = $state(false);
	let disabledValue = $state(false);
	let currentSize: 'large' | 'medium' | 'small' | 'mini' = $state('medium');

	// ==================== 自定义颜色 ====================
	let customColor = $state('#409eff');
	let customBgColor = $state('#67c23a');
	let customBorderColor = $state('#e6a23c');
	let customTextColor = $state('#f56c6c');

	// ==================== 图标示例 ====================
	let iconLoading = $state(false);

	function handleClick() {
		console.log('按钮被点击了');
		alert('按钮被点击了！');
	}

	function handleLoadingClick() {
		loadingValue = true;
		setTimeout(() => {
			loadingValue = false;
			alert('加载完成！');
		}, 2000);
	}

	function handleIconLoadingClick() {
		iconLoading = true;
		setTimeout(() => {
			iconLoading = false;
			alert('操作完成！');
		}, 2000);
	}
</script>

<div class="button_container">
	<!-- 基础用法 -->
	<DemoBlock title="基础用法" code={''}>
		<div style="display: flex; gap: 12px; flex-wrap: wrap;">
			<ElButton>默认按钮</ElButton>
			<ElButton type="primary">主要按钮</ElButton>
			<ElButton type="success">成功按钮</ElButton>
			<ElButton type="info">信息按钮</ElButton>
			<ElButton type="warning">警告按钮</ElButton>
			<ElButton type="danger">危险按钮</ElButton>
		</div>
	</DemoBlock>

	<!-- 朴素按钮 -->
	<DemoBlock title="朴素按钮" code={''}>
		<div style="display: flex; gap: 12px; flex-wrap: wrap;">
			<ElButton plain>朴素按钮</ElButton>
			<ElButton type="primary" plain>主要按钮</ElButton>
			<ElButton type="success" plain>成功按钮</ElButton>
			<ElButton type="info" plain>信息按钮</ElButton>
			<ElButton type="warning" plain>警告按钮</ElButton>
			<ElButton type="danger" plain>危险按钮</ElButton>
		</div>
	</DemoBlock>

	<!-- 圆角按钮 -->
	<DemoBlock title="圆角按钮" code={''}>
		<div style="display: flex; gap: 12px; flex-wrap: wrap;">
			<ElButton round>圆角按钮</ElButton>
			<ElButton type="primary" round>主要按钮</ElButton>
			<ElButton type="success" round>成功按钮</ElButton>
			<ElButton type="info" round>信息按钮</ElButton>
			<ElButton type="warning" round>警告按钮</ElButton>
			<ElButton type="danger" round>危险按钮</ElButton>
		</div>
	</DemoBlock>

	<!-- 圆形按钮 -->
	<DemoBlock title="圆形按钮" code={''}>
		<div style="display: flex; gap: 12px; flex-wrap: wrap; align-items: center;">
			<ElButton circle>👍</ElButton>
			<ElButton type="primary" circle>✓</ElButton>
			<ElButton type="success" circle>✓</ElButton>
			<ElButton type="info" circle>i</ElButton>
			<ElButton type="warning" circle>!</ElButton>
			<ElButton type="danger" circle>✗</ElButton>
		</div>
	</DemoBlock>

	<!-- 带图标按钮 -->
	<DemoBlock title="带图标按钮" code={''}>
		<div style="display: flex; flex-direction: column; gap: 16px;">
			<div style="display: flex; gap: 12px; flex-wrap: wrap;">
				<ElButton icon="el-icon-search">搜索</ElButton>
				<ElButton type="primary" icon="el-icon-edit">编辑</ElButton>
				<ElButton type="success" icon="el-icon-check">保存</ElButton>
				<ElButton type="warning" icon="el-icon-warning">警告</ElButton>
				<ElButton type="danger" icon="el-icon-delete">删除</ElButton>
				<ElButton type="info" icon="el-icon-message">消息</ElButton>
			</div>
			<div style="display: flex; gap: 12px; flex-wrap: wrap;">
				<ElButton icon="el-icon-search" circle />
				<ElButton type="primary" icon="el-icon-edit" circle />
				<ElButton type="success" icon="el-icon-check" circle />
				<ElButton type="warning" icon="el-icon-warning" circle />
				<ElButton type="danger" icon="el-icon-delete" circle />
				<ElButton type="info" icon="el-icon-more" circle />
			</div>
			<div style="display: flex; gap: 12px; flex-wrap: wrap;">
				<ElButton icon="el-icon-arrow-left">上一页</ElButton>
				<ElButton>下一页<i class="el-icon-arrow-right el-icon--right"></i></ElButton>
			</div>
		</div>
	</DemoBlock>

	<!-- 加载状态 -->
	<DemoBlock title="加载状态" code={''}>
		<div style="display: flex; gap: 12px; flex-wrap: wrap; align-items: center;">
			<ElButton loading>加载中</ElButton>
			<ElButton type="primary" loading>加载中</ElButton>
			<ElButton type="success" loading>加载中</ElButton>
			<ElButton type="warning" loading>加载中</ElButton>
			<ElButton type="danger" loading>加载中</ElButton>
		</div>
		<div style="display: flex; gap: 12px; flex-wrap: wrap; margin-top: 12px;">
			<ElButton icon="el-icon-search" loading={iconLoading} onclick={handleIconLoadingClick}>
				点击加载
			</ElButton>
			<ElButton type="primary" loading={loadingValue} onclick={handleLoadingClick}>
				{loadingValue ? '加载中...' : '点击加载'}
			</ElButton>
		</div>
	</DemoBlock>

	<!-- 禁用状态 -->
	<DemoBlock title="禁用状态" code={''}>
		<div style="display: flex; gap: 12px; flex-wrap: wrap;">
			<ElButton disabled>禁用按钮</ElButton>
			<ElButton type="primary" disabled>主要按钮</ElButton>
			<ElButton type="success" disabled>成功按钮</ElButton>
			<ElButton type="info" disabled>信息按钮</ElButton>
			<ElButton type="warning" disabled>警告按钮</ElButton>
			<ElButton type="danger" disabled>危险按钮</ElButton>
		</div>
		<div style="display: flex; gap: 12px; flex-wrap: wrap; margin-top: 12px;">
			<ElButton plain disabled>朴素禁用</ElButton>
			<ElButton type="primary" plain disabled>朴素主要禁用</ElButton>
			<ElButton round disabled>圆角禁用</ElButton>
			<ElButton type="success" round disabled>圆角成功禁用</ElButton>
		</div>
	</DemoBlock>

	<!-- 文本按钮 -->
	<DemoBlock title="文本按钮" code={''}>
		<div style="display: flex; gap: 12px; flex-wrap: wrap; align-items: center;">
			<ElButton type="text">文本按钮</ElButton>
			<ElButton type="text" disabled>禁用文本按钮</ElButton>
			<ElButton type="text" icon="el-icon-edit">编辑</ElButton>
			<ElButton type="text" icon="el-icon-delete" danger>删除</ElButton>
		</div>
	</DemoBlock>

	<!-- 不同尺寸 -->
	<DemoBlock title="不同尺寸" code={''}>
		<div style="display: flex; flex-direction: column; gap: 16px;">
			<div style="display: flex; gap: 12px; flex-wrap: wrap; align-items: center;">
				<ElButton size="large">大尺寸</ElButton>
				<ElButton size="medium">中尺寸</ElButton>
				<ElButton size="small">小尺寸</ElButton>
				<ElButton size="mini">迷你尺寸</ElButton>
			</div>
			<div style="display: flex; gap: 12px; flex-wrap: wrap; align-items: center;">
				<ElButton type="primary" size="large">主要按钮大</ElButton>
				<ElButton type="primary" size="medium">主要按钮中</ElButton>
				<ElButton type="primary" size="small">主要按钮小</ElButton>
				<ElButton type="primary" size="mini">主要按钮迷你</ElButton>
			</div>
			<div style="display: flex; gap: 12px; flex-wrap: wrap; align-items: center;">
				<ElButton circle size="large">L</ElButton>
				<ElButton circle size="medium">M</ElButton>
				<ElButton circle size="small">S</ElButton>
				<ElButton circle size="mini">X</ElButton>
			</div>
			<div style="display: flex; gap: 12px; flex-wrap: wrap; align-items: center;">
				<ElButton size="large" icon="el-icon-search">搜索</ElButton>
				<ElButton size="small" icon="el-icon-edit">编辑</ElButton>
				<ElButton size="mini" icon="el-icon-delete">删除</ElButton>
			</div>
		</div>
	</DemoBlock>

	<!-- 自定义颜色 -->
	<DemoBlock title="自定义颜色" code={''}>
		<div style="display: flex; flex-direction: column; gap: 16px;">
			<div style="display: flex; gap: 12px; flex-wrap: wrap;">
				<ElButton color="#ff6699" borderColor="#ff6699">粉色边框按钮</ElButton>
				<ElButton bgColor="#67c23a" borderColor="#67c23a" color="#fff">绿色背景按钮</ElButton>
				<ElButton color="#fff" bgColor="#e6a23c" borderColor="#e6a23c">橙色按钮</ElButton>
				<ElButton plain color="#f56c6c" borderColor="#f56c6c">红色朴素按钮</ElButton>
			</div>
			<div style="display: flex; gap: 12px; flex-wrap: wrap; align-items: center;">
				<ElButton color={customColor} borderColor={customColor}>动态颜色按钮</ElButton>
				<input type="color" bind:value={customColor} />
				<span>当前颜色: {customColor}</span>
			</div>
			<div style="display: flex; gap: 12px; flex-wrap: wrap; align-items: center;">
				<ElButton bgColor={customBgColor} borderColor={customBgColor} color="#fff">动态背景按钮</ElButton>
				<input type="color" bind:value={customBgColor} />
			</div>
			<div style="display: flex; gap: 12px; flex-wrap: wrap; align-items: center;">
				<ElButton plain color={customTextColor} borderColor={customTextColor}>动态文字颜色</ElButton>
				<input type="color" bind:value={customTextColor} />
			</div>
			<div style="display: flex; gap: 12px; flex-wrap: wrap;">
				<ElButton circle color="#fff" bgColor="#409eff" borderColor="#409eff">✓</ElButton>
				<ElButton circle color="#fff" bgColor="#67c23a" borderColor="#67c23a">✓</ElButton>
				<ElButton circle color="#fff" bgColor="#e6a23c" borderColor="#e6a23c">!</ElButton>
				<ElButton circle color="#fff" bgColor="#f56c6c" borderColor="#f56c6c">✗</ElButton>
				<ElButton circle color="#fff" bgColor="#909399" borderColor="#909399">i</ElButton>
			</div>
		</div>
	</DemoBlock>

	<!-- 按钮组 -->
	<DemoBlock title="按钮组" code={''}>
		<div style="display: flex; flex-direction: column; gap: 16px;">
			<div style="display: flex; gap: 0;">
				<ElButton type="primary" round style="border-radius: 20px 0 0 20px;">上一页</ElButton>
				<ElButton type="primary" round style="border-radius: 0 20px 20px 0;">下一页</ElButton>
			</div>
			<div style="display: flex; gap: 0;">
				<ElButton type="primary">确认</ElButton>
				<ElButton>取消</ElButton>
			</div>
			<div style="display: flex; gap: 0;">
				<ElButton type="primary" icon="el-icon-arrow-left">上一页</ElButton>
				<ElButton>下一页<i class="el-icon-arrow-right el-icon--right"></i></ElButton>
			</div>
		</div>
	</DemoBlock>

	<!-- 点击事件 -->
	<DemoBlock title="点击事件" code={''}>
		<div style="display: flex; gap: 12px; flex-wrap: wrap;">
			<ElButton type="primary" onclick={handleClick}>点击弹出提示</ElButton>
			<ElButton type="success" onclick={() => alert('操作成功！')}>成功提示</ElButton>
			<ElButton type="warning" onclick={() => alert('请注意！')}>警告提示</ElButton>
			<ElButton type="danger" onclick={() => { if (confirm('确定删除吗？')) alert('已删除'); }}>确认删除</ElButton>
			<ElButton type="info" onclick={() => console.log('按钮被点击')}>控制台输出</ElButton>
		</div>
	</DemoBlock>

	<!-- 动态控制禁用 -->
	<DemoBlock title="动态控制禁用" code={''}>
		<div style="display: flex; flex-direction: column; gap: 16px;">
			<div style="display: flex; gap: 12px; flex-wrap: wrap; align-items: center;">
				<ElButton type="primary" disabled={disabledValue}>动态禁用按钮</ElButton>
				<ElButton type="success" disabled={disabledValue}>动态禁用成功按钮</ElButton>
				<ElButton type="danger" disabled={disabledValue}>动态禁用危险按钮</ElButton>
				<ElButton onclick={() => disabledValue = !disabledValue}>
					{disabledValue ? '启用' : '禁用'}所有按钮
				</ElButton>
			</div>
			<p style="color: #909399; font-size: 12px;">当前状态：{disabledValue ? '已禁用' : '已启用'}</p>
		</div>
	</DemoBlock>

	<!-- 表单中的按钮 -->
	<DemoBlock title="表单中的按钮" code={''}>
		<div style="display: flex; flex-direction: column; gap: 16px;">
			<div style="display: flex; gap: 12px; flex-wrap: wrap; align-items: center;">
				<label><input type="radio" bind:group={currentSize} value="large" /> large</label>
				<label><input type="radio" bind:group={currentSize} value="medium" /> medium</label>
				<label><input type="radio" bind:group={currentSize} value="small" /> small</label>
				<label><input type="radio" bind:group={currentSize} value="mini" /> mini</label>
			</div>
			<ElForm size={currentSize}>
				<ElFormItem>
					<div style="display: flex; gap: 12px;">
						<ElButton type="primary" nativeType="submit">提交表单</ElButton>
						<ElButton nativeType="reset">重置表单</ElButton>
						<ElButton type="default">取消</ElButton>
					</div>
				</ElFormItem>
			</ElForm>
			<p style="color: #909399; font-size: 12px;">当前表单尺寸：{currentSize}</p>
		</div>
	</DemoBlock>

	<!-- 完整示例 - 按钮工具栏 -->
	<DemoBlock title="按钮工具栏" code={''}>
		<div style="display: flex; flex-wrap: wrap; gap: 8px; padding: 12px; background: #f5f7fa; border-radius: 8px;">
			<ElButton size="small" icon="el-icon-refresh-left">刷新</ElButton>
			<ElButton size="small" type="primary" icon="el-icon-plus">新增</ElButton>
			<ElButton size="small" type="success" icon="el-icon-check">保存</ElButton>
			<ElButton size="small" type="warning" icon="el-icon-edit">编辑</ElButton>
			<ElButton size="small" type="danger" icon="el-icon-delete">删除</ElButton>
			<ElButton size="small" type="info" icon="el-icon-search">查询</ElButton>
			<ElButton size="small" icon="el-icon-download">导出</ElButton>
			<ElButton size="small" icon="el-icon-printer">打印</ElButton>
		</div>
	</DemoBlock>
</div>

<style lang="scss">
	.button_container {
		max-width: 1000px;
		margin: 0 auto;
		display: flex;
		flex-direction: column;
		gap: 20px;
		padding: 20px;
	}

	// Element UI 图标样式（如果图标库没有的话）
	[class*=" el-icon-"], 
	[class^=el-icon-] {
		font-family: element-icons !important;
		speak: none;
		font-style: normal;
		font-weight: 400;
		font-variant: normal;
		text-transform: none;
		line-height: 1;
		vertical-align: baseline;
		display: inline-block;
		-webkit-font-smoothing: antialiased;
		-moz-osx-font-smoothing: grayscale;
	}

	.el-icon-search:before { content: "\e778"; }
	.el-icon-edit:before { content: "\e78c"; }
	.el-icon-check:before { content: "\e605"; }
	.el-icon-warning:before { content: "\e622"; }
	.el-icon-delete:before { content: "\e6e0"; }
	.el-icon-message:before { content: "\e6f3"; }
	.el-icon-more:before { content: "\e6cf"; }
	.el-icon-arrow-left:before { content: "\e6d8"; }
	.el-icon-arrow-right:before { content: "\e6d9"; }
	.el-icon-refresh-left:before { content: "\e6b2"; }
	.el-icon-plus:before { content: "\e6d2"; }
	.el-icon-download:before { content: "\e6bd"; }
	.el-icon-printer:before { content: "\e6f2"; }
	
	.el-icon--right {
		margin-left: 5px;
	}
</style>