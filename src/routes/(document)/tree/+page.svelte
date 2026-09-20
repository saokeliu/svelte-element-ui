<script lang="ts">
	import DemoBlock from '$lib/component/DemoBlock.svelte';
	import ElTree from '$lib/element/ElTree.svelte';
	import type { TreeNode } from '$lib/element/ElTree.svelte';

	// ==================== 基础示例数据 ====================
	let basicTreeData: TreeNode[] = [
		{
			id: 1,
			label: "一级节点 1",
			children: [
				{ id: 11, label: "二级节点 1-1" },
				{ id: 12, label: "二级节点 1-2" }
			]
		},
		{
			id: 2,
			label: "一级节点 2",
			children: [
				{ id: 21, label: "二级节点 2-1" },
				{ id: 22, label: "二级节点 2-2" }
			]
		},
		{ id: 3, label: "一级节点 3" }
	];

	// ==================== 带复选框的树 ====================
	let checkboxTreeData: TreeNode[] = [
		{
			id: 1,
			label: "北京总部",
			children: [
				{ id: 11, label: "技术部" },
				{ id: 12, label: "市场部" },
				{ id: 13, label: "销售部" }
			]
		},
		{
			id: 2,
			label: "上海分公司",
			children: [
				{ id: 21, label: "运营部" },
				{ 
					id: 22, 
					label: "研发中心",
					children: [
						{ id: 221, label: "前端组" },
						{ id: 222, label: "后端组" },
						{ id: 223, label: "测试组" }
					]
				}
			]
		},
		{
			id: 3,
			label: "深圳分公司",
			disabled: true,
			children: [
				{ id: 31, label: "客服部" }
			]
		}
	];

	// ==================== 手风琴模式数据 ====================
	let accordionTreeData: TreeNode[] = [
		{
			id: 1,
			label: "项目 A",
			children: [
				{ id: 11, label: "任务 1" },
				{ id: 12, label: "任务 2" },
				{ id: 13, label: "任务 3" }
			]
		},
		{
			id: 2,
			label: "项目 B",
			children: [
				{ id: 21, label: "任务 1" },
				{ id: 22, label: "任务 2" }
			]
		},
		{
			id: 3,
			label: "项目 C",
			children: [
				{ id: 31, label: "任务 1" },
				{ id: 32, label: "任务 2" },
				{ id: 33, label: "任务 3" },
				{ id: 34, label: "任务 4" }
			]
		}
	];

	// ==================== 自定义图标数据 ====================
	let iconTreeData: TreeNode[] = [
		{
			id: 1,
			label: "文档中心",
			icon: "folder",
			children: [
				{ id: 11, label: "API文档.pdf", icon: "file" },
				{ id: 12, label: "用户手册.pdf", icon: "file" },
				{ id: 13, label: "开发指南.md", icon: "file" }
			]
		},
		{
			id: 2,
			label: "图片资源",
			icon: "folder",
			children: [
				{ id: 21, label: "logo.png", icon: "file" },
				{ id: 22, label: "banner.jpg", icon: "file" }
			]
		},
		{
			id: 3,
			label: "视频资源",
			icon: "folder",
			children: [
				{ id: 31, label: "教程.mp4", icon: "file" },
				{ id: 32, label: "宣传片.mp4", icon: "file" }
			]
		}
	];

	// ==================== 状态管理 ====================
	let basicTreeRef: any;
	let checkboxTreeRef: any;
	let accordionTreeRef: any;
	let checkedKeys = $state<string[]>([]);
	let eventLog = $state<string[]>([]);
	let selectedNodeInfo = $state<string>("");

	// 添加日志
	function addLog(message: string) {
		eventLog = [message, ...eventLog].slice(0, 10);
	}

	// ==================== 基础树事件 ====================
	function handleBasicNodeClick(data: TreeNode, node: any) {
		selectedNodeInfo = `选中: ${data.label} (ID: ${data.id}, 层级: ${node.level})`;
		addLog(`点击节点: ${data.label} (层级: ${node.level})`);
	}

	function handleBasicNodeExpand(data: TreeNode, node: any) {
        console.log(`展开节点: ${data.label}`);
		addLog(`展开节点: ${data.label}`);
	}

	function handleBasicNodeCollapse(data: TreeNode, node: any) {
		addLog(`折叠节点: ${data.label}`);
	}

	// ==================== 复选框树事件 ====================
	function handleCheckboxNodeClick(data: TreeNode, node: any) {
		addLog(`点击节点: ${data.label}`);
	}

	function handleCheckChange(data: TreeNode, checked: boolean, node: any) {
		addLog(`复选框变化: ${data.label} -> ${checked ? '✓ 选中' : '✗ 取消'}`);
		if (checkboxTreeRef) {
			checkedKeys = checkboxTreeRef.getCheckedKeys();
		}
	}

	// ==================== 操作方法 ====================
	function getCheckedNodes() {
		if (checkboxTreeRef) {
			const nodes = checkboxTreeRef.getCheckedNodes();
			const keys = checkboxTreeRef.getCheckedKeys();
			addLog(`选中的节点: ${nodes.map((n: TreeNode) => n.label).join(', ')}`);
			addLog(`选中的 Keys: ${keys.join(', ')}`);
		}
	}

	function setCheckedNodes() {
		if (checkboxTreeRef) {
			checkboxTreeRef.setCheckedKeys([1, 22, 221]);
			addLog('设置选中节点: 北京总部, 研发中心, 前端组');
		}
	}

	function expandAll() {
		if (checkboxTreeRef) {
			function expand(node: any) {
				if (!node.isLeaf && !node.expanded) {
					checkboxTreeRef.expandNode(node);
				}
				for (const child of node.children) {
					expand(child);
				}
			}
			for (const node of checkboxTreeRef.getRootNodes()) {
				expand(node);
			}
			addLog('✅ 全部展开');
		}
	}

	function collapseAll() {
		if (checkboxTreeRef) {
			function collapse(node: any) {
				if (node.expanded) {
					checkboxTreeRef.collapseNode(node);
				}
				for (const child of node.children) {
					collapse(child);
				}
			}
			for (const node of checkboxTreeRef.getRootNodes()) {
				collapse(node);
			}
			addLog('📁 全部折叠');
		}
	}

	function expandToLevel2() {
		if (checkboxTreeRef) {
			checkboxTreeRef.expandNode(checkboxTreeRef.getNode(1));
			checkboxTreeRef.expandNode(checkboxTreeRef.getNode(2));
			addLog('展开到第二层');
		}
	}

	function clearLog() {
		eventLog = [];
		selectedNodeInfo = "";
	}

	// 获取当前高亮节点
	function getCurrentNode() {
		if (basicTreeRef && basicTreeRef.currentNode) {
			selectedNodeInfo = `当前高亮: ${basicTreeRef.currentNode.label}`;
			addLog(`当前高亮节点: ${basicTreeRef.currentNode.label}`);
		} else {
			addLog('暂无高亮节点');
		}
	}
