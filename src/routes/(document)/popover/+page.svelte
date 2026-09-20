<script lang="ts">
	import DemoBlock from '$lib/component/DemoBlock.svelte';
	import ElPopover from '$lib/element/ElPopover.svelte';
	import ElButton from '$lib/element/ElButton.svelte';
</script>

<div class="popover_container">
	<!-- 基础用法 -->
	<DemoBlock title="基础用法" code="">
		<ElPopover title="标题" content="这是弹出框的内容">
			<ElButton>点击触发</ElButton>
		</ElPopover>
	</DemoBlock>

	<!-- 不同触发方式 -->
	<DemoBlock title="触发方式" code="">
		<div style="display: flex; gap: 16px; flex-wrap: wrap;">
			<ElPopover content="点击触发" trigger="click">
				<ElButton>Click 点击</ElButton>
			</ElPopover>

			<ElPopover content="悬浮触发" trigger="hover">
				<ElButton>Hover 悬浮</ElButton>
			</ElPopover>
		</div>
	</DemoBlock>

	<!-- 不同位置 -->
	<DemoBlock title="弹出位置" code="">
		<div style="display: flex; gap: 16px; flex-wrap: wrap; justify-content: center;">
			<ElPopover content="顶部弹出" placement="top">
				<ElButton size="small">上边</ElButton>
			</ElPopover>
			<ElPopover content="顶部左侧" placement="top-start">
				<ElButton size="small">左上</ElButton>
			</ElPopover>
			<ElPopover content="顶部右侧" placement="top-end">
				<ElButton size="small">右上</ElButton>
			</ElPopover>
		</div>
		<div style="display: flex; gap: 16px; flex-wrap: wrap; justify-content: center; margin-top: 16px;">
			<ElPopover content="底部弹出" placement="bottom">
				<ElButton size="small">下边</ElButton>
			</ElPopover>
			<ElPopover content="底部左侧" placement="bottom-start">
				<ElButton size="small">左下</ElButton>
			</ElPopover>
			<ElPopover content="底部右侧" placement="bottom-end">
				<ElButton size="small">右下</ElButton>
			</ElPopover>
		</div>
		<div style="display: flex; gap: 16px; flex-wrap: wrap; justify-content: center; margin-top: 16px;">
			<ElPopover content="左侧弹出" placement="left">
				<ElButton size="small">左边</ElButton>
			</ElPopover>
			<ElPopover content="右侧弹出" placement="right">
				<ElButton size="small">右边</ElButton>
			</ElPopover>
		</div>
	</DemoBlock>

	<!-- 无箭头 -->
	<DemoBlock title="无箭头" code="">
		<ElPopover content="没有箭头指向" showArrow={false}>
			<ElButton>无箭头</ElButton>
		</ElPopover>
	</DemoBlock>

	<!-- 自定义内容 -->
	<DemoBlock title="自定义内容" code="">
		<ElPopover placement="bottom">
			<ElButton type="primary">查看用户</ElButton>
			{#snippet customBody()}
				<div style="padding: 8px;">
					<div style="display: flex; align-items: center; gap: 12px; margin-bottom: 12px;">
						<div style="width: 40px; height: 40px; background: #409eff; border-radius: 50%; display: flex; align-items: center; justify-content: center; color: white;">
							张
						</div>
						<div>
							<div style="font-weight: bold;">张三</div>
							<div style="font-size: 12px; color: #909399;">前端开发工程师</div>
						</div>
					</div>
					<div style="font-size: 12px; color: #606266; margin-bottom: 8px;">
						<div>邮箱：zhangsan@example.com</div>
						<div>电话：13800138000</div>
					</div>
					<ElButton size="small" type="primary">查看详情</ElButton>
				</div>
			{/snippet}
		</ElPopover>
	</DemoBlock>

	<!-- 延迟关闭 -->
	<DemoBlock title="延迟关闭" code="">
		<ElPopover content="2秒后自动关闭" hideAfter={2000}>
			<ElButton>延迟关闭</ElButton>
		</ElPopover>
	</DemoBlock>

	<!-- 禁用状态 -->
	<DemoBlock title="禁用" code="">
		<ElPopover content="禁用状态" disabled>
			<ElButton disabled>禁用的弹出框</ElButton>
		</ElPopover>
	</DemoBlock>

	<!-- 不同宽度 -->
	<DemoBlock title="自定义宽度" code="">
		<div style="display: flex; gap: 16px; flex-wrap: wrap;">
			<ElPopover content="宽度 200px" width={200}>
				<ElButton size="small">宽度 200</ElButton>
			</ElPopover>

			<ElPopover content="宽度 300px" width={300}>
				<ElButton size="small">宽度 300</ElButton>
			</ElPopover>

			<ElPopover content="宽度 400px" width={400}>
				<ElButton size="small">宽度 400</ElButton>
			</ElPopover>
		</div>
	</DemoBlock>

	<!-- 事件回调 -->
	<DemoBlock title="事件回调" code="">
		<ElPopover
			content="触发事件回调"
			onOpen={() => console.log('弹出框打开了')}
			onClose={() => console.log('弹出框关闭了')}
		>
			<ElButton>查看控制台</ElButton>
		</ElPopover>
	</DemoBlock>
</div>

<style lang="scss">
	.popover_container {
		max-width: 1200px;
		margin: 0 auto;
		display: flex;
		flex-direction: column;
		gap: 20px;
		padding: 20px;
		background: #f5f7fa;
		min-height: 100vh;
	}
</style>