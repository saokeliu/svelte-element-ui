<script lang="ts">
	import { getContext } from "svelte";

	let {
		value = $bindable(),
		options = [],
		placeholder = "请选择",
		disabled = false,
		size: propSize,
		clearable = false,
		filterable = false,
		multiple = false,
		onChange,
		class: className = "",
		width = "", 
		...restProps
	} = $props<{
		value?: string | string[];
		options?: { label: string; value: string; disabled?: boolean }[];
		placeholder?: string;
		disabled?: boolean;
		size?: "large" | "medium" | "small" | "mini";
		clearable?: boolean;
		filterable?: boolean;
		multiple?: boolean;
		onChange?: (value: string | string[], oldValue?: string | string[]) => void;
		width?: string;
		class?: string;
		[key: string]: any;
	}>();

	// 从表单上下文获取尺寸和禁用状态
	const formContext = getContext<{ size?: string; disabled?: boolean }>("el-form");

	// 优先使用组件自身的 size，否则使用表单的 size，默认 medium
	const size = $derived(propSize || formContext?.size || "medium");
	const isFormDisabled = $derived(formContext?.disabled || false);
	const finalDisabled = $derived(disabled || isFormDisabled);

	// ✅ 安全地获取当前值，处理 undefined
	const getSafeValue = () => {
		if (multiple) {
			return Array.isArray(value) ? value : [];
		}
		return value ?? "";
	};

	let dropdownOpen = $state(false);
	let selectRef: HTMLDivElement | null = $state(null);
	let dropdownRef: HTMLDivElement | null = $state(null);
	let searchInput = $state("");
	let dropdownStyleString = $state("");
	let previousValue = $state(getSafeValue());

	// 筛选后的选项
	let filteredOptions = $derived(() => {
		if (!filterable || !searchInput) return options;
		return options.filter((opt: any) =>
			opt.label.toLowerCase().includes(searchInput.toLowerCase()),
		);
	});

	// 当前选中的标签
	let selectedLabel = $derived(() => {
		const currentValue = getSafeValue();
		if (multiple && Array.isArray(currentValue)) {
			return currentValue.map((v) => options.find((opt: any) => opt.value === v)?.label || v);
		}
		const selected = options.find((opt: any) => opt.value === currentValue);
		return selected?.label || "";
	});

	// 计算下拉框位置（函数保持不变）
	function calculateDropdownPosition(): { top: number; left: number; minWidth: number } {
		// ... 保持原有代码不变 ...
		if (selectRef) {
			const rect = selectRef.getBoundingClientRect();
			const filterHeight = filterable ? 52 : 0;
			const optionHeight = 36;
			const maxOptionsHeight = 200;
			const optionsHeight = Math.min(
				filteredOptions().length * optionHeight,
				maxOptionsHeight,
			);
			const dropdownHeight = filterHeight + optionsHeight + 8;
			const adjustedDropdownHeight = Math.min(dropdownHeight, 274);
			const viewportHeight = window.innerHeight;
			const spaceBelow = viewportHeight - rect.bottom;
			const spaceAbove = rect.top;

			let top: number;
			let left: number = rect.left;

			if (spaceBelow >= adjustedDropdownHeight) {
				top = rect.bottom + 4;
			} else if (spaceAbove >= adjustedDropdownHeight) {
				top = rect.top - adjustedDropdownHeight - 4;
			} else {
				if (spaceBelow >= spaceAbove) {
					top = rect.bottom + 4;
				} else {
					top = rect.top - adjustedDropdownHeight - 4;
				}
			}

			if (left + rect.width > window.innerWidth) {
				left = window.innerWidth - rect.width - 10;
			}
			if (left < 0) {
				left = 10;
			}

			return {
				top: Math.max(4, top),
				left: Math.max(4, left),
				minWidth: rect.width,
			};
		}
		return { top: 0, left: 0, minWidth: 0 };
	}

	function updateDropdownStyle() {
		const { top, left, minWidth } = calculateDropdownPosition();
		dropdownStyleString = `position: fixed; top: ${top}px; left: ${left}px; min-width: ${minWidth}px; z-index: 9999;`;
	}

	function toggleDropdown() {
		if (!finalDisabled) {
			if (!dropdownOpen) {
				updateDropdownStyle();
				dropdownOpen = true;
			} else {
				dropdownOpen = false;
				searchInput = "";
			}
		}
	}

	function emitChange(newValue: string | string[], oldValue: string | string[]) {
		if (onChange && JSON.stringify(newValue) !== JSON.stringify(oldValue)) {
			onChange(newValue, oldValue);
		}
	}

	function selectOption(opt: { label: string; value: string; disabled?: boolean }) {
		if (opt.disabled) return;

		const oldValue = getSafeValue();
		let newValue: string | string[];

		if (multiple) {
			const currentArray = Array.isArray(value) ? value : [];
			if (currentArray.includes(opt.value)) {
				newValue = currentArray.filter((v) => v !== opt.value);
			} else {
				newValue = [...currentArray, opt.value];
			}
			value = newValue;
			emitChange(newValue, oldValue);
		} else {
			newValue = opt.value;
			value = newValue;
			dropdownOpen = false;
			searchInput = "";
			emitChange(newValue, oldValue);
		}
	}

	function clearValue(e: Event) {
		e.stopPropagation();
		const oldValue = getSafeValue();
		let newValue: string | string[];

		if (multiple) {
			newValue = [];
		} else {
			newValue = "";
		}
		value = newValue;
		emitChange(newValue, oldValue);
	}

	function removeTag(tagValue: string, e: Event) {
		e.stopPropagation();
		if (Array.isArray(value)) {
			const oldValue = [...value];
			const newValue = value.filter((v) => v !== tagValue);
			value = newValue;
			emitChange(newValue, oldValue);
		}
	}

	function handleClickOutside(e: MouseEvent) {
		if (
			selectRef &&
			!selectRef.contains(e.target as Node) &&
			dropdownRef &&
			!dropdownRef.contains(e.target as Node)
		) {
			dropdownOpen = false;
			searchInput = "";
		}
	}

	$effect(() => {
		if (dropdownOpen) {
			const handleUpdate = () => updateDropdownStyle();
			window.addEventListener("scroll", handleUpdate, true);
			window.addEventListener("resize", handleUpdate);
			document.addEventListener("click", handleClickOutside);

			return () => {
				window.removeEventListener("scroll", handleUpdate, true);
				window.removeEventListener("resize", handleUpdate);
				document.removeEventListener("click", handleClickOutside);
			};
		}
	});
