<script lang="ts">
	import DemoBlock from '$lib/component/DemoBlock.svelte';
	import ElUpload from '$lib/element/ElUpload.svelte';
	import ElButton from '$lib/element/ElButton.svelte';

	// 基础上传
	let fileList1 = $state([]);

	// 头像上传
	let avatarUrl = $state('');
	let avatarUploadRef: any;

	// 照片墙
	let pictureList = $state([]);
	let pictureUploadRef: any;

	// 限制文件类型和大小
	function beforeUpload(file: File) {
		const isJPG = file.type === 'image/jpeg' || file.type === 'image/png';
		const isLt2M = file.size / 1024 / 1024 < 2;
		
		if (!isJPG) {
			alert('只能上传 JPG/PNG 格式的图片!');
			return false;
		}
		if (!isLt2M) {
			alert('图片大小不能超过 2MB!');
			return false;
		}
		return true;
	}

	function handleSuccess(response: any, file: File, fileList: any[]) {
		alert('上传成功！');
		console.log('上传成功', response, file);
	}

	function handleError(error: Error, file: File, fileList: any[]) {
		alert('上传失败！');
		console.log('上传失败', error);
	}

	function handleProgress(event: ProgressEvent, file: File, fileList: any[]) {
		console.log('上传进度', event);
	}

	function handleRemove(file: File, fileList: any[]) {
		alert('已移除文件');
		console.log('移除文件', file);
	}

	function handleExceed(files: File[], fileList: any[]) {
		alert('最多只能上传3个文件！');
	}

	// 手动上传
	let manualFileList = $state([]);
	let manualUploadRef: any;

	function submitUpload() {
		manualUploadRef?.submit();
	}
</script>

