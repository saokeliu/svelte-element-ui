<script lang="ts">
	import DemoBlock from '$lib/component/DemoBlock.svelte';
	import ElRow from '$lib/element/ElRow.svelte';
	import ElCol from '$lib/element/ElCol.svelte';

	const rowDemoCode = `
		<ElRow>
			<ElCol span={24}><div class="grid-content bg-purple-dark"></div></ElCol>
		</ElRow>
		<ElRow gutter={20}>
			<ElCol span={12}><div class="grid-content bg-purple"></div></ElCol>
			<ElCol span={12}><div class="grid-content bg-purple-light"></div></ElCol>
		</ElRow>

		<ElRow gutter={20}>
			<ElCol span={8}><div class="grid-content bg-purple"></div></ElCol>
			<ElCol span={8}><div class="grid-content bg-purple-light"></div></ElCol>
			<ElCol span={8}><div class="grid-content bg-purple"></div></ElCol>
		</ElRow>

		<ElRow gutter={20}>
			<ElCol span={6}><div class="grid-content bg-purple"></div></ElCol>
			<ElCol span={6}><div class="grid-content bg-purple-light"></div></ElCol>
			<ElCol span={6}><div class="grid-content bg-purple"></div></ElCol>
			<ElCol span={6}><div class="grid-content bg-purple-light"></div></ElCol>
		</ElRow>

		<ElRow gutter={20}>
			<ElCol span={4}><div class="grid-content bg-purple"></div></ElCol>
			<ElCol span={4}><div class="grid-content bg-purple-light"></div></ElCol>
			<ElCol span={4}><div class="grid-content bg-purple"></div></ElCol>
			<ElCol span={4}><div class="grid-content bg-purple-light"></div></ElCol>
			<ElCol span={4}><div class="grid-content bg-purple"></div></ElCol>
			<ElCol span={4}><div class="grid-content bg-purple-light"></div></ElCol>
		</ElRow>
	`;
</script>

<div class="case_container">
	<DemoBlock title="Flex 布局栅格" code={rowDemoCode}>
		<div class="case_content">
			<ElRow>
				<ElCol span={24}><div class="grid-content bg-purple-dark"></div></ElCol>
			</ElRow>
			<ElRow gutter={20}>
				<ElCol span={12}><div class="grid-content bg-purple"></div></ElCol>
				<ElCol span={12}><div class="grid-content bg-purple-light"></div></ElCol>
			</ElRow>

			<ElRow gutter={20}>
				<ElCol span={8}><div class="grid-content bg-purple"></div></ElCol>
				<ElCol span={8}><div class="grid-content bg-purple-light"></div></ElCol>
				<ElCol span={8}><div class="grid-content bg-purple"></div></ElCol>
			</ElRow>

			<ElRow gutter={20}>
				<ElCol span={6}><div class="grid-content bg-purple"></div></ElCol>
				<ElCol span={6}><div class="grid-content bg-purple-light"></div></ElCol>
				<ElCol span={6}><div class="grid-content bg-purple"></div></ElCol>
				<ElCol span={6}><div class="grid-content bg-purple-light"></div></ElCol>
			</ElRow>

			<ElRow gutter={20}>
				<ElCol span={4}><div class="grid-content bg-purple"></div></ElCol>
				<ElCol span={4}><div class="grid-content bg-purple-light"></div></ElCol>
				<ElCol span={4}><div class="grid-content bg-purple"></div></ElCol>
				<ElCol span={4}><div class="grid-content bg-purple-light"></div></ElCol>
				<ElCol span={4}><div class="grid-content bg-purple"></div></ElCol>
				<ElCol span={4}><div class="grid-content bg-purple-light"></div></ElCol>
			</ElRow>
		</div>
	</DemoBlock>
</div>

<style lang="scss" type="text/scss">
	.case_container {
		max-width: 800px;
		margin: 0 auto;
	}

	.case_content {
		display: flex;
		flex-direction: column;
		gap: 0.5rem;
	}

	.grid-content {
		height: 36px;
		border-radius: 4px;
		background: #667eea;
	}
	.bg-purple-dark {
		background: #99a9bf;
	}
	.bg-purple {
		background: #d3dce6;
	}
	.bg-purple-light {
		background: #e5e9f2;
	}
	.grid-content {
		border-radius: 4px;
		min-height: 36px;
	}
</style>
