<script lang="ts">
	import ElTreeNode from './ElTreeNode.svelte';

	export type TreeNode = {
		id: string | number;
		label: string;
		children?: TreeNode[];
		disabled?: boolean;
		icon?: string;
		[key: string]: any;
	};

	type NodeClick = (data: TreeNode, node: InternalNode) => void;
	type NodeExpand = (data: TreeNode, node: InternalNode) => void;
	type NodeCollapse = (data: TreeNode, node: InternalNode) => void;
	type CheckChange = (data: TreeNode, checked: boolean, node: InternalNode) => void;

	// 内部节点数据结构
	export type InternalNode = {
		id: string | number;
		label: string;
		data: TreeNode;
		parent: InternalNode | null;
		children: InternalNode[];
		level: number;
		isLeaf: boolean;
		isDisabled: boolean;
		expanded: boolean;
		checked: boolean;
		indeterminate: boolean;
		visible: boolean;
		icon: string;
	};

	let {
		data = [],
		showCheckbox = false,
		defaultExpandedKeys = [],
		defaultCheckedKeys = [],
		accordion = false,
		nodeKey = 'id',
		highlightCurrent = false,
		expandOnClickNode = true,
		checkOnClickNode = false,
		onNodeClick,
		onNodeExpand,
		onNodeCollapse,
		onCheckChange,
		class: className = '',
		...rest
	} = $props<{
		data?: TreeNode[];
		showCheckbox?: boolean;
		defaultExpandedKeys?: (string | number)[];
		defaultCheckedKeys?: (string | number)[];
		accordion?: boolean;
		nodeKey?: string;
		highlightCurrent?: boolean;
		expandOnClickNode?: boolean;
		checkOnClickNode?: boolean;
		onNodeClick?: NodeClick;
		onNodeExpand?: NodeExpand;
		onNodeCollapse?: NodeCollapse;
		onCheckChange?: CheckChange;
		class?: string;
		[key: string]: any;
	}>();

	let treeRef: HTMLDivElement | null = $state(null);
	let rootNodes = $state<InternalNode[]>([]);
	let nodeMap = $state<Map<string | number, InternalNode>>(new Map());
	let currentNode = $state<InternalNode | null>(null);
	let initialized = $state(false);
	let isInitializing = $state(false);

	// 获取节点 key 值
	function getNodeKey(node: TreeNode): string | number {
		return node[nodeKey as keyof TreeNode] as string | number;
	}

	// 创建内部节点
	function createNode(data: TreeNode, parent: InternalNode | null, level: number): InternalNode {
		const nodeId = getNodeKey(data);
		const hasChildren = data.children && data.children.length > 0;

		return {
			id: nodeId,
			label: data.label,
			data: data,
			parent: parent,
			children: [],
			level: level,
			isLeaf: !hasChildren,
			isDisabled: data.disabled || false,
			expanded: false,
			checked: false,
			indeterminate: false,
			visible: true,
			icon: data.icon || (hasChildren ? 'folder' : 'file')
		};
	}

	// 递归构建节点树
	function buildTree(
		nodes: TreeNode[],
		parent: InternalNode | null,
		level: number
	): InternalNode[] {
		const result: InternalNode[] = [];

		for (const node of nodes) {
			const internalNode = createNode(node, parent, level);
			nodeMap.set(internalNode.id, internalNode);

			if (node.children && node.children.length) {
				internalNode.children = buildTree(node.children, internalNode, level + 1);
				internalNode.isLeaf = false;
			}

			result.push(internalNode);
		}

		return result;
	}

	// 更新节点可见性
	function updateNodeVisibility(node: InternalNode) {
		if (!node.parent) {
			node.visible = true;
		} else {
			node.visible = node.parent.expanded && node.parent.visible;
		}

		for (const child of node.children) {
			updateNodeVisibility(child);
		}
	}

	// 展开节点
	export function expandNode(node: InternalNode, emitEvent: boolean = true) {
		if (node.isLeaf || node.expanded) return;

		node.expanded = true;
		updateNodeVisibility(node);

		// 强制触发响应式更新
		node = { ...node };

		if (emitEvent) {
			onNodeExpand?.(node.data, node);
		}
	}

	// 折叠节点
	export function collapseNode(node: InternalNode, emitEvent: boolean = true) {
		if (!node.expanded) return;

		node.expanded = false;
		updateNodeVisibility(node);

		if (emitEvent) {
			onNodeCollapse?.(node.data, node);
		}
	}

	// 切换展开/折叠
	export function toggleExpand(node: InternalNode) {
		if (node.isLeaf) return;

		if (accordion && !node.expanded && node.parent) {
			const siblings = node.parent.children;
			for (const sibling of siblings) {
				if (sibling !== node && sibling.expanded) {
					collapseNode(sibling);
				}
			}
		}

		if (node.expanded) {
			collapseNode(node);
		} else {
			expandNode(node);
		}
	}

	// 设置节点选中状态
	export function setChecked(
		node: InternalNode,
		checked: boolean,
		deep: boolean = true,
		emitEvent: boolean = true
	) {
		if (node.isDisabled) return;

		node.checked = checked;
		node.indeterminate = false;

		if (deep) {
			for (const child of node.children) {
				setChecked(child, checked, deep, emitEvent);
			}
		}

		if (emitEvent && !isInitializing) {
			onCheckChange?.(node.data, checked, node);
		}
	}

	// 更新父节点选中状态
	export function updateParentChecked(node: InternalNode) {
		if (!node.parent) return;

		let checkedCount = 0;
		let indeterminateCount = 0;

		for (const child of node.parent.children) {
			if (child.checked) checkedCount++;
			if (child.indeterminate) indeterminateCount++;
		}

		if (checkedCount === node.parent.children.length) {
			node.parent.checked = true;
			node.parent.indeterminate = false;
		} else if (checkedCount > 0 || indeterminateCount > 0) {
			node.parent.checked = false;
			node.parent.indeterminate = true;
		} else {
			node.parent.checked = false;
			node.parent.indeterminate = false;
		}

		updateParentChecked(node.parent);
	}

	// 切换复选框
	export function toggleCheck(node: InternalNode) {
		if (node.isDisabled) return;

		const newChecked = !node.checked;
		setChecked(node, newChecked, true, true);
		updateParentChecked(node);
	}

	// 选中节点
	export function selectNode(node: InternalNode) {
		if (highlightCurrent) {
			currentNode = node;
		}
	}

	// 处理节点点击
	export function handleNodeClick(node: InternalNode) {
		if (expandOnClickNode && !node.isLeaf) {
			toggleExpand(node);
		}

		if (checkOnClickNode && showCheckbox && !node.isDisabled) {
			toggleCheck(node);
		}

		selectNode(node);
		onNodeClick?.(node.data, node);
	}

	// 初始化树
	function initTree() {
		if (!data || data.length === 0) return;

		isInitializing = true;

		nodeMap.clear();
		rootNodes = buildTree(data, null, 0);

		// 设置默认展开
		if (defaultExpandedKeys.length) {
			for (const key of defaultExpandedKeys) {
				const node = nodeMap.get(key);
				if (node) expandNode(node, false);
			}
		}

		// 设置默认选中
		if (defaultCheckedKeys.length && showCheckbox) {
			for (const key of defaultCheckedKeys) {
				const node = nodeMap.get(key);
				if (node && !node.isDisabled) {
					setChecked(node, true, false, false);
				}
			}
			for (const node of nodeMap.values()) {
				updateParentChecked(node);
			}
		}

		isInitializing = false;
		initialized = true;
	}

	// 对外暴露的方法
	export function getCheckedNodes(): TreeNode[] {
		const checked: TreeNode[] = [];
		for (const node of nodeMap.values()) {
			if (node.checked && !node.isDisabled) {
				checked.push(node.data);
			}
		}
		return checked;
	}

	export function getCheckedKeys(): (string | number)[] {
		const keys: (string | number)[] = [];
		for (const node of nodeMap.values()) {
			if (node.checked && !node.isDisabled) {
				keys.push(node.id);
			}
		}
		return keys;
	}

	export function setCheckedKeys(keys: (string | number)[]) {
		isInitializing = true;
		for (const node of nodeMap.values()) {
			if (!node.isDisabled) {
				node.checked = false;
				node.indeterminate = false;
			}
		}
		for (const key of keys) {
			const node = nodeMap.get(key);
			if (node && !node.isDisabled) {
				setChecked(node, true, false, false);
			}
		}
		for (const node of nodeMap.values()) {
			updateParentChecked(node);
		}
		isInitializing = false;
	}

	export function getNode(key: string | number): InternalNode | undefined {
		return nodeMap.get(key);
	}

	export function getRootNodes(): InternalNode[] {
		return rootNodes;
	}

	// 监听数据变化
	let prevDataJson = $state('');
	$effect(() => {
		const currentJson = JSON.stringify(data);
		if (currentJson !== prevDataJson) {
			prevDataJson = currentJson;
			if (data && data.length > 0) {
				initTree();
			}
		}
	});

	// 初始化
	if (data && data.length > 0 && !initialized) {
		initTree();
	}
</script>

<div class="el-tree {className}" bind:this={treeRef} {...rest}>
	{#each rootNodes as node}
		{#if node.visible}
			<ElTreeNode
				{node}
				{showCheckbox}
				{highlightCurrent}
				{expandOnClickNode}
				{checkOnClickNode}
				{accordion}
				{currentNode}
				onNodeClick={handleNodeClick}
				onNodeExpand={expandNode}
				onNodeCollapse={collapseNode}
				onCheckChange={toggleCheck}
			/>
		{/if}
	{/each}
</div>

<style lang="scss">
	.el-tree {
		position: relative;
		cursor: default;
		background: #fff;
		color: #606266;
		font-size: 14px;
	}
</style>
