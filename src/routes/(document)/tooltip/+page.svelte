<script lang="ts">
	import DemoBlock from '$lib/component/DemoBlock.svelte';
	import ElTooltip from '$lib/element/ElTooltip.svelte';
	import ElButton from '$lib/element/ElButton.svelte';

	// ==================== 基础示例 ====================
	let tooltipContent = '这是一个提示信息';
	let tooltipDisabled = false;
	let currentPlacement: 'top' | 'bottom' | 'left' | 'right' = 'top';
	let currentEffect: 'dark' | 'light' = 'dark';
	let manualVisible = false;
	let openDelayValue = 500;
	let closeDelayValue = 500;
	let hideAfterValue = 2000;
</script>

<div class="tooltip_container">
	<!-- 基础用法 -->
	<DemoBlock title="基础用法" code={''}>
		<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap;">
			<ElTooltip content="这是提示文字">
				<ElButton>默认提示（上方）</ElButton>
			</ElTooltip>
			
			<ElTooltip content="鼠标悬停显示" placement="bottom">
				<ElButton>下方提示</ElButton>
			</ElTooltip>
			
			<ElTooltip content="左边提示" placement="left">
				<ElButton>左边提示</ElButton>
			</ElTooltip>
			
			<ElTooltip content="右边提示" placement="right">
				<ElButton>右边提示</ElButton>
			</ElTooltip>
		</div>
	</DemoBlock>

	<!-- 12个不同位置 -->
	<DemoBlock title="12个不同位置" code={''}>
		<div style="display: flex; flex-direction: column; gap: 20px;">
			<div style="display: flex; gap: 16px; flex-wrap: wrap; justify-content: center;">
				<ElTooltip content="上-左" placement="top-start">
					<ElButton size="small">上-左</ElButton>
				</ElTooltip>
				<ElTooltip content="上-中" placement="top">
					<ElButton size="small">上-中</ElButton>
				</ElTooltip>
				<ElTooltip content="上-右" placement="top-end">
					<ElButton size="small">上-右</ElButton>
				</ElTooltip>
			</div>
			<div style="display: flex; gap: 16px; flex-wrap: wrap; justify-content: center;">
				<ElTooltip content="左-上" placement="left-start">
					<ElButton size="small">左-上</ElButton>
				</ElTooltip>
				<ElTooltip content="左-中" placement="left">
					<ElButton size="small">左-中</ElButton>
				</ElTooltip>
				<ElTooltip content="左-下" placement="left-end">
					<ElButton size="small">左-下</ElButton>
				</ElTooltip>
				<ElTooltip content="右-上" placement="right-start">
					<ElButton size="small">右-上</ElButton>
				</ElTooltip>
				<ElTooltip content="右-中" placement="right">
					<ElButton size="small">右-中</ElButton>
				</ElTooltip>
				<ElTooltip content="右-下" placement="right-end">
					<ElButton size="small">右-下</ElButton>
				</ElTooltip>
			</div>
			<div style="display: flex; gap: 16px; flex-wrap: wrap; justify-content: center;">
				<ElTooltip content="下-左" placement="bottom-start">
					<ElButton size="small">下-左</ElButton>
				</ElTooltip>
				<ElTooltip content="下-中" placement="bottom">
					<ElButton size="small">下-中</ElButton>
				</ElTooltip>
				<ElTooltip content="下-右" placement="bottom-end">
					<ElButton size="small">下-右</ElButton>
				</ElTooltip>
			</div>
		</div>
	</DemoBlock>

	<!-- 不同主题 -->
	<DemoBlock title="不同主题" code={''}>
		<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap;">
			<ElTooltip content="深色主题（默认）" effect="dark">
				<ElButton type="primary">深色主题</ElButton>
			</ElTooltip>
			
			<ElTooltip content="浅色主题" effect="light">
				<ElButton type="primary">浅色主题</ElButton>
			</ElTooltip>
			
			<ElTooltip content="深色主题底部" effect="dark" placement="bottom">
				<ElButton type="success">深色底部</ElButton>
			</ElTooltip>
			
			<ElTooltip content="浅色主题底部" effect="light" placement="bottom">
				<ElButton type="success">浅色底部</ElButton>
			</ElTooltip>
		</div>
	</DemoBlock>

	<!-- 延时显示/隐藏 -->
	<DemoBlock title="延时显示/隐藏" code={''}>
		<div style="display: flex; flex-direction: column; gap: 16px;">
			<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap;">
				<ElTooltip content={`延迟${openDelayValue}ms显示`} openDelay={openDelayValue}>
					<ElButton type="warning">延迟显示</ElButton>
				</ElTooltip>
				<ElButton size="small" onclick={() => openDelayValue = openDelayValue === 500 ? 1000 : 500}>
					切换延迟: {openDelayValue}ms
				</ElButton>
			</div>
			<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap;">
				<ElTooltip content={`延迟${closeDelayValue}ms隐藏`} closeDelay={closeDelayValue}>
					<ElButton type="warning">延迟隐藏</ElButton>
				</ElTooltip>
				<ElButton size="small" onclick={() => closeDelayValue = closeDelayValue === 500 ? 1000 : 500}>
					切换延迟: {closeDelayValue}ms
				</ElButton>
			</div>
			<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap;">
				<ElTooltip content="显示2秒后自动隐藏" hideAfter={hideAfterValue}>
					<ElButton type="danger">2秒后自动隐藏</ElButton>
				</ElTooltip>
			</div>
		</div>
	</DemoBlock>

	<!-- 动态控制内容 -->
	<DemoBlock title="动态控制内容" code={''}>
		<div style="display: flex; flex-direction: column; gap: 16px;">
			<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap;">
				<ElTooltip content={tooltipContent}>
					<ElButton type="primary">动态内容提示</ElButton>
				</ElTooltip>
				<ElButton size="small" type="success" onclick={() => tooltipContent = '内容已更改！'}>
					更改内容
				</ElButton>
				<ElButton size="small" type="info" onclick={() => tooltipContent = '这是一个提示信息'}>
					重置内容
				</ElButton>
			</div>
			<p style="color: #909399; font-size: 12px;">当前提示内容：{tooltipContent}</p>
		</div>
	</DemoBlock>

	<!-- 动态控制禁用 -->
	<DemoBlock title="动态控制禁用" code={''}>
		<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap;">
			<ElTooltip content="被禁用的提示" disabled={tooltipDisabled}>
				<ElButton type="info">禁用提示</ElButton>
			</ElTooltip>
			<ElButton size="small" type="warning" onclick={() => tooltipDisabled = !tooltipDisabled}>
				{tooltipDisabled ? '启用提示' : '禁用提示'}
			</ElButton>
			<p style="color: #909399; font-size: 12px;">提示状态：{tooltipDisabled ? '已禁用' : '已启用'}</p>
		</div>
	</DemoBlock>

	<!-- 动态控制位置 -->
	<DemoBlock title="动态控制位置" code={''}>
		<div style="display: flex; flex-direction: column; gap: 16px;">
			<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap;">
				<ElTooltip content={`当前位置：${currentPlacement}`} placement={currentPlacement}>
					<ElButton type="primary">动态位置提示</ElButton>
				</ElTooltip>
				<ElButton size="small" onclick={() => currentPlacement = 'top'}>上边</ElButton>
				<ElButton size="small" onclick={() => currentPlacement = 'bottom'}>下边</ElButton>
				<ElButton size="small" onclick={() => currentPlacement = 'left'}>左边</ElButton>
				<ElButton size="small" onclick={() => currentPlacement = 'right'}>右边</ElButton>
			</div>
			<p style="color: #909399; font-size: 12px;">当前位置：{currentPlacement}</p>
		</div>
	</DemoBlock>

	<!-- 动态控制主题 -->
	<DemoBlock title="动态控制主题" code={''}>
		<div style="display: flex; flex-direction: column; gap: 16px;">
			<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap;">
				<ElTooltip content={`当前主题：${currentEffect}`} effect={currentEffect}>
					<ElButton type="primary">动态主题提示</ElButton>
				</ElTooltip>
				<ElButton size="small" onclick={() => currentEffect = 'dark'}>深色主题</ElButton>
				<ElButton size="small" onclick={() => currentEffect = 'light'}>浅色主题</ElButton>
			</div>
			<p style="color: #909399; font-size: 12px;">当前主题：{currentEffect === 'dark' ? '深色' : '浅色'}</p>
		</div>
	</DemoBlock>

	<!-- 手动模式 -->
	<DemoBlock title="手动模式" code={''}>
		<div style="display: flex; flex-direction: column; gap: 16px;">
			<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap;">
				<ElTooltip content="手动控制的提示" manual visible={manualVisible}>
					<ElButton type="success">手动控制</ElButton>
				</ElTooltip>
				<ElButton size="small" type="primary" onclick={() => manualVisible = true}>显示</ElButton>
				<ElButton size="small" type="danger" onclick={() => manualVisible = false}>隐藏</ElButton>
			</div>
			<p style="color: #909399; font-size: 12px;">提示状态：{manualVisible ? '显示' : '隐藏'}</p>
		</div>
	</DemoBlock>

	<!-- 长文本提示 -->
	<DemoBlock title="长文本提示" code={''}>
		<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap;">
			<ElTooltip content="这是一段很长的提示文本，用于演示当提示内容较多时，Tooltip 会自动换行显示，不会超出最大宽度限制。" placement="top-start">
				<ElButton type="info">长文本提示</ElButton>
			</ElTooltip>
			
			<ElTooltip 
				content="这是一段很长的提示文本，用于演示当提示内容较多时，Tooltip 会自动换行显示，不会超出最大宽度限制。"
				placement="bottom"
				effect="light"
			>
				<ElButton type="info">长文本底部提示</ElButton>
			</ElTooltip>
		</div>
	</DemoBlock>

	<!-- 不同元素上的提示 -->
	<DemoBlock title="不同元素上的提示" code={''}>
		<div style="display: flex; gap: 24px; align-items: center; flex-wrap: wrap;">
			<ElTooltip content="链接上的提示">
				<a href="javascript:void(0)" style="color: #409eff; text-decoration: none; cursor: pointer;">链接提示</a>
			</ElTooltip>
			
			<ElTooltip content="图标上的提示">
				<span style="cursor: pointer; font-size: 24px;">🔍</span>
			</ElTooltip>
			
			<ElTooltip content="文本上的提示">
				<span style="border-bottom: 1px dashed #ccc; cursor: help;">带下划线的文本</span>
			</ElTooltip>
			
			<ElTooltip content="禁用元素上的提示">
				<ElButton disabled>禁用按钮</ElButton>
			</ElTooltip>
		</div>
	</DemoBlock>

	<!-- 综合示例 - 表格中的提示 -->
	<DemoBlock title="表格中的提示" code={''}>
		<div style="overflow-x: auto;">
			<table style="width: 100%; border-collapse: collapse;">
				<thead>
					<tr style="background: #f5f7fa;">
						<th style="padding: 12px; text-align: left; border-bottom: 1px solid #e4e7ed;">名称</th>
						<th style="padding: 12px; text-align: left; border-bottom: 1px solid #e4e7ed;">操作</th>
					</tr>
				</thead>
				<tbody>
					<tr>
						<td style="padding: 12px; border-bottom: 1px solid #e4e7ed;">
							<ElTooltip content="这是文件1的描述信息">
								<span style="cursor: help;">文件1.pdf</span>
							</ElTooltip>
						</td>
						<td style="padding: 12px; border-bottom: 1px solid #e4e7ed;">
							<ElTooltip content="下载文件" placement="top">
								<ElButton size="small" circle>📥</ElButton>
							</ElTooltip>
							<ElTooltip content="删除文件" placement="top" effect="light">
								<ElButton size="small" type="danger" circle style="margin-left: 8px;">🗑️</ElButton>
							</ElTooltip>
						</td>
					</tr>
					<tr>
						<td style="padding: 12px; border-bottom: 1px solid #e4e7ed;">
							<ElTooltip content="这是图片的描述信息">
								<span style="cursor: help;">图片.png</span>
							</ElTooltip>
						</td>
						<td style="padding: 12px; border-bottom: 1px solid #e4e7ed;">
							<ElTooltip content="下载图片" placement="top">
								<ElButton size="small" circle>📥</ElButton>
							</ElTooltip>
							<ElTooltip content="删除图片" placement="top" effect="light">
								<ElButton size="small" type="danger" circle style="margin-left: 8px;">🗑️</ElButton>
							</ElTooltip>
						</td>
					</tr>
				</tbody>
			</table>
		</div>
	</DemoBlock>
</div>

<style lang="scss">
	.tooltip_container {
		max-width: 1000px;
		margin: 0 auto;
		display: flex;
		flex-direction: column;
		gap: 20px;
		padding: 20px;
	}
</style>