<script lang="ts">
	import { getContext } from 'svelte';
	import { onMount } from 'svelte';

	interface FileItem extends File {
		uid: string;
		status: 'ready' | 'uploading' | 'success' | 'error';
		progress: number;
		url?: string;
		response?: any;
	}

	let {
		action = '',
		headers = {},
		data = {},
		name = 'file',
		multiple = false,
		accept = '',
		disabled = false,
		limit = 0,
		onExceed,
		beforeUpload,
		onProgress,
		onSuccess,
		onError,
		onChange,
		onRemove,
		showFileList = true,
		listType = 'text',
		drag = false,
		autoUpload = true,
		withCredentials = false,
		timeout = 0,
		shape = 'square',
		class: className = '',
		value = [], // 新增：支持外部传入文件列表（双向绑定）
		defaultFileList = [], // 新增：支持默认文件列表
		children,
		...restProps
	} = $props<{
		action?: string;
		headers?: Record<string, string>;
		data?: Record<string, any>;
		name?: string;
		multiple?: boolean;
		accept?: string;
		disabled?: boolean;
		limit?: number;
		onExceed?: (files: File[], fileList: FileItem[]) => void;
		beforeUpload?: (file: File) => boolean | Promise<boolean>;
		onProgress?: (event: ProgressEvent, file: File, fileList: FileItem[]) => void;
		onSuccess?: (response: any, file: File, fileList: FileItem[]) => void;
		onError?: (error: Error, file: File, fileList: FileItem[]) => void;
		onChange?: (file: File, fileList: FileItem[]) => void;
		onRemove?: (file: File, fileList: FileItem[]) => void;
		showFileList?: boolean;
		listType?: 'text' | 'picture' | 'picture-card' | 'avatar';
		drag?: boolean;
		autoUpload?: boolean;
		withCredentials?: boolean;
		timeout?: number;
		shape?: 'square' | 'circle';
		class?: string;
		value?: FileItem[]; // 新增
		defaultFileList?: FileItem[]; // 新增
		[key: string]: any;
	}>();

	// 从表单上下文获取禁用状态
	const formContext = getContext<{ disabled?: boolean }>('el-form');
	const isFormDisabled = $derived(formContext?.disabled || false);
	const finalDisabled = $derived(disabled || isFormDisabled);

	let fileInput: HTMLInputElement | null = $state(null);
	let fileList = $state<FileItem[]>([]);
	let isDragging = $state(false);
	let uploadRef: HTMLDivElement | null = $state(null);

	// 生成唯一 ID
	function generateUid(): string {
		return Date.now().toString(36) + Math.random().toString(36).substr(2);
	}

	// 初始化文件列表（支持外部传入）
	function initFileList() {
		if (value && value.length > 0) {
			fileList = [...value];
		} else if (defaultFileList && defaultFileList.length > 0 && fileList.length === 0) {
			fileList = [...defaultFileList];
		}
	}

	// 监听外部 value 变化
	$effect(() => {
		if (value && value.length > 0) {
			// 避免重复触发
			if (JSON.stringify(value) !== JSON.stringify(fileList)) {
				fileList = [...value];
			}
		}
	});

	// 上传文件
	async function uploadFile(fileItem: FileItem) {
		if (!action && !autoUpload) return;

		const formData = new FormData();
		formData.append(name, fileItem as Blob);

		if (data) {
			Object.entries(data).forEach(([key, value]) => {
				formData.append(key, String(value));
			});
		}

		fileItem.status = 'uploading';
		fileItem.progress = 0;
		updateFileList();

		const xhr = new XMLHttpRequest();

		xhr.upload.onprogress = (event) => {
			if (event.lengthComputable) {
				const progress = Math.round((event.loaded / event.total) * 100);
				fileItem.progress = progress;
				updateFileList();
				onProgress?.(event, fileItem, fileList);
			}
		};

		xhr.onload = () => {
			if (xhr.status >= 200 && xhr.status < 300) {
				let response;
				try {
					response = JSON.parse(xhr.responseText);
				} catch {
					response = xhr.responseText;
				}
				fileItem.status = 'success';
				fileItem.response = response;
				if (response && response.url) {
					fileItem.url = response.url;
				}
				updateFileList();
				onSuccess?.(response, fileItem, fileList);
			} else {
				fileItem.status = 'error';
				updateFileList();
				onError?.(new Error(`Upload failed with status ${xhr.status}`), fileItem, fileList);
			}
		};

		xhr.onerror = () => {
			fileItem.status = 'error';
			updateFileList();
			onError?.(new Error('Network error'), fileItem, fileList);
		};

		xhr.open('POST', action);

		if (headers && Object.keys(headers).length > 0) {
			Object.entries(headers).forEach(([key, value]) => {
				if (typeof value === 'string') {
					xhr.setRequestHeader(key, value);
				}
			});
		}

		if (withCredentials) {
			xhr.withCredentials = true;
		}

		if (timeout > 0) {
			xhr.timeout = timeout;
		}

		xhr.send(formData);
	}

	// 添加文件
	async function addFiles(files: File[]) {
		let newFiles = [...files];

		if (limit > 0) {
			const remaining = limit - fileList.length;
			if (remaining <= 0) {
				onExceed?.(newFiles, fileList);
				return;
			}
			if (newFiles.length > remaining) {
				onExceed?.(newFiles.slice(remaining), fileList);
				newFiles = newFiles.slice(0, remaining);
			}
		}

		for (const file of newFiles) {
			if (beforeUpload) {
				try {
					const result = await beforeUpload(file);
					if (result === false) continue;
				} catch {
					continue;
				}
			}

			const fileItem = Object.assign(file, {
				uid: generateUid(),
				status: 'ready' as const,
				progress: 0
			}) as FileItem;

			fileList.push(fileItem);

			if (autoUpload) {
				await uploadFile(fileItem);
			}
		}

		updateFileList();

		newFiles.forEach((file) => {
			const fileItem = fileList.find((f) => f.name === file.name && f.size === file.size);
			if (fileItem) {
				onChange?.(fileItem, fileList);
			}
		});
	}

	// 移除文件
	function removeFile(fileItem: FileItem) {
		const index = fileList.findIndex((f) => f.uid === fileItem.uid);
		if (index > -1) {
			fileList.splice(index, 1);
			updateFileList();
			onRemove?.(fileItem, fileList);
		}
	}

	// 重新上传
	function reUpload(fileItem: FileItem) {
		if (fileItem.status === 'error') {
			uploadFile(fileItem);
		}
	}

	// 更新文件列表
	function updateFileList() {
		fileList = [...fileList];
	}

	// 处理文件选择
	async function handleFileChange(e: Event) {
		const target = e.target as HTMLInputElement;
		const files = Array.from(target.files || []);

		if (files.length === 0) return;

		await addFiles(files);
		target.value = '';
	}

	function handleDragEnter(e: DragEvent) {
		e.preventDefault();
		if (!finalDisabled && drag) {
			isDragging = true;
		}
	}

	function handleDragLeave(e: DragEvent) {
		e.preventDefault();
		isDragging = false;
	}

	function handleDragOver(e: DragEvent) {
		e.preventDefault();
	}

	async function handleDrop(e: DragEvent) {
		e.preventDefault();
		isDragging = false;

		if (finalDisabled || !drag) return;

		const files = Array.from(e.dataTransfer?.files || []);
		if (files.length === 0) return;

		await addFiles(files);
	}

	function triggerFileSelect() {
		if (!finalDisabled && fileInput) {
			fileInput.click();
		}
	}

	function submit() {
		fileList.forEach((file) => {
			if (file.status === 'ready') {
				uploadFile(file);
			}
		});
	}

	function clearFiles() {
		fileList = [];
		updateFileList();
	}

	// 设置文件列表（外部调用）
	function setFileList(files: FileItem[]) {
		fileList = [...files];
		updateFileList();
	}

	// 获取文件列表
	function getFileList(): FileItem[] {
		return [...fileList];
	}

	function formatFileSize(bytes: number): string {
		if (bytes === 0) return '0 B';
		const k = 1024;
		const sizes = ['B', 'KB', 'MB', 'GB'];
		const i = Math.floor(Math.log(bytes) / Math.log(k));
		return parseFloat((bytes / Math.pow(k, i)).toFixed(2)) + ' ' + sizes[i];
	}

	// 获取文件图标 - 使用 Element UI 图标
	function getFileIcon(file: FileItem): string {
		const ext = file.name.split('.').pop()?.toLowerCase() || '';
		const iconMap: Record<string, string> = {
			// 图片类
			jpg: 'el-icon-picture',
			jpeg: 'el-icon-picture',
			png: 'el-icon-picture',
			gif: 'el-icon-picture',
			svg: 'el-icon-picture',
			bmp: 'el-icon-picture',
			// 文档类
			pdf: 'el-icon-document',
			doc: 'el-icon-document',
			docx: 'el-icon-document',
			// 表格类
			xls: 'el-icon-s-grid',
			xlsx: 'el-icon-s-grid',
			// 压缩包
			zip: 'el-icon-folder-opened',
			rar: 'el-icon-folder-opened',
			'7z': 'el-icon-folder-opened',
			// 音频
			mp3: 'el-icon-headset',
			wav: 'el-icon-headset',
			flac: 'el-icon-headset',
			// 视频
			mp4: 'el-icon-video-camera',
			avi: 'el-icon-video-camera',
			mov: 'el-icon-video-camera',
			// 文本
			txt: 'el-icon-edit-outline',
			// 代码
			js: 'el-icon-edit-outline',
			ts: 'el-icon-edit-outline',
			html: 'el-icon-edit-outline',
			css: 'el-icon-edit-outline',
			json: 'el-icon-edit-outline',
			// 默认
			default: 'el-icon-document'
		};
		return iconMap[ext] || iconMap.default;
	}

	// 初始化
	initFileList();

	// 导出方法供外部调用
	export { submit, clearFiles, setFileList, getFileList };
