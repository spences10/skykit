<script lang="ts">
	import {
		ContentAnalysis,
		DataNotice,
		EngagementStats,
		Insights,
		NetworkAnalysis,
		ProfileCard,
		SettingsPanel,
		TemporalAnalysis,
	} from '#lib/components/index.js';
	import {
		create_seo_config,
		page_url,
		profile_schema,
	} from '#lib/seo.js';
	import { user_store } from '#lib/user-data.svelte.js';
	import { visibility_state } from '#lib/visibility.svelte.js';
	import { enhance, type SubmitFunction } from '$app/forms';
	import { afterNavigate } from '$app/navigation';
	import { page } from '$app/state';
	import ArrowLeft from '@lucide/svelte/icons/arrow-left';
	import ChevronDown from '@lucide/svelte/icons/chevron-down';
	import { Head, SchemaOrg } from 'svead';
	import { flip } from 'svelte/animate';
	import { fromAction } from 'svelte/attachments';
	import { quintOut } from 'svelte/easing';
	import { crossfade, slide } from 'svelte/transition';
	import type { PageData } from './$types';

	const [send, receive] = crossfade({
		duration: (d) => Math.sqrt(d * 200),
		fallback(node, params) {
			const style = getComputedStyle(node);
			const transform =
				style.transform === 'none' ? '' : style.transform;

			return {
				duration: 400,
				easing: quintOut,
				css: (t) => `
					transform: ${transform} scale(${t});
					opacity: ${t}
				`,
			};
		},
	});

	let { data }: { data: PageData } = $props();
	let store_initialized = $state(false);
	let analysing = $state(false);
	let analysis_complete = $state(false);

	// Runs on first load and whenever the handle (and so data) changes
	afterNavigate(() => {
		if (
			data.profile &&
			data.engagement &&
			data.content &&
			data.temporal &&
			data.network
		) {
			user_store.update_data(data);
			store_initialized = true;
		}
		if (page.params.handle) {
			visibility_state.load_sections(page.params.handle);
		}
	});

	let is_data_visible = $state(false);
	const toggle_data_view = () => (is_data_visible = !is_data_visible);

	function handle_analysis_error(error: unknown, reset: () => void) {
		console.error('Analysis failed:', error);
		analysing = false;
	}

	const submit_analysis: SubmitFunction = () => {
		analysing = true;
		return async ({ update, result }) => {
			await update();
			if (result.type === 'success' && result.data) {
				// Ensure result data has all required fields before updating store
				const result_data = result.data as PageData;
				if (
					result_data.profile &&
					result_data.engagement &&
					result_data.content &&
					result_data.temporal &&
					result_data.network
				) {
					user_store.update_data(result_data);
					analysis_complete = true;
				}
			}
			analysing = false;
		};
	};

	const handle = $derived(
		data.profile?.handle ?? page.params.handle ?? '',
	);
	const description = $derived(
		`Followers, engagement, posting times and network for @${handle} on Bluesky. Free, no sign-in.`,
	);
	const seo_config = $derived(
		create_seo_config({
			title: `${data.profile?.displayName || handle} (@${handle}) Bluesky stats · SkyKit`,
			description,
			path: `/${handle}`,
			image: page_url(`/${encodeURIComponent(handle)}/og.png`),
			image_alt: `Bluesky stats card for @${handle}`,
		}),
	);
</script>

<Head {seo_config} />
{#if data.profile}
	<SchemaOrg
		schema={profile_schema(data.profile, `/${handle}`, description)}
	/>
{/if}

<main class="container mx-auto max-w-4xl overflow-x-hidden p-4">
	<nav class="mb-4">
		<a href="/" class="btn btn-ghost">
			<ArrowLeft class="size-4" aria-hidden="true" />
			Back to Search
		</a>
	</nav>

	{#if store_initialized && data.profile}
		<ProfileCard />
		<SettingsPanel />
		<DataNotice />

		{#if
			!analysis_complete &&
			(user_store.data.profile?.postsCount ?? 0) > 100
		}
			<svelte:boundary onerror={handle_analysis_error}>
				<div class="mb-11">
					<form
						method="POST"
						action="?/analyse_all"
						{@attach fromAction(enhance, () => submit_analysis)}
					>
						<button
							class="btn btn-block btn-lg btn-primary"
							type="submit"
							disabled={analysing}
						>
							{#if analysing}
								<span
									class="loading loading-spinner"
									aria-hidden="true"
								></span>
							{/if}
							{analysing
								? 'Analysing All Posts...'
								: 'Analyse All Posts'}
						</button>
					</form>
				</div>

				{#snippet failed(error: unknown, reset: () => void)}
					<div class="mb-11 alert alert-error">
						<div class="flex w-full justify-between">
							<span>
								Failed to analyze posts:
								{error instanceof Error
									? error.message
									: String(error)}
							</span>
							<button class="btn btn-ghost" onclick={() => reset()}>
								Try Again
							</button>
						</div>
					</div>
				{/snippet}
			</svelte:boundary>
		{/if}

		<div class="sections">
			{#each visibility_state.sections as section (section)}
				<div
					animate:flip={{ duration: 400, easing: quintOut }}
					in:receive={{ key: section }}
					out:send={{ key: section }}
				>
					{#if section === 'engagement'}
						<EngagementStats />
					{:else if section === 'content'}
						<ContentAnalysis />
					{:else if section === 'temporal'}
						<TemporalAnalysis />
					{:else if section === 'network'}
						<NetworkAnalysis />
					{:else if section === 'insights'}
						<Insights />
					{/if}
				</div>
			{/each}
		</div>

		<!-- Raw Data View -->
		<section aria-label="Raw data view">
			<button
				class="btn btn-ghost btn-sm"
				onclick={toggle_data_view}
				aria-expanded={is_data_visible}
				aria-controls="raw-data"
			>
				{is_data_visible ? 'Hide' : 'Show'} raw data
				<ChevronDown
					class="ml-2 h-4 w-4 transition-transform {is_data_visible
						? 'rotate-180'
						: ''}"
				/>
			</button>

			{#if is_data_visible}
				<div
					id="raw-data"
					class="mockup-code mt-2 max-w-full overflow-x-auto"
					transition:slide={{ duration: 300 }}
				>
					<p class="mt-2 ml-3">
						This is all the data that makes up this page.
					</p>
					<pre class="overflow-x-auto">
						<code>{JSON.stringify(user_store.data, null, 2)}</code>
					</pre>
				</div>
			{:else}
				<span class="sr-only">Raw data is currently hidden</span>
			{/if}
		</section>
	{/if}
</main>