</script>

<!-- svelte-ignore a11y_click_events_have_key_events -->
<!-- svelte-ignore a11y_no_static_element_interactions -->
<!-- svelte-ignore a11y_no_noninteractive_element_interactions -->
<div
	class={["el_select", `el_select_${size}`, dropdownOpen ? "is_focus" : "", className]
		.filter(Boolean)
		.join(" ")}
	style:width={width ? width : '100%'}
	bind:this={selectRef}
	{...restProps}
>
	<div class="el_select_inner" class:is_disabled={finalDisabled} onclick={toggleDropdown}>
		{#if multiple && Array.isArray(value) && value.length > 0}
			<div class="el_select_tags">
				{#each value as tagValue}
					<span class="el_select_tag">
						{options.find((opt: any) => opt.value === tagValue)?.label || tagValue}
						<i
							class="el_select_tag_close el-icon-close"
							onclick={(e) => removeTag(tagValue, e)}
						></i>
					</span>
				{/each}
			</div>
		{:else if selectedLabel() && !multiple}
			<span class="el_select_selected">{selectedLabel()}</span>
		{:else}
			<span class="el_select_placeholder">{placeholder}</span>
		{/if}

		<span class="el_select_suffix">
			{#if clearable && getSafeValue() && (!multiple || (Array.isArray(value) && value.length > 0)) && !finalDisabled}
				<i class="el_select_clear el-icon-circle-close" onclick={clearValue}></i>
			{/if}
			<span class="el_select_arrow" class:is_reverse={dropdownOpen}>
				<i class="el-icon-arrow-down"></i>
			</span>
		</span>
	</div>

	{#if dropdownOpen && !finalDisabled}
		<div class="el_select_dropdown" style={dropdownStyleString} bind:this={dropdownRef}>
			{#if filterable}
				<div class="el_select_filter">
					<i class="el-icon-search el_select_filter_icon"></i>
					<!-- svelte-ignore a11y_autofocus -->
					<input
						type="text"
						class="el_select_filter_input"
						placeholder="搜索"
						bind:value={searchInput}
						autofocus
					/>
				</div>
			{/if}
			<ul class="el_select_dropdown_list">
				{#each filteredOptions() as opt}
					<li
						class="el_select_option"
						class:is_selected={!multiple && getSafeValue() === opt.value}
						class:is_multiple_selected={multiple &&
							Array.isArray(value) &&
							value.includes(opt.value)}
						class:is_disabled={opt.disabled}
						onclick={() => selectOption(opt)}
					>
						{#if multiple}
							<span class="el_select_option_checkbox">
								<span class="checkbox_inner">
									{#if Array.isArray(value) && value.includes(opt.value)}
										<i class="checkbox_checked el-icon-check"></i>
									{/if}
								</span>
							</span>
						{/if}
						<span class="el_select_option_label">{opt.label}</span>
						{#if !multiple && getSafeValue() === opt.value}
							<i class="el_select_option_check el-icon-check"></i>
						{/if}
					</li>
				{:else}
					<li class="el_select_option_empty">暂无数据</li>
				{/each}
			</ul>
		</div>
	{/if}
</div>

<style lang="scss">
	.el_select {
		position: relative;
		display: inline-block;
		// width: 100%;

		&_large {
			.el_select_inner {
				min-height: 40px;
				font-size: 16px;
			}
			.el_select_tag {
				padding: 4px 8px;
				font-size: 14px;
			}
		}

		&_medium {
			.el_select_inner {
				min-height: 36px;
				font-size: 14px;
			}
			.el_select_tag {
				padding: 2px 6px;
				font-size: 12px;
			}
		}

		&_small {
			.el_select_inner {
				min-height: 32px;
				font-size: 13px;
			}
			.el_select_tag {
				padding: 1px 5px;
				font-size: 12px;
			}
		}

		&_mini {
			.el_select_inner {
				min-height: 28px;
				font-size: 12px;
			}
			.el_select_tag {
				padding: 0px 4px;
				font-size: 11px;
			}
		}

		&.is_focus {
			.el_select_inner {
				border-color: #409eff;
			}
		}

		.el_select_inner {
			position: relative;
			display: flex;
			align-items: center;
			flex-wrap: wrap;
			gap: 4px;
			padding: 4px 30px 4px 12px;
			border: 1px solid #dcdfe6;
			border-radius: 4px;
			background-color: #fff;
			cursor: pointer;
			transition: border-color 0.2s;

			&:hover:not(.is_disabled) {
				border-color: #c0c4cc;
			}

			&.is_disabled {
				background-color: #f5f7fa;
				border-color: #e4e7ed;
				color: #c0c4cc;
				cursor: not-allowed;
			}

			.el_select_tags {
				display: flex;
				flex-wrap: wrap;
				gap: 4px;
				flex: 1;
			}

			.el_select_tag {
				display: inline-flex;
				align-items: center;
				gap: 4px;
				background-color: #f0f2f5;
				border-radius: 4px;
				color: #606266;

				.el_select_tag_close {
					cursor: pointer;
					font-style: normal;
					font-size: 12px;

					&:hover {
						color: #409eff;
					}
				}
			}

			.el_select_selected {
				flex: 1;
				color: #606266;
			}

			.el_select_placeholder {
				flex: 1;
				color: #c0c4cc;
			}

			.el_select_suffix {
				position: absolute;
				right: 10px;
				top: 50%;
				transform: translateY(-50%);
				display: flex;
				align-items: center;
				color: #c0c4cc;
				gap: 4px;

				.el_select_clear {
					cursor: pointer;
					font-style: normal;
					font-size: 14px;

					&:hover {
						color: #909399;
					}
				}

				.el_select_arrow {
					display: flex;
					align-items: center;
					transition: transform 0.2s;

					i {
						font-size: 12px;
					}

					&.is_reverse {
						transform: rotate(180deg);
					}
				}
			}
		}

		.el_select_dropdown {
			position: fixed;
			margin: 0;
			padding: 4px 0;
			background: #fff;
			border: 1px solid #e4e7ed;
			border-radius: 4px;
			box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.1);
			max-height: 274px;
			overflow: hidden;
			display: flex;
			flex-direction: column;

			.el_select_filter {
				padding: 8px 12px;
				border-bottom: 1px solid #e4e7ed;
				position: relative;

				.el_select_filter_icon {
					position: absolute;
					left: 20px;
					top: 50%;
					transform: translateY(-50%);
					color: #c0c4cc;
					font-size: 14px;
				}

				.el_select_filter_input {
					width: 100%;
					padding: 6px 10px 6px 32px;
					border: 1px solid #dcdfe6;
					border-radius: 4px;
					outline: none;
					font-size: 13px;
					box-sizing: border-box;
					transition: all 0.2s ease;

					&:focus {
						border-color: #409eff;
					}

					&::placeholder {
						color: #c0c4cc;
						font-size: 12px;
					}
				}
			}

			.el_select_dropdown_list {
				list-style: none;
				margin: 0;
				padding: 0;
				max-height: 200px;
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

				.el_select_option {
					display: flex;
					align-items: center;
					padding: 8px 12px;
					cursor: pointer;
					font-size: 14px;
					color: #606266;
					transition: background-color 0.2s;

					&:hover {
						background-color: #f5f7fa;
					}

					&.is_selected {
						color: #409eff;
						background-color: #ecf5ff;
					}

					&.is_multiple_selected {
						background-color: #ecf5ff;

						.el_select_option_label {
							color: #409eff;
						}
					}

					&.is_disabled {
						color: #c0c4cc;
						cursor: not-allowed;

						&:hover {
							background-color: transparent;
						}
					}

					.el_select_option_checkbox {
						margin-right: 8px;

						.checkbox_inner {
							display: inline-flex;
							align-items: center;
							justify-content: center;
							width: 14px;
							height: 14px;
							border: 1px solid #dcdfe6;
							border-radius: 2px;
							background-color: #fff;
							transition: all 0.2s;

							.checkbox_checked {
								font-style: normal;
								font-size: 12px;
								color: #409eff;
							}
						}
					}

					&:hover .checkbox_inner {
						border-color: #409eff;
					}

					.el_select_option_label {
						flex: 1;
					}

					.el_select_option_check {
						font-style: normal;
						color: #409eff;
						font-size: 12px;
					}
				}

				.el_select_option_empty {
					padding: 32px 12px;
					text-align: center;
					color: #c0c4cc;
					font-size: 14px;
				}
			}
		}
	}
</style>
