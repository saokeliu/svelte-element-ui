<script lang="ts">
	let {
		visible = false,
		text = '加载中...',
		fullscreen = false,
		background = 'rgba(255, 255, 255, 0.9)',
		spinner = 'default',
		size = 'medium',
		class: cls = '',
		...rest
	} = $props<{
		visible?: boolean;
		text?: string;
		fullscreen?: boolean;
		background?: string;
		spinner?: 'default' | 'dots' | 'wave';
		size?: 'small' | 'medium' | 'large';
		class?: string;
		[key: string]: any;
	}>();

	// 修复：使用普通函数计算大小，然后在模板中调用
	function getSpinnerSize(): number {
		const sizes = {
			small: 24,
			medium: 32,
			large: 40
		};
		return sizes[size as keyof typeof sizes] || 32;
	}
</script>

{#if visible}
	<div class="el_loading" class:fullscreen class:absolute={!fullscreen} style:background {...rest}>
		<div class="el_loading_spinner">
			{#if spinner === 'default'}
				<div
					class="default_spinner"
					style="width: {getSpinnerSize()}px; height: {getSpinnerSize()}px"
				>
					<svg viewBox="0 0 50 50">
						<circle
							cx="25"
							cy="25"
							r="20"
							fill="none"
							stroke="#409eff"
							stroke-width="4"
							stroke-linecap="round"
						>
							<animateTransform
								attributeName="transform"
								type="rotate"
								from="0 25 25"
								to="360 25 25"
								dur="1s"
								repeatCount="indefinite"
							/>
						</circle>
					</svg>
				</div>
			{:else if spinner === 'dots'}
				<div class="dots_spinner">
					<div></div>
					<div></div>
					<div></div>
				</div>
			{:else if spinner === 'wave'}
				<div class="wave_spinner">
					<div></div>
					<div></div>
					<div></div>
					<div></div>
				</div>
			{/if}
			{#if text}
				<div class="el_loading_text">{text}</div>
			{/if}
		</div>
	</div>
{/if}

<style lang="scss">
	.el_loading {
		position: fixed;
		top: 0;
		left: 0;
		right: 0;
		bottom: 0;
		display: flex;
		align-items: center;
		justify-content: center;
		z-index: 9999;

		&.absolute {
			position: absolute;
		}

		&.fullscreen {
			position: fixed;
		}

		.el_loading_spinner {
			display: flex;
			flex-direction: column;
			align-items: center;
			justify-content: center;
			gap: 12px;

			.default_spinner {
				svg {
					width: 100%;
					height: 100%;
					circle {
						stroke-dasharray: 125;
						animation: dash 1.5s ease-in-out infinite;
					}
				}
			}

			.dots_spinner {
				display: flex;
				gap: 8px;

				div {
					width: 10px;
					height: 10px;
					border-radius: 50%;
					background-color: #409eff;
					animation: bounce 1.4s infinite ease-in-out both;

					&:nth-child(1) {
						animation-delay: -0.32s;
					}
					&:nth-child(2) {
						animation-delay: -0.16s;
					}
				}
			}

			.wave_spinner {
				display: flex;
				gap: 4px;

				div {
					width: 6px;
					height: 20px;
					background-color: #409eff;
					animation: wave 1.2s infinite ease-in-out;

					&:nth-child(1) {
						animation-delay: -1.1s;
					}
					&:nth-child(2) {
						animation-delay: -1s;
					}
					&:nth-child(3) {
						animation-delay: -0.9s;
					}
					&:nth-child(4) {
						animation-delay: -0.8s;
					}
				}
			}

			.el_loading_text {
				color: #409eff;
				font-size: 12px;
			}
		}
	}

	@keyframes dash {
		0% {
			stroke-dasharray: 1, 150;
			stroke-dashoffset: 0;
		}
		50% {
			stroke-dasharray: 90, 150;
			stroke-dashoffset: -35;
		}
		100% {
			stroke-dasharray: 90, 150;
			stroke-dashoffset: -124;
		}
	}

	@keyframes bounce {
		0%,
		80%,
		100% {
			transform: scale(0);
		}
		40% {
			transform: scale(1);
		}
	}

	@keyframes wave {
		0%,
		40%,
		100% {
			transform: scaleY(0.4);
		}
		20% {
			transform: scaleY(1);
		}
	}
</style>
