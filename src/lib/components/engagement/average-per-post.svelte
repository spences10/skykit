<script lang="ts">
	import { number_crunch } from '#lib/number-crunch.js';
	import { user_store } from '#lib/user-data.svelte.js';
	import { get_tooltip_props } from '#lib/utils.js';
	import Heart from '@lucide/svelte/icons/heart';
	import Info from '@lucide/svelte/icons/info';
	import MessageSquareMore from '@lucide/svelte/icons/message-square-more';
	import RefreshCw from '@lucide/svelte/icons/refresh-cw';
</script>

{#if user_store.data.engagement}
	<section class="mb-6">
		<h3 class="mb-2 flex items-center gap-2 text-lg font-semibold">
			Average Per Post
			<div
				class="tooltip cursor-pointer"
				data-tip="Average interactions received on your original posts"
			>
				<Info class="h-4 w-4 text-base-content/60" />
			</div>
		</h3>
		<dl
			class="stats w-full stats-vertical shadow sm:stats-horizontal"
		>
			<div class="stat">
				<dt class="stat-figure text-primary">
					<Heart />
				</dt>
				<dd class="stat-title">Likes</dd>
				<dd class="stat-value text-primary">
					<span
						{...get_tooltip_props(
							user_store.data.engagement.avg_likes_per_post,
						)}
					>
						{number_crunch(
							user_store.data.engagement.avg_likes_per_post.toFixed(
								0,
							),
						)}
					</span>
				</dd>
				<dd class="stat-desc">
					Total:
					{
						user_store.data.engagement.engagement_distribution.likes
							.length
					}
				</dd>
			</div>

			<div class="stat">
				<dt class="stat-figure text-secondary">
					<RefreshCw />
				</dt>
				<dd class="stat-title">Reposts</dd>
				<dd class="stat-value text-secondary">
					<span
						{...get_tooltip_props(
							user_store.data.engagement.avg_reposts_per_post,
						)}
					>
						{number_crunch(
							user_store.data.engagement.avg_reposts_per_post.toFixed(
								0,
							),
						)}
					</span>
				</dd>
				<dd class="stat-desc">
					Total:
					{
						user_store.data.engagement.engagement_distribution.reposts
							.length
					}
				</dd>
			</div>

			<div class="stat">
				<dt class="stat-figure text-accent">
					<MessageSquareMore />
				</dt>
				<dd class="stat-title">Replies</dd>
				<dd class="stat-value text-accent">
					<span
						{...get_tooltip_props(
							user_store.data.engagement.avg_replies_per_post,
						)}
					>
						{number_crunch(
							user_store.data.engagement.avg_replies_per_post.toFixed(
								0,
							),
						)}
					</span>
				</dd>
				<dd class="stat-desc">
					Total:
					{
						user_store.data.engagement.engagement_distribution.replies
							.length
					}
				</dd>
			</div>
		</dl>
	</section>
{/if}
