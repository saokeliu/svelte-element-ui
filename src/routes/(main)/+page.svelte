<script lang="ts">
	import { goto } from '$app/navigation';

	const handleGo = (e: any) => {
		goto(`/${e}`);
	};
</script>

<div>
	<span>main</span>
	<span onclick={() => handleGo('case')}>case</span>
	<span onclick={() => handleGo('table')}>table</span>
	<span onclick={() => handleGo('pagination')}>pagination</span>
	<span onclick={() => handleGo('loading')}>loading</span>
	<span onclick={() => handleGo('input')}>input</span>
	<span onclick={() => handleGo('select')}>select</span>
	<span onclick={() => handleGo('from')}>from</span>
	<span onclick={() => handleGo('radio')}>radio</span>
	<span onclick={() => handleGo('checkbox')}>checkbox</span>
	<span onclick={() => handleGo('switch')}>switch</span>
	<span onclick={() => handleGo('button')}>button</span>
	<span onclick={() => handleGo('tooltip')}>tooltip</span>
	<span onclick={() => handleGo('popconfirm')}>popconfirm</span>
	<span onclick={() => handleGo('upload')}>upload</span>
	<span onclick={() => handleGo('popover')}>popover</span>
	<span onclick={() => handleGo('tree')}>tree</span>
</div>

<style lang="scss" type="text/scss">
</style>