</script>

<!-- svelte-ignore a11y_click_events_have_key_events -->
<!-- svelte-ignore a11y_no_static_element_interactions -->
<div
	class={[
		'el-upload',
		`el-upload--${listType}`,
		drag ? 'el-upload--drag' : '',
		finalDisabled ? 'is-disabled' : '',
		className
	]
		.filter(Boolean)
		.join(' ')}
	bind:this={uploadRef}
	{...restProps}
>
	<input
		bind:this={fileInput}
		type="file"
		class="el-upload__input"
		{accept}
		{multiple}
		disabled={finalDisabled}
		onchange={handleFileChange}
	/>

	{#if drag}
		<div
			class={['el-upload__drag', isDragging ? 'is-dragover' : ''].filter(Boolean).join(' ')}
			onclick={(e) => e.stopPropagation()}
			ondragenter={handleDragEnter}
			ondragleave={handleDragLeave}
			ondragover={handleDragOver}
			ondrop={handleDrop}
		>
			<i class="el-icon-upload"></i>
			<div class="el-upload__text">
				将文件拖到此处，或<em>点击上传</em>
			</div>
			{#if children}
				<div class="el-upload__tip">
					{@render children?.()}
				</div>
			{/if}
		</div>
	{:else if (listType === 'picture-card' || listType === 'avatar') && !showFileList}
		<!-- 头像上传模式：支持圆形和方形 -->
		<div
			class={['el-upload__picture-card-trigger', shape === 'circle' ? 'is-circle' : '']
				.filter(Boolean)
				.join(' ')}
			onclick={triggerFileSelect}
		>
			{#if fileList.length > 0 && fileList[0].status === 'success'}
				<img
					src={fileList[0].url || URL.createObjectURL(fileList[0])}
					class="el-upload__picture-card-img"
					alt="preview"
				/>
				<div class="el-upload__mask">
					<span class="el-upload__actions">
						<i
							class="el-icon-delete"
							onclick={(e) => {
								e.stopPropagation();
								removeFile(fileList[0]);
							}}
						></i>
					</span>
				</div>
			{:else}
				<i class="el-icon-plus avatar-uploader-icon"></i>
			{/if}
		</div>
		{#if children}
			<div class="el-upload__tip">
				{@render children?.()}
			</div>
		{/if}
	{:else if listType === 'picture-card'}
		<div class="el-upload__picture-card-wrapper" onclick={triggerFileSelect}>
			<i class="el-icon-plus"></i>
		</div>
	{:else}
		<button
			type="button"
			class="el-button el-button--default"
			disabled={finalDisabled}
			onclick={triggerFileSelect}
		>
			<i class="el-icon-upload"></i>
			<span>点击上传</span>
		</button>
		{#if children}
			<div class="el-upload__tip">
				{@render children?.()}
			</div>
		{/if}
	{/if}

	{#if showFileList && listType !== 'picture-card' && fileList.length > 0}
		<div class="el-upload__files">
			{#each fileList as file, index (file.uid)}
				<div class={['el-upload__file', `el-upload__file--${listType}`].filter(Boolean).join(' ')}>
					{#if listType === 'picture'}
						<div class="el-upload__picture">
							<img src={file.url || URL.createObjectURL(file)} alt={file.name} />
							<span class="el-upload__file-name">{file.name}</span>
							<i class="el-icon-delete" onclick={() => removeFile(file)}></i>
						</div>
					{:else}
						<div class="el-upload__file-info">
							<span class="el-upload__file-icon">
								<i class={getFileIcon(file)}></i>
							</span>
							<span class="el-upload__file-name">{file.name}</span>
							<span class="el-upload__file-size">{formatFileSize(file.size)}</span>
							{#if file.status === 'uploading'}
								<!-- <div class="el-upload__progress">{file.progress}%</div> -->
							{:else if file.status === 'error'}
								<i class="el-icon-refresh-right" onclick={() => reUpload(file)}></i>
							{/if}
							<i class="el-icon-delete" onclick={() => removeFile(file)}></i>
						</div>
					{/if}
				</div>
			{/each}
		</div>
	{/if}
</div>

<style lang="scss">
	.el-upload {
		display: inline-block;
		position: relative;

		&__input {
			display: none;
		}

		&__drag {
			border: 1px dashed #d9d9d9;
			border-radius: 6px;
			background-color: #fafafa;
			text-align: center;
			cursor: pointer;
			padding: 40px 20px;
			transition: border-color 0.3s;

			&:hover {
				border-color: #409eff;
			}

			&.is-dragover {
				border-color: #409eff;
				background-color: #ecf5ff;
			}

			.el-icon-upload {
				font-size: 67px;
				color: #c0c4cc;
				margin-bottom: 16px;
			}

			.el-upload__text {
				color: #606266;
				font-size: 14px;

				em {
					color: #409eff;
					font-style: normal;
				}
			}
		}

		&__tip {
			font-size: 12px;
			color: #909399;
			margin-top: 8px;
		}

		// 错误状态 - 由父级 ElFormItem 的 .is-error 类控制
		:global(.el_form_item.is_error) &__drag,
		:global(.el_form_item.is_error) &__picture-card-trigger,
		:global(.el_form_item.is_error) &__picture-card-wrapper {
			border-color: #f56c6c !important;
		}

		// 头像上传模式
		&__picture-card-trigger {
			position: relative;
			width: 100%;
			height: 100%;
			border: 1px dashed #d9d9d9;
			border-radius: 6px;
			background-color: #fafafa;
			cursor: pointer;
			display: flex;
			align-items: center;
			justify-content: center;
			overflow: hidden;
			transition: border-color 0.3s;
			box-sizing: border-box;

			&:hover {
				border-color: #409eff;
			}

			// 圆形头像样式
			&.is-circle {
				border-radius: 50%;

				.el-upload__picture-card-img {
					border-radius: 50%;
				}

				.el-upload__mask {
					border-radius: 50%;
				}
			}

			.avatar-uploader-icon {
				font-size: 28px;
				color: #8c939d;
			}

			.el-upload__picture-card-img {
				width: 100%;
				height: 100%;
				object-fit: cover;
				object-position: center;
				display: block;
			}

			.el-upload__mask {
				position: absolute;
				top: 0;
				left: 0;
				width: 100%;
				height: 100%;
				background-color: rgba(0, 0, 0, 0.5);
				display: flex;
				align-items: center;
				justify-content: center;
				opacity: 0;
				transition: opacity 0.3s;
				z-index: 10;
				box-sizing: border-box;

				&:hover {
					opacity: 1;
				}

				.el-upload__actions {
					display: flex;
					align-items: center;
					justify-content: center;

					i {
						font-size: 24px;
						color: #fff;
						cursor: pointer;

						&:hover {
							color: #409eff;
						}
					}
				}
			}
		}

		// 照片墙模式（多图）
		&__picture-card-wrapper {
			width: 100%;
			height: 100%;
			border: 1px dashed #d9d9d9;
			border-radius: 6px;
			background-color: #fafafa;
			cursor: pointer;
			display: flex;
			align-items: center;
			justify-content: center;

			i {
				font-size: 28px;
				color: #8c939d;
			}
		}

		&.is-disabled {
			.el-upload__drag,
			.el-upload__picture-card-trigger,
			.el-upload__picture-card-wrapper {
				cursor: not-allowed;
				background-color: #f5f7fa;
			}
			button {
				cursor: not-allowed;
			}
		}
	}

	.el-upload__file-info {
		font-size: 12px;
		display: flex;
		align-items: center;
		justify-content: center;

		.el-upload__file-name {
			color: #606266;
			display: block;
			margin-right: 40px;
			overflow: hidden;
			padding-left: 4px;
			text-overflow: ellipsis;
			transition: color 0.3s;
			white-space: nowrap;
		}
		.el-upload__file-icon {
			i {
				font-size: 12px;
				color: #909399;
			}
		}

		.el-upload__file-size {
			margin-right: 20px;
		}
	}

	.el-upload--avatar {
		background-color: #fbfdff;
		border: 1px dashed #c0ccda;
		border-radius: 50%;
		-webkit-box-sizing: border-box;
		box-sizing: border-box;
		width: 148px;
		height: 148px;
		cursor: pointer;
		line-height: 146px;
		vertical-align: top;

		// 错误状态 - 由父级 ElFormItem 的 .is-error 类控制
		:global(.el_form_item.is_error) & {
			border-color: #f56c6c !important;
		}
	}
</style>