<div class="upload_container">
	<!-- 基础用法 -->
	<DemoBlock title="基础用法" code={''}>
		<div style="display: flex; flex-direction: column; gap: 16px;">
			<ElUpload
				action="https://jsonplaceholder.typicode.com/posts/"
				onSuccess={handleSuccess}
				onError={handleError}
			>
				<ElButton icon="el-icon-upload">点击上传</ElButton>
				<div slot="tip" style="font-size: 12px; color: #909399; margin-top: 8px;">
					只能上传 jpg/png 文件，且不超过 500kb
				</div>
			</ElUpload>
		</div>
	</DemoBlock>

	<!-- 拖拽上传 -->
	<DemoBlock title="拖拽上传" code={''}>
		<ElUpload
			action="https://jsonplaceholder.typicode.com/posts/"
			drag
			onSuccess={handleSuccess}
			onError={handleError}
		>
			将文件拖到此处，或<em>点击上传</em>
			<div slot="tip" style="font-size: 12px; color: #909399;">
				只能上传 jpg/png 文件，且不超过 500kb
			</div>
		</ElUpload>
	</DemoBlock>

	<!-- 手动上传 -->
	<DemoBlock title="手动上传" code={''}>
		<div style="display: flex; flex-direction: column; gap: 16px;">
			<ElUpload
				bind:this={manualUploadRef}
				action="https://jsonplaceholder.typicode.com/posts/"
				autoUpload={false}
				onChange={(file, fileList) => {
					console.log('文件变化', file, fileList);
				}}
				onSuccess={handleSuccess}
			>
				<ElButton icon="el-icon-upload">选择文件</ElButton>
			</ElUpload>
			<ElButton type="success" onclick={submitUpload}>开始上传</ElButton>
		</div>
	</DemoBlock>

	<!-- 照片墙 -->
	<DemoBlock title="照片墙" code={''}>
		<ElUpload
			bind:this={pictureUploadRef}
			action="https://jsonplaceholder.typicode.com/posts/"
			listType="picture-card"
			onSuccess={handleSuccess}
			onRemove={handleRemove}
		>
			<i class="el-icon-plus"></i>
			<div slot="tip" style="font-size: 12px; color: #909399; margin-top: 8px;">
				只能上传 jpg/png 文件，且不超过 500kb
			</div>
		</ElUpload>
	</DemoBlock>

	<!-- 方形头像上传 -->
	<DemoBlock title="方形头像上传" code={''}>
		<div style="display: flex; flex-direction: column; gap: 16px; align-items: center;">
			<div style="width: 100px; height: 100px; border: 1px solid #e4e7ed; border-radius: 6px; overflow: hidden; background-color: #f5f7fa;">
				{#if avatarUrl}
					<img src={avatarUrl} alt="avatar" style="width: 100%; height: 100%; object-fit: cover;" />
				{:else}
					<div style="width: 100%; height: 100%; display: flex; align-items: center; justify-content: center; color: #c0c4cc;">
						<i class="el-icon-user" style="font-size: 40px;"></i>
					</div>
				{/if}
			</div>
			<ElUpload
				action="https://jsonplaceholder.typicode.com/posts/"
				listType="picture-card"
				showFileList={false}
				shape="square"
				beforeUpload={beforeUpload}
				onSuccess={(response, file) => {
					avatarUrl = URL.createObjectURL(file);
					alert('上传成功！');
				}}
				onRemove={() => {
					avatarUrl = '';
				}}
			>
				<i class="el-icon-plus"></i>
			</ElUpload>
			<div style="font-size: 12px; color: #909399;">
				只能上传 jpg/png 文件，且不超过 2MB
			</div>
		</div>
	</DemoBlock>

	<!-- 圆形头像上传 -->
	<DemoBlock title="圆形头像上传" code={''}>
		<div style="display: flex; flex-direction: column; gap: 16px; align-items: center;">
			<div style="width: 100px; height: 100px; border-radius: 50%; overflow: hidden; background-color: #f5f7fa;">
				{#if avatarUrl}
					<img src={avatarUrl} alt="avatar" style="width: 100%; height: 100%; object-fit: cover;" />
				{:else}
					<div style="width: 100%; height: 100%; display: flex; align-items: center; justify-content: center; color: #c0c4cc;">
						<i class="el-icon-user" style="font-size: 40px;"></i>
					</div>
				{/if}
			</div>
			<ElUpload
				action="https://jsonplaceholder.typicode.com/posts/"
				listType="avatar"
				showFileList={false}
				shape="circle"
				beforeUpload={beforeUpload}
				onSuccess={(response, file) => {
					avatarUrl = URL.createObjectURL(file);
					alert('上传成功！');
				}}
				onRemove={() => {
					avatarUrl = '';
				}}
			>
				<i class="el-icon-plus"></i>
			</ElUpload>
			<div style="font-size: 12px; color: #909399;">
				只能上传 jpg/png 文件，且不超过 2MB
			</div>
		</div>
	</DemoBlock>

	<!-- 限制文件数量 -->
	<DemoBlock title="限制文件数量" code={''}>
		<ElUpload
			action="https://jsonplaceholder.typicode.com/posts/"
			limit={3}
			onExceed={handleExceed}
			onSuccess={handleSuccess}
			onRemove={handleRemove}
		>
			<ElButton icon="el-icon-upload">点击上传</ElButton>
			<div slot="tip" style="font-size: 12px; color: #909399; margin-top: 8px;">
				最多上传 3 个文件
			</div>
		</ElUpload>
	</DemoBlock>

	<!-- 禁用状态 -->
	<DemoBlock title="禁用状态" code={''}>
		<ElUpload
			action="https://jsonplaceholder.typicode.com/posts/"
			disabled
		>
			<ElButton icon="el-icon-upload" disabled>点击上传</ElButton>
		</ElUpload>
	</DemoBlock>
</div>

<style lang="scss">
	.upload_container {
		max-width: 1000px;
		margin: 0 auto;
		display: flex;
		flex-direction: column;
		gap: 20px;
		padding: 20px;
	}
</style>