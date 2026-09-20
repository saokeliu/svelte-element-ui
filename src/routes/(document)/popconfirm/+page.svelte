<script lang="ts">
	import DemoBlock from '$lib/component/DemoBlock.svelte';
	import ElPopconfirm from '$lib/element/ElPopconfirm.svelte';
	import ElButton from '$lib/element/ElButton.svelte';

	function handleConfirm() {
		console.log('用户点击了确认');
	}

	function handleCancel() {
		console.log('用户点击了取消');
	}

	function handleDelete() {
		console.log('删除操作');
	}

	// 动态控制
	let popconfirmDisabled = $state(false);
	let currentPlacement: 'top' | 'bottom' | 'left' | 'right' = $state('top');
	let currentIconColor = $state('#e6a23c');
</script>

<div class="popconfirm_container">
	<!-- 基础用法 -->
	<DemoBlock title="基础用法" code={''}>
		<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap;">
			<ElPopconfirm title="确定执行此操作吗？" onConfirm={handleConfirm} onCancel={handleCancel}>
				<ElButton>点击触发</ElButton>
			</ElPopconfirm>

			<ElPopconfirm 
				title="确定删除该项吗？" 
				confirmType="danger" 
				confirmText="删除"
				onConfirm={handleDelete}
				onCancel={handleCancel}
			>
				<ElButton type="danger">删除</ElButton>
			</ElPopconfirm>

			<ElPopconfirm 
				title="确定保存吗？"
				confirmType="success"
				confirmText="保存"
				onConfirm={handleConfirm}
			>
				<ElButton type="success">保存</ElButton>
			</ElPopconfirm>
		</div>
	</DemoBlock>

	<!-- 带描述内容 -->
	<DemoBlock title="带描述内容" code={''}>
		<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap;">
			<ElPopconfirm 
				title="确定删除该文件？"
				content="删除后无法恢复，请谨慎操作！"
				confirmType="danger"
				confirmText="删除"
				onConfirm={handleDelete}
			>
				<ElButton type="danger">删除文件</ElButton>
			</ElPopconfirm>

			<ElPopconfirm 
				title="确定发布？"
				content="发布后将无法修改"
				confirmType="primary"
				confirmText="发布"
				onConfirm={handleConfirm}
			>
				<ElButton type="primary">发布内容</ElButton>
			</ElPopconfirm>
		</div>
	</DemoBlock>

	<!-- 不同位置 -->
	<DemoBlock title="不同位置" code={''}>
		<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap; justify-content: center; padding: 40px 0;">
			<ElPopconfirm title="上边提示" placement="top" onConfirm={handleConfirm}>
				<ElButton>上边</ElButton>
			</ElPopconfirm>
			<ElPopconfirm title="下边提示" placement="bottom" onConfirm={handleConfirm}>
				<ElButton>下边</ElButton>
			</ElPopconfirm>
			<ElPopconfirm title="左边提示" placement="left" onConfirm={handleConfirm}>
				<ElButton>左边</ElButton>
			</ElPopconfirm>
			<ElPopconfirm title="右边提示" placement="right" onConfirm={handleConfirm}>
				<ElButton>右边</ElButton>
			</ElPopconfirm>
		</div>
	</DemoBlock>

	<!-- 不同触发位置变体 -->
	<DemoBlock title="位置变体" code={''}>
		<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap; justify-content: center; padding: 40px 0;">
			<ElPopconfirm title="上-左" placement="top-start" onConfirm={handleConfirm}>
				<ElButton size="small">上-左</ElButton>
			</ElPopconfirm>
			<ElPopconfirm title="上-中" placement="top" onConfirm={handleConfirm}>
				<ElButton size="small">上-中</ElButton>
			</ElPopconfirm>
			<ElPopconfirm title="上-右" placement="top-end" onConfirm={handleConfirm}>
				<ElButton size="small">上-右</ElButton>
			</ElPopconfirm>
			<ElPopconfirm title="下-左" placement="bottom-start" onConfirm={handleConfirm}>
				<ElButton size="small">下-左</ElButton>
			</ElPopconfirm>
			<ElPopconfirm title="下-中" placement="bottom" onConfirm={handleConfirm}>
				<ElButton size="small">下-中</ElButton>
			</ElPopconfirm>
			<ElPopconfirm title="下-右" placement="bottom-end" onConfirm={handleConfirm}>
				<ElButton size="small">下-右</ElButton>
			</ElPopconfirm>
		</div>
	</DemoBlock>

	<!-- 自定义图标 -->
	<DemoBlock title="自定义图标" code={''}>
		<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap;">
			<ElPopconfirm 
				title="确定执行吗？"
				icon="el-icon-question"
				onConfirm={handleConfirm}
			>
				<ElButton>问号图标</ElButton>
			</ElPopconfirm>

			<ElPopconfirm 
				title="确定删除吗？"
				icon="el-icon-delete"
				iconColor="#f56c6c"
				confirmType="danger"
				onConfirm={handleDelete}
			>
				<ElButton type="danger">删除图标</ElButton>
			</ElPopconfirm>

			<ElPopconfirm 
				title="确定保存吗？"
				icon="el-icon-success"
				iconColor="#67c23a"
				confirmType="success"
				onConfirm={handleConfirm}
			>
				<ElButton type="success">成功图标</ElButton>
			</ElPopconfirm>

			<ElPopconfirm 
				title="信息提示"
				icon="el-icon-info"
				iconColor="#409eff"
				confirmType="primary"
				onConfirm={handleConfirm}
			>
				<ElButton type="primary">信息图标</ElButton>
			</ElPopconfirm>
		</div>
	</DemoBlock>

	<!-- 自定义图标颜色 -->
	<DemoBlock title="自定义图标颜色" code={''}>
		<div style="display: flex; flex-direction: column; gap: 16px;">
			<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap;">
				<ElPopconfirm 
					title="自定义颜色图标"
					icon="el-icon-warning"
					iconColor={currentIconColor}
					onConfirm={handleConfirm}
				>
					<ElButton>动态颜色图标</ElButton>
				</ElPopconfirm>
				<div style="display: flex; gap: 8px; align-items: center;">
					<span>选择颜色：</span>
					<input type="color" bind:value={currentIconColor} />
					<span style="color: #909399; font-size: 12px;">当前颜色：{currentIconColor}</span>
				</div>
			</div>
			<div style="display: flex; gap: 16px; flex-wrap: wrap;">
				<ElPopconfirm title="红色警告" icon="el-icon-warning" iconColor="#f56c6c" confirmType="danger" onConfirm={handleDelete}>
					<ElButton size="small" type="danger">红色警告</ElButton>
				</ElPopconfirm>
				<ElPopconfirm title="绿色成功" icon="el-icon-success" iconColor="#67c23a" confirmType="success" onConfirm={handleConfirm}>
					<ElButton size="small" type="success">绿色成功</ElButton>
				</ElPopconfirm>
				<ElPopconfirm title="蓝色信息" icon="el-icon-info" iconColor="#409eff" confirmType="primary" onConfirm={handleConfirm}>
					<ElButton size="small" type="primary">蓝色信息</ElButton>
				</ElPopconfirm>
				<ElPopconfirm title="橙色警告" icon="el-icon-warning" iconColor="#e6a23c" confirmType="warning" onConfirm={handleConfirm}>
					<ElButton size="small" type="warning">橙色警告</ElButton>
				</ElPopconfirm>
			</div>
		</div>
	</DemoBlock>

	<!-- 自定义按钮文字 -->
	<DemoBlock title="自定义按钮文字" code={''}>
		<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap;">
			<ElPopconfirm 
				title="确定提交吗？"
				confirmText="提交"
				cancelText="再想想"
				onConfirm={handleConfirm}
			>
				<ElButton type="primary">提交表单</ElButton>
			</ElPopconfirm>

			<ElPopconfirm 
				title="确定退出吗？"
				confirmText="退出"
				cancelText="取消"
				confirmType="warning"
				onConfirm={handleConfirm}
			>
				<ElButton type="warning">退出登录</ElButton>
			</ElPopconfirm>

			<ElPopconfirm 
				title="确定通过吗？"
				confirmText="通过"
				cancelText="拒绝"
				confirmType="success"
				cancelType="danger"
				onConfirm={handleConfirm}
				onCancel={handleDelete}
			>
				<ElButton>审核</ElButton>
			</ElPopconfirm>
		</div>
	</DemoBlock>

	<!-- 禁用状态 -->
	<DemoBlock title="禁用状态" code={''}>
		<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap;">
			<ElPopconfirm title="禁用的气泡确认框" disabled onConfirm={handleConfirm}>
				<ElButton disabled>禁用的按钮</ElButton>
			</ElPopconfirm>

			<ElPopconfirm 
				title="动态禁用"
				disabled={popconfirmDisabled}
				onConfirm={handleConfirm}
			>
				<ElButton>动态禁用{popconfirmDisabled ? '（已禁用）' : '（已启用）'}</ElButton>
			</ElPopconfirm>
			<ElButton size="small" onclick={() => popconfirmDisabled = !popconfirmDisabled}>
				{popconfirmDisabled ? '启用' : '禁用'}气泡确认框
			</ElButton>
		</div>
	</DemoBlock>

	<!-- 动态控制位置 -->
	<DemoBlock title="动态控制位置" code={''}>
		<div style="display: flex; flex-direction: column; gap: 16px; align-items: center;">
			<div style="display: flex; gap: 16px; flex-wrap: wrap; justify-content: center;">
				<ElPopconfirm title={`当前位置：${currentPlacement}`} placement={currentPlacement} onConfirm={handleConfirm}>
					<ElButton>位置: {currentPlacement}</ElButton>
				</ElPopconfirm>
			</div>
			<div style="display: flex; gap: 8px; flex-wrap: wrap; justify-content: center;">
				<ElButton size="small" onclick={() => currentPlacement = 'top'}>上边</ElButton>
				<ElButton size="small" onclick={() => currentPlacement = 'bottom'}>下边</ElButton>
				<ElButton size="small" onclick={() => currentPlacement = 'left'}>左边</ElButton>
				<ElButton size="small" onclick={() => currentPlacement = 'right'}>右边</ElButton>
			</div>
		</div>
	</DemoBlock>

	<!-- 不同元素上的使用 -->
	<DemoBlock title="不同元素上的使用" code={''}>
		<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap;">
			<ElPopconfirm title="确定删除这条数据吗？" onConfirm={handleDelete}>
				<a href="javascript:void(0)" style="color: #f56c6c; text-decoration: none;">删除链接</a>
			</ElPopconfirm>

			<ElPopconfirm title="确定清空吗？" onConfirm={handleConfirm}>
				<span style="cursor: pointer; color: #409eff;">清空按钮</span>
			</ElPopconfirm>

			<ElPopconfirm title="确定提交吗？" onConfirm={handleConfirm}>
				<button style="padding: 8px 16px; background: #409eff; color: #fff; border: none; border-radius: 4px; cursor: pointer;">原生按钮</button>
			</ElPopconfirm>

			<ElPopconfirm title="确定禁用吗？" disabled>
				<span style="cursor: not-allowed; color: #c0c4cc;">禁用的元素</span>
			</ElPopconfirm>
		</div>
	</DemoBlock>

	<!-- 表格中的使用 -->
	<DemoBlock title="表格中的使用" code={''}>
		<div style="overflow-x: auto;">
			<table style="width: 100%; border-collapse: collapse;">
				<thead>
					<tr style="background: #f5f7fa;">
						<th style="padding: 12px; text-align: left; border-bottom: 1px solid #e4e7ed;">姓名</th>
						<th style="padding: 12px; text-align: left; border-bottom: 1px solid #e4e7ed;">操作</th>
					</tr>
				</thead>
				<tbody>
					<tr>
						<td style="padding: 12px; border-bottom: 1px solid #e4e7ed;">张三</td>
						<td style="padding: 12px; border-bottom: 1px solid #e4e7ed;">
							<ElPopconfirm title="确定删除张三吗？" confirmType="danger" onConfirm={handleDelete}>
								<ElButton size="small" type="danger">删除</ElButton>
							</ElPopconfirm>
						</td>
					</tr>
					<tr>
						<td style="padding: 12px; border-bottom: 1px solid #e4e7ed;">李四</td>
						<td style="padding: 12px; border-bottom: 1px solid #e4e7ed;">
							<ElPopconfirm title="确定删除李四吗？" confirmType="danger" onConfirm={handleDelete}>
								<ElButton size="small" type="danger">删除</ElButton>
							</ElPopconfirm>
						</td>
					</tr>
					<tr>
						<td style="padding: 12px; border-bottom: 1px solid #e4e7ed;">王五</td>
						<td style="padding: 12px; border-bottom: 1px solid #e4e7ed;">
							<ElPopconfirm title="确定删除王五吗？" confirmType="danger" onConfirm={handleDelete}>
								<ElButton size="small" type="danger">删除</ElButton>
							</ElPopconfirm>
						</td>
					</tr>
					<tr>
						<td style="padding: 12px; border-bottom: 1px solid #e4e7ed;">赵六</td>
						<td style="padding: 12px; border-bottom: 1px solid #e4e7ed;">
							<ElPopconfirm title="确定禁用赵六吗？" confirmType="warning" onConfirm={handleConfirm}>
								<ElButton size="small" type="warning">禁用</ElButton>
							</ElPopconfirm>
						</td>
					</tr>
				</tbody>
			</table>
		</div>
	</DemoBlock>

	<!-- 自定义宽度 -->
	<DemoBlock title="自定义宽度" code={''}>
		<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap;">
			<ElPopconfirm 
				title="这是一个自定义宽度的气泡确认框"
				content="宽度被设置为 300px"
				width={300}
				onConfirm={handleConfirm}
			>
				<ElButton>宽度300px</ElButton>
			</ElPopconfirm>

			<ElPopconfirm 
				title="较窄的确认框"
				width={160}
				onConfirm={handleConfirm}
			>
				<ElButton>宽度160px</ElButton>
			</ElPopconfirm>
		</div>
	</DemoBlock>

	<!-- 自动隐藏 -->
	<DemoBlock title="自动隐藏" code={''}>
		<div style="display: flex; gap: 16px; align-items: center; flex-wrap: wrap;">
			<ElPopconfirm 
				title="2秒后自动关闭"
				hideAfter={2000}
				onConfirm={handleConfirm}
			>
				<ElButton type="info">2秒后自动关闭</ElButton>
			</ElPopconfirm>
		</div>
	</DemoBlock>
</div>

<style lang="scss">
	.popconfirm_container {
		max-width: 1000px;
		margin: 0 auto;
		display: flex;
		flex-direction: column;
		gap: 20px;
		padding: 20px;
	}
</style>