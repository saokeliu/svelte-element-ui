<script lang="ts">
	import { onMount, setContext } from 'svelte';

	let {
		model = $bindable({}),
		rules = {},
		labelWidth = '80px',
		labelPosition = 'right',
		inline = false,
		disabled = false,
		size = 'medium',
		class: className = '',
		children,
		...restProps
	} = $props<{
		model?: Record<string, any>;
		rules?: Record<string, any[]>;
		labelWidth?: string;
		labelPosition?: 'left' | 'right' | 'top';
		inline?: boolean;
		disabled?: boolean;
		size?: 'large' | 'medium' | 'small' | 'mini';
		class?: string;
		[key: string]: any;
	}>();

	let formRef: HTMLFormElement | null = $state(null);
	let validateStatus = $state<Record<string, { status: string; message: string }>>({});
	let initialModel = $state<Record<string, any>>({});

	// 在组件挂载时保存初始值
	onMount(() => {
		// 保存初始值（深拷贝）
		initialModel = JSON.parse(JSON.stringify(model));
	});

	// 注册表单项
	function registerItem(prop: string, itemRef: any) {
		// 可以在这里存储表单项引用，用于后续功能扩展
	}

	// 移除表单项
	function unregisterItem(prop: string) {
		delete validateStatus[prop];
	}

	// 单个字段校验（支持 trigger）
	async function validateField(prop: string, trigger?: string): Promise<boolean> {
		const fieldRules = rules[prop];

		if (!fieldRules || !Array.isArray(fieldRules) || fieldRules.length === 0) {
			delete validateStatus[prop];
			return true;
		}

		const value = model[prop];

		// 如果指定了 trigger，只验证匹配 trigger 的规则
		const rulesToValidate = trigger
			? fieldRules.filter((rule) => {
					if (!rule.trigger) return false;
					if (Array.isArray(rule.trigger)) {
						return rule.trigger.includes(trigger);
					}
					return rule.trigger === trigger;
				})
			: fieldRules;

		for (const rule of rulesToValidate) {
			// 必填
			if (rule.required) {
				const empty =
					value === undefined ||
					value === null ||
					value === '' ||
					(Array.isArray(value) && !value.length);

				if (empty) {
					validateStatus = {
						...validateStatus,
						[prop]: { status: 'error', message: rule.message || `${prop}不能为空` }
					};
					return false;
				}
			}

			// 跳过空值的非必填验证
			if (value === undefined || value === null || value === '') {
				continue;
			}

			// 最小长度 (min)
			if (rule.min !== undefined && String(value).length < rule.min) {
				validateStatus = {
					...validateStatus,
					[prop]: { status: 'error', message: rule.message || `${prop}最小长度为${rule.min}` }
				};
				return false;
			}

			// 最大长度 (max)
			if (rule.max !== undefined && String(value).length > rule.max) {
				validateStatus = {
					...validateStatus,
					[prop]: { status: 'error', message: rule.message || `${prop}最大长度为${rule.max}` }
				};
				return false;
			}

			// 正则
			if (rule.pattern instanceof RegExp && !rule.pattern.test(String(value))) {
				validateStatus = {
					...validateStatus,
					[prop]: { status: 'error', message: rule.message || `${prop}格式不正确` }
				};
				return false;
			}

			// 自定义校验器
			if (typeof rule.validator === 'function') {
				try {
					await rule.validator(rule, value);
				} catch (err: any) {
					validateStatus = {
						...validateStatus,
						[prop]: { status: 'error', message: err.message ?? '校验失败' }
					};
					return false;
				}
			}
		}

		// 如果是全量验证（无trigger）或者有trigger但验证通过，清除该字段的错误状态
		if (!trigger || rulesToValidate.length > 0) {
			validateStatus = {
				...validateStatus,
				[prop]: { status: 'success', message: '' }
			};
		}

		return true;
	}

	// 全表单并行校验（检查所有字段，显示所有错误）
	export async function validate(): Promise<boolean> {
		const fieldKeys = Object.keys(rules);

		if (fieldKeys.length === 0) {
			return true;
		}

		// 并行验证所有字段
		await Promise.all(fieldKeys.map((key) => validateField(key)));

		// 检查是否有任何错误
		const hasError = Object.values(validateStatus).some((status) => status.status === 'error');

		return !hasError;
	}
	// 清除指定/全部校验提示
	function clearValidate(props?: string[]) {
		if (Array.isArray(props) && props.length > 0) {
			const newStatus = { ...validateStatus };
			props.forEach((k) => delete newStatus[k]);
			validateStatus = newStatus;
		} else {
			validateStatus = {};
		}
	}

	// 重置：只把当前form rules内字段恢复为空，不污染外部多余字段
	export function resetFields() {
		const ruleKeys = Object.keys(rules);

		// 直接使用 initialModel 的 keys，而不是 rules 的 keys
		if (Object.keys(initialModel).length > 0) {
			// 遍历 initialModel 的所有字段进行恢复
			Object.keys(initialModel).forEach((key) => {
				(model as any)[key] = initialModel[key];
			});

			// 对于只在 rules 中但不在 initialModel 中的字段，清空
			ruleKeys.forEach((key) => {
				if (!(key in initialModel)) {
					(model as any)[key] = '';
				}
			});
		} else {
			// 没有初始值则清空
			ruleKeys.forEach((key) => {
				(model as any)[key] = '';
			});
		}

		clearValidate();

		requestAnimationFrame(() => {
			const scrollX = window.scrollX;
			const scrollY = window.scrollY;
			if (scrollY > 0) {
				window.scrollTo(scrollX, scrollY);
			}
		});
	}

	// 注入上下文给 FormItem
	setContext('el-form', {
		get model() {
			return model;
		}, // 使用 getter
		get disabled() {
			return disabled;
		}, // 使用 getter
		get size() {
			return size;
		}, // 使用 getter
		get labelWidth() {
			return labelWidth;
		}, // 使用 getter
		get labelPosition() {
			return labelPosition;
		}, // 使用 getter
		get inline() {
			return inline;
		}, // 使用 getter
		get validateStatus() {
			return validateStatus;
		}, // 使用 getter
		get rules() {
			return rules;
		},
		validateField,
		clearValidate,
		registerItem,
		unregisterItem
	});
</script>

<form
	class={['el_form', inline ? 'el_form_inline' : '', `el_form_label_${labelPosition}`, className]
		.filter(Boolean)
		.join(' ')}
	bind:this={formRef}
	{...restProps}
>
	{@render children?.()}
</form>

<style lang="scss">
	.el_form {
		display: block;

		&_inline {
			.el_form_item {
				display: inline-block;
				vertical-align: top;
				margin-right: 16px;
			}
		}

		&_label_left {
			.el_form_item_label {
				text-align: left;
			}
		}

		&_label_right {
			.el_form_item_label {
				text-align: right;
			}
		}

		&_label_top {
			.el_form_item_label {
				display: block;
				text-align: left;
			}
			.el_form_item_content {
				margin-left: 0 !important;
			}
		}
	}
</style>
