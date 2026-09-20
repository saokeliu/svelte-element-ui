<script lang="ts">
	import type { InternalNode } from './ElTree.svelte';

	let {
		node,
		showCheckbox = false,
		highlightCurrent = false,
		expandOnClickNode = true,
		checkOnClickNode = false,
		accordion = false,
		currentNode = null,
		onNodeClick,
		onNodeExpand,
		onNodeCollapse,
		onCheckChange
	} = $props<{
		node: InternalNode;
		showCheckbox?: boolean;
		highlightCurrent?: boolean;
		expandOnClickNode?: boolean;
		checkOnClickNode?: boolean;
		accordion?: boolean;
		currentNode?: InternalNode | null;
		onNodeClick?: (node: InternalNode) => void;
		onNodeExpand?: (node: InternalNode) => void;
		onNodeCollapse?: (node: InternalNode) => void;
		onCheckChange?: (node: InternalNode) => void;
	}>();

	const getExpandIcon = () => {
		if (node.children.length === 0) return '';
		return node.expanded ? 'el-icon-caret-bottom' : 'el-icon-caret-right';
	};

	const getNodeIcon = () => {
		if (node.icon === 'folder') {
			return node.expanded ? 'el-icon-folder-opened' : 'el-icon-folder';
		}
		if (node.icon === 'file') return 'el-icon-document';
		return node.icon || '';
	};

	const getCheckboxClass = () => {
		if (node.isDisabled) return 'is-disabled';
		if (node.checked) return 'is-checked';
		if (node.indeterminate) return 'is-indeterminate';
		return '';
	};

	const handleNodeClick = () => {
		onNodeClick?.(node);
	};

	const handleExpandClick = (e: Event) => {
		e.stopPropagation();
		if (node.expanded) {
			onNodeCollapse?.(node);
		} else {
			if (accordion && node.parent) {
				for (const sibling of node.parent.children) {
					if (sibling !== node && sibling.expanded) {
						onNodeCollapse?.(sibling);
					}
				}
			}
			onNodeExpand?.(node);
		}
	};

	const handleCheckClick = (e: Event) => {
		e.stopPropagation();
		if (!node.isDisabled) {
			onCheckChange?.(node);
		}
	};

	const indentStyle = `padding-left: ${node.level * 20}px;`;
	const isCurrent = highlightCurrent && currentNode?.id === node.id;
	const hasChildren = node.children.length > 0;
</script>

<div class="el-tree-node">
	<div
		class="el-tree-node__content"
		style={indentStyle}
		class:is-current={isCurrent}
		onclick={handleNodeClick}
	>
		{#if hasChildren}
			<span class="el-tree-node__expand-icon {getExpandIcon()}" onclick={handleExpandClick}></span>
		{:else}
			<span class="el-tree-node__expand-icon is-leaf"></span>
		{/if}

		{#if showCheckbox}
			<span class="el-checkbox" onclick={handleCheckClick}>
				<span class="el-checkbox__input {getCheckboxClass()}">
					<span class="el-checkbox__inner"></span>
					<input type="checkbox" class="el-checkbox__original" disabled={node.isDisabled} />
				</span>
			</span>
		{/if}

		{#if getNodeIcon()}
			<span class="el-tree-node__icon {getNodeIcon()}"></span>
		{/if}

		<span class="el-tree-node__label">{node.label}</span>
	</div>

	{#if hasChildren && node.expanded}
		<div class="el-tree-node__children">
			{#each node.children as child}
				<svelte:self
					node={child}
					{showCheckbox}
					{highlightCurrent}
					{expandOnClickNode}
					{checkOnClickNode}
					{accordion}
					currentNode={currentNode}
					onNodeClick={onNodeClick}
					onNodeExpand={onNodeExpand}
					onNodeCollapse={onNodeCollapse}
					onCheckChange={onCheckChange}
				/>
			{/each}
		</div>
	{/if}
</div>

<style lang="scss">
	.el-tree-node {
		white-space: nowrap;
		outline: none;

		.el-tree-node__children {
			overflow: hidden;
		}

		.el-tree-node__content {
			display: flex;
			align-items: center;
			height: 34px;
			cursor: pointer;
			transition: background-color 0.2s;

			&:hover {
				background-color: #f5f7fa;
			}

			&.is-current {
				background-color: #ecf5ff;
			}

			.el-tree-node__expand-icon {
				display: inline-flex;
				align-items: center;
				justify-content: center;
				width: 24px;
				height: 24px;
				font-size: 14px;
				color: #c0c4cc;
				cursor: pointer;
				transition: transform 0.2s;

				&.el-icon-caret-right {
					transform: rotate(0deg);
				}

				&.el-icon-caret-bottom {
					transform: rotate(90deg);
				}

				&.is-leaf {
					cursor: default;
					visibility: hidden;
				}
			}

			.el-tree-node__icon {
				display: inline-flex;
				align-items: center;
				justify-content: center;
				width: 24px;
				height: 24px;
				font-size: 16px;
				color: #909399;

				&.el-icon-folder {
					color: #e6a23c;
				}

				&.el-icon-folder-opened {
					color: #e6a23c;
				}

				&.el-icon-document {
					color: #909399;
				}
			}

			.el-tree-node__label {
				flex: 1;
				font-size: 14px;
				padding-left: 4px;
				overflow: hidden;
				text-overflow: ellipsis;
				white-space: nowrap;
			}
		}
	}

	.el-checkbox {
		display: inline-flex;
		align-items: center;
		position: relative;
		margin-right: 8px;
		cursor: pointer;

		.el-checkbox__input {
			display: inline-flex;
			position: relative;

			.el-checkbox__inner {
				display: inline-block;
				position: relative;
				width: 14px;
				height: 14px;
				border: 1px solid #dcdfe6;
				border-radius: 2px;
				background-color: #fff;
				transition: all 0.2s;

				&::after {
					content: '';
					position: absolute;
					top: 1px;
					left: 4px;
					width: 3px;
					height: 7px;
					border: 1px solid #fff;
					border-top: none;
					border-left: none;
					transform: rotate(45deg) scale(0);
					transition: transform 0.2s;
				}
			}

			&.is-checked .el-checkbox__inner {
				background-color: #409eff;
				border-color: #409eff;

				&::after {
					transform: rotate(45deg) scale(1);
				}
			}

			&.is-indeterminate .el-checkbox__inner {
				background-color: #409eff;
				border-color: #409eff;

				&::after {
					content: '';
					position: absolute;
					top: 50%;
					left: 50%;
					transform: translate(-50%, -50%);
					width: 8px;
					height: 2px;
					border: none;
					background-color: #fff;
				}
			}

			&.is-disabled .el-checkbox__inner {
				background-color: #f5f7fa;
				border-color: #e4e7ed;
				cursor: not-allowed;
			}

			.el-checkbox__original {
				position: absolute;
				opacity: 0;
				width: 0;
				height: 0;
				margin: 0;
				padding: 0;
			}
		}

		&:hover .el-checkbox__inner {
			border-color: #409eff;
		}
	}
</style>