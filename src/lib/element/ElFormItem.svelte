<script lang="ts">
	import { getContext } from "svelte";
	import { onMount } from "svelte";

	let {
		label = "",
		prop = "",
		required = false,
		rules: itemRules = [],
		labelWidth = "",
		class: className = "",
		children,
		...restProps
	} = $props<{
		label?: string;
		prop?: string;
		required?: boolean;
		rules?: any[];
		labelWidth?: string;
		class?: string;
		[key: string]: any;
	}>();

	const formContext = getContext<{
		model: Record<string, any>;
		disabled?: boolean;
		size?: string;
		labelWidth?: string;
		labelPosition?: string;
		inline?: boolean;
		validateStatus: Record<string, { status: string; message: string }>;
		rules?: Record<string, any[]>;
		validateField: (prop: string, trigger?: string) => Promise<boolean>;
		clearValidate?: (props?: string[]) => void;
		registerItem: (prop: string, itemRef: any) => void;
		unregisterItem: (prop: string) => void;
	}>("el-form");

	let itemRef: HTMLDivElement | null = $state(null);
	let contentRef: HTMLDivElement | null = $state(null);
	let debounceTimer: ReturnType<typeof setTimeout> | null = $state(null);

	const finalLabelWidth = $derived(labelWidth || formContext?.labelWidth || "80px");
	const isFormDisabled = $derived(formContext?.disabled || false);
	const labelPosition = $derived(formContext?.labelPosition || "right");

	const fieldValidateStatus = $derived(
		prop && formContext?.validateStatus[prop] ? formContext.validateStatus[prop].status : "",
	);
	const errorMessage = $derived(
		prop && formContext?.validateStatus[prop] ? formContext.validateStatus[prop].message : "",
	);

	const validateStatus = $derived(fieldValidateStatus as "success" | "error" | "validating" | "");

	// 获取字段的所有规则
	const allRules = $derived(() => {
		const globalRules = prop ? formContext?.rules?.[prop] || [] : [];
		return [...globalRules, ...itemRules];
	});

	// 检查是否有 blur 触发的规则
	const hasBlurTrigger = $derived(() => {
		return allRules().some((rule: any) => {
			if (!rule.trigger) return false;
			if (Array.isArray(rule.trigger)) return rule.trigger.includes("blur");
			return rule.trigger === "blur";
		});
	});

	// 检查是否有 change 触发的规则
	const hasChangeTrigger = $derived(() => {
		return allRules().some((rule: any) => {
			if (!rule.trigger) return false;
			if (Array.isArray(rule.trigger)) return rule.trigger.includes("change");
			return rule.trigger === "change";
		});
	});

	let previousValue = $state<any>(undefined);
	let isInitialized = $state(false);

	// 直接监听 model 变化 - 这是最可靠的方式
	$effect(() => {
		const model = formContext?.model;
		const currentValue = prop ? model?.[prop] : undefined;

		if (!isInitialized) {
			previousValue = currentValue;
			isInitialized = true;
			return;
		}

		if (previousValue === currentValue) {
			return;
		}

		previousValue = currentValue;

		console.log("model value changed:", prop, currentValue);

		if (!isFormDisabled && prop && formContext && hasChangeTrigger()) {
			console.log("触发 change 验证:", prop);
			// 直接调用，不使用 setTimeout
			formContext.validateField(prop, "change");
		}
	});

	// 处理 blur 事件
	function handleBlur() {
		if (!isFormDisabled && prop && formContext && hasBlurTrigger()) {
			formContext.validateField(prop, "blur");
		}
	}

	// 监听子组件的事件（仅用于 blur）
	$effect(() => {
		if (!contentRef || !prop || isFormDisabled) return;

		const inputs = contentRef.querySelectorAll("input, textarea, .el_select_inner");
		if (!inputs || inputs.length === 0) return;

		inputs.forEach((el: any, idx: number) => {
			if (!el.id) {
				const generatedId = `el_form_${prop}` + (idx > 0 ? `_${idx}` : "");
				try {
					el.id = generatedId;
				} catch (e) {
					el.setAttribute && el.setAttribute("id", generatedId);
				}
			}
		});

		const firstInput = inputs[0];
		const handleBlurEvent = () => handleBlur();

		firstInput.addEventListener("blur", handleBlurEvent);

		return () => {
			firstInput.removeEventListener("blur", handleBlurEvent);
		};
	});

	// 动态设置子组件的 disabled 属性
	$effect(() => {
		if (!contentRef) return;

		const inputs = contentRef.querySelectorAll("input, textarea, .el_select_inner");
		inputs.forEach((input: any) => {
			if (isFormDisabled) {
				input.setAttribute("disabled", "disabled");
				if (input.classList?.contains("el_select_inner")) {
					input.style.backgroundColor = "#f5f7fa";
					input.style.cursor = "not-allowed";
				}
			} else {
				input.removeAttribute("disabled");
				if (input.classList?.contains("el_select_inner")) {
					input.style.backgroundColor = "";
					input.style.cursor = "pointer";
				}
			}
		});
	});

	export async function validate() {
		if (isFormDisabled) return true;
		if (!prop || !formContext) return true;
		const result = await formContext.validateField(prop);
		return result;
	}

	export function clearValidate() {
		if (prop && formContext?.clearValidate) {
			formContext.clearValidate([prop]);
		}
	}

	onMount(() => {
		if (prop && formContext) {
			formContext.registerItem(prop, itemRef);
		}
		return () => {
			if (prop && formContext) {
				formContext.unregisterItem(prop);
			}
		};
	});
