<script lang="ts">
	import type { Snippet } from 'svelte';
	import hljs from 'highlight.js';
	// 你需要什么语言，就引入什么
	import 'highlight.js/lib/languages/typescript';
	import 'highlight.js/lib/languages/javascript';
	import 'highlight.js/lib/languages/css';
	import 'highlight.js/lib/languages/scss';

	let {
		title = '',
		code = '',
		children,
		description= '',
		language = 'xml' // 默认 xml/html，外部可传
	} = $props<{
		title?: string;
		code?: string;
		description?: string;
		children: Snippet;
		language?: string;
	}>();

	let isCodeVisible = $state(false);
	let isCopied = $state(false);

	const toggleCode = () => {
		isCodeVisible = !isCodeVisible;
	};

	const copyCode = async () => {
		try {
			await navigator.clipboard.writeText(code);
			isCopied = true;
			setTimeout(() => {
				isCopied = false;
			}, 2000);
		} catch (err) {
			console.error('复制失败:', err);
		}
	};

	// 🔥 Highlight.js 高亮（和 Element UI 官方一样）
	let highlightedCode = $derived(hljs.highlight(code, { language }).value);
</script>

<!-- 引入 Highlight.js 主题，Element UI 官方用的是 atom-one-dark -->
<svelte:head>
	<link href="https://cdn.jsdelivr.net/npm/highlight.js@11.9.0/styles/color-brewer.min.css" rel="stylesheet">
</svelte:head>

<div class="demo_block">
	<!-- 1. 效果展示区 -->
	{#if title}
		<div class="demo_title">{title}</div>
	{/if}
	<div class="demo_preview">
		{@render children()}
	</div>

	<!-- 2. 操作栏：展开/收起 + 复制 -->
	<div class="demo_actions">
		<button class="action_btn copy_btn" onclick={copyCode}>
			{isCopied ? '已复制 ✓' : '复制代码'}
		</button>
		<button class="action_btn toggle_btn" onclick={toggleCode}>
			{isCodeVisible ? '隐藏代码' : '显示代码'}
		</button>
	</div>

	<!-- 3. 代码展示区（可折叠 + 高亮） -->
	{#if isCodeVisible}
		<div class="demo_code">
			<pre><code class="hljs language-{language}">{@html highlightedCode}</code></pre>
		</div>
	{/if}
</div>

<style lang="scss" type="text/scss">
	.demo_block {
		border: 1px solid #ebeef5;
		border-radius: 4px;
		overflow: hidden;
		margin: 1rem 0;
	}

	.demo_title {
		padding: 12px 16px;
		background: #fafafa;
		border-bottom: 1px solid #ebeef5;
		font-size: 14px;
		color: #303133;
	}

	.demo_preview {
		padding: 20px;
		background: #fff;
	}

	.demo_actions {
		display: flex;
		justify-content: flex-end;
		gap: 12px;
		padding: 8px 16px;
		background: #fafafa;
		border-top: 1px solid #ebeef5;

		.action_btn {
			padding: 4px 12px;
			border: none;
			border-radius: 4px;
			background: transparent;
			color: #409eff;
			font-size: 14px;
			cursor: pointer;

			&:hover {
				background: #ecf5ff;
			}
		}
	}

	.demo_code {
		background: #fafafa; /* 匹配 atom-one-dark 主题 */
		padding: 16px;
		overflow-x: auto;

		pre {
			margin: 0;
			font-family: 'Fira Code', Consolas, monospace;
			font-size: 13px;
			line-height: 1.5;
		}
	}
</style>