</script>

<div class="tree_container">
	<!-- 基础树形控件 -->
	<DemoBlock title="🌳 基础树形控件" description="最简单的树形结构展示，支持展开/折叠">
		<div class="demo-description">
			<p>点击节点可展开/折叠，支持高亮当前选中节点</p>
		</div>
		<ElTree
			bind:this={basicTreeRef}
			data={basicTreeData}
			highlightCurrent
			expandOnClickNode
			onNodeClick={handleBasicNodeClick}
			onNodeExpand={handleBasicNodeExpand}
			onNodeCollapse={handleBasicNodeCollapse}
		/>
		<div class="actions">
			<button onclick={getCurrentNode}>获取当前高亮节点</button>
		</div>
		{#if selectedNodeInfo && selectedNodeInfo.startsWith('当前高亮')}
			<div class="info">{selectedNodeInfo}</div>
		{/if}
	</DemoBlock>

	<!-- 带复选框的树 -->
	<DemoBlock title="☑️ 带复选框的树" description="支持多选、父子联动、半选状态">
		<div class="demo-description">
			<p>选中父节点会自动选中所有子节点，子节点全选时父节点自动选中</p>
		</div>
		<ElTree
			bind:this={checkboxTreeRef}
			data={checkboxTreeData}
			showCheckbox
			defaultExpandedKeys={[1, 2, 22]}
			defaultCheckedKeys={[11, 21]}
			highlightCurrent
			expandOnClickNode
			checkOnClickNode={false}
			onNodeClick={handleCheckboxNodeClick}
			onCheckChange={handleCheckChange}
		/>
		<div class="actions">
			<button onclick={getCheckedNodes}>获取选中节点</button>
			<button onclick={setCheckedNodes}>设置选中节点</button>
			<button onclick={expandAll}>全部展开</button>
			<button onclick={collapseAll}>全部折叠</button>
			<button onclick={expandToLevel2}>展开到第二层</button>
		</div>
		{#if checkedKeys.length > 0}
			<div class="info success">
				✓ 当前选中 {checkedKeys.length} 项: {checkedKeys.join(', ')}
			</div>
		{/if}
	</DemoBlock>

	<!-- 手风琴模式 -->
	<DemoBlock title="🎵 手风琴模式" description="同一级只能展开一个节点">
		<div class="demo-description">
			<p>展开一个节点时，同一父节点下的其他节点会自动折叠</p>
		</div>
		<ElTree
			bind:this={accordionTreeRef}
			data={accordionTreeData}
			accordion
			expandOnClickNode
			highlightCurrent
			defaultExpandedKeys={[1]}
		/>
	</DemoBlock>

	<!-- 禁用节点 -->
	<DemoBlock title="🚫 禁用节点" description="某些节点可以被禁用，不可选中或操作">
		<div class="demo-description">
			<p>深圳分公司及其所有子节点已被禁用，复选框不可选中</p>
		</div>
		<ElTree
			data={checkboxTreeData}
			showCheckbox
			defaultExpandedKeys={[1, 2, 3]}
			expandOnClickNode
		/>
		<div class="tip">
			💡 提示：深圳分公司及其子节点已被禁用，无法操作
		</div>
	</DemoBlock>

	<!-- 自定义图标 -->
	<DemoBlock title="🎨 自定义图标" description="可以为不同节点设置自定义图标">
		<div class="demo-description">
			<p>文件夹使用 📁 图标，文件使用 📄 图标</p>
		</div>
		<ElTree
			data={iconTreeData}
			defaultExpandedKeys={[1, 2, 3]}
			expandOnClickNode
		/>
	</DemoBlock>

	<!-- 点击节点选中复选框 -->
	<DemoBlock title="🔘 点击节点选中复选框" description="点击节点文字时自动切换复选框状态">
		<div class="demo-description">
			<p>开启 checkOnClickNode 后，点击节点文字即可切换复选框</p>
		</div>
		<ElTree
			data={checkboxTreeData}
			showCheckbox
			checkOnClickNode
			defaultExpandedKeys={[1, 2]}
			onCheckChange={(data, checked) => {
				addLog(`[快速模式] ${data.label} -> ${checked ? '✓' : '✗'}`);
			}}
		/>
		<div class="tip">
			💡 提示：点击节点文字即可切换复选框状态
		</div>
	</DemoBlock>

	<!-- 事件日志 -->
	<DemoBlock title="📋 事件日志" description="查看组件触发的各种事件">
		<div class="log_container">
			<div class="log_header">
				<span>事件记录 (最多10条)</span>
				<button onclick={clearLog}>清空日志</button>
			</div>
			<div class="log_content">
				{#each eventLog as log}
					<div class="log_item">{log}</div>
				{:else}
					<div class="log_empty">暂无事件，点击树节点试试</div>
				{/each}
			</div>
		</div>
	</DemoBlock>
</div>

<style lang="scss">
	.tree_container {
		max-width: 1200px;
		margin: 0 auto;
		display: flex;
		flex-direction: column;
		gap: 24px;
		padding: 24px;
	}

	.demo-description {
		margin-bottom: 16px;
		padding: 8px 12px;
		background: #f8f9fa;
		border-radius: 6px;
		font-size: 13px;
		color: #666;
		border-left: 3px solid #409eff;
		
		p {
			margin: 0;
		}
	}

	.actions {
		margin-top: 16px;
		display: flex;
		flex-wrap: wrap;
		gap: 8px;

		button {
			padding: 6px 12px;
			background: #409eff;
			color: white;
			border: none;
			border-radius: 4px;
			cursor: pointer;
			font-size: 12px;
			transition: all 0.2s;

			&:hover {
				background: #66b1ff;
				transform: translateY(-1px);
			}

			&:active {
				transform: translateY(0);
			}
		}
	}

	.info {
		margin-top: 12px;
		padding: 8px 12px;
		background: #ecf5ff;
		border-radius: 4px;
		color: #409eff;
		font-size: 13px;
		border: 1px solid #d9ecff;

		&.success {
			background: #f0f9eb;
			color: #67c23a;
			border-color: #e1f3d8;
		}
	}

	.tip {
		margin-top: 12px;
		padding: 8px 12px;
		background: #fdf6ec;
		border-left: 3px solid #e6a23c;
		color: #e6a23c;
		font-size: 12px;
		border-radius: 4px;
	}

	.log_container {
		border: 1px solid #ebeef5;
		border-radius: 4px;
		overflow: hidden;

		.log_header {
			display: flex;
			justify-content: space-between;
			align-items: center;
			padding: 10px 12px;
			background: #f5f7fa;
			border-bottom: 1px solid #ebeef5;
			font-size: 14px;
			font-weight: 500;

			button {
				padding: 4px 10px;
				background: #909399;
				color: white;
				border: none;
				border-radius: 3px;
				cursor: pointer;
				font-size: 12px;
				transition: all 0.2s;

				&:hover {
					background: #a6a9ad;
				}
			}
		}

		.log_content {
			max-height: 250px;
			overflow-y: auto;
			padding: 8px;

			&::-webkit-scrollbar {
				width: 6px;
			}

			&::-webkit-scrollbar-track {
				background: #f5f7fa;
				border-radius: 3px;
			}

			&::-webkit-scrollbar-thumb {
				background: #dcdfe6;
				border-radius: 3px;

				&:hover {
					background: #c0c4cc;
				}
			}

			.log_item {
				padding: 6px 8px;
				font-size: 12px;
				color: #606266;
				border-bottom: 1px solid #f0f0f0;
				font-family: monospace;

				&:last-child {
					border-bottom: none;
				}
			}

			.log_empty {
				padding: 20px;
				text-align: center;
				color: #c0c4cc;
				font-size: 12px;
			}
		}
	}

	// 树组件容器样式
	:global(.el-tree) {
		border: 1px solid #ebeef5;
		border-radius: 4px;
		padding: 8px 0;
		max-height: 400px;
		overflow-y: auto;

		&::-webkit-scrollbar {
			width: 6px;
		}

		&::-webkit-scrollbar-track {
			background: #f5f7fa;
			border-radius: 3px;
		}

		&::-webkit-scrollbar-thumb {
			background: #dcdfe6;
			border-radius: 3px;

			&:hover {
				background: #c0c4cc;
			}
		}
	}
</style>