</script>

<div
	class={[
		"el_form_item",
		`el_form_item_label_${labelPosition}`,
		validateStatus ? `is_${validateStatus}` : "",
		isFormDisabled ? "is_disabled" : "",
		className,
	]
		.filter(Boolean)
		.join(" ")}
	bind:this={itemRef}
	{...restProps}
>
	{#if label}
		<label
			class="el_form_item_label"
			style:width={labelPosition !== "top" ? finalLabelWidth : "auto"}
			class:is_required={required || (itemRules && itemRules.some((r: any) => r.required))}
			class:is_disabled={isFormDisabled}
			for={prop ? `el_form_${prop}` : undefined}
		>
			{label}
		</label>
	{/if}

	<div class="el_form_item_content" bind:this={contentRef}>
		{@render children?.()}
		{#if errorMessage && !isFormDisabled}
			<div class="el_form_item_error">{errorMessage}</div>
		{/if}
	</div>
</div>

<style lang="scss">
	.el_form_item {
		display: flex;
		margin-bottom: 22px;
		align-items: center;

		&:last-child {
			margin-bottom: 0;
		}

		&_label_right {
			.el_form_item_label {
				text-align: right !important;
				justify-content: flex-end;
			}
		}
		&_label_left {
			.el_form_item_label {
				text-align: left;
				justify-content: flex-start;
			}
		}
		&_label_top {
			flex-direction: column;
			align-items: flex-start;
			.el_form_item_label {
				padding-bottom: 8px;
				padding-right: 0;
				text-align: left;
			}
			.el_form_item_content {
				display: block;
			}
		}

		&.is_disabled {
			.el_form_item_label {
				color: #c0c4cc;
				cursor: not-allowed;
			}
			.el_form_item_content {
				:global(input),
				:global(textarea),
				:global(.el_select_inner) {
					background-color: #f5f7fa;
					border-color: #e4e7ed;
					color: #c0c4cc;
					cursor: not-allowed;
				}
				:global(.el_select_arrow) {
					color: #c0c4cc;
				}
			}
		}

		&.is_error {
			.el_form_item_content {
				:global(input),
				:global(textarea),
				:global(.el_select_inner) {
					border-color: #f56c6c;
				}
			}
		}
		&.is_success {
			.el_form_item_content {
				:global(input),
				:global(textarea),
				:global(.el_select_inner) {
					border-color: #67c23a;
				}
			}
		}

		.el_form_item_label {
			flex-shrink: 0;
			line-height: 1;
			font-size: 14px;
			color: #606266;
			padding-right: 12px;
			box-sizing: border-box;
			display: inline-flex;
			align-items: center;
			min-height: 32px;

			&.is_required::before {
				content: "*";
				color: #f56c6c;
				margin-right: 4px;
			}

			&.is_disabled {
				color: #c0c4cc;
			}
		}

		.el_form_item_content {
			flex: 1;
			position: relative;
			font-size: 14px;
			display: inline-flex;
			align-items: center;
			flex-wrap: wrap;
			min-height: 32px;

			.el_form_item_error {
				position: absolute;
				top: 100%;
				left: 0;
				font-size: 12px;
				color: #f56c6c;
				line-height: 1;
				margin-top: 4px;
				pointer-events: none;
			}
		}
	}
</style>
