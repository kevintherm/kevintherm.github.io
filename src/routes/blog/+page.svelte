<script lang="ts">
	import { onMount } from "svelte";
	import {
		BookOpen,
		Calendar,
		ExternalLink,
		RefreshCw,
		AlertOctagon,
	} from "@lucide/svelte";

	let posts = $state<any[]>([]);
	let loading = $state(true);
	let error = $state<string | null>(null);

	onMount(async () => {
		try {
			const response = await fetch(
				"https://api.rss2json.com/v1/api.json?rss_url=https://medium.com/feed/@kevindrm",
			);
			if (!response.ok)
				throw new Error(
					"Failed to retrieve blog dispatches from the feed.",
				);
			const data = await response.json();
			if (data.status === "ok") {
				posts = data.items.map((item: any) => ({
					id: item.guid,
					title: item.title,
					url: item.link,
					pubDate: item.pubDate,
					description: item.description,
					categories: item.categories || [],
				}));
			} else {
				throw new Error(
					data.message ||
						"Feed index returned an unsuccessful status.",
				);
			}
		} catch (e: any) {
			error = e.message || "Unable to fetch Medium feed articles.";
		} finally {
			loading = false;
		}
	});

	function getExcerpt(html: string): string {
		if (!html) return "";
		// Remove scripts, styles and clean tags
		let text = html
			.replace(/<script[^>]*>([\S\s]*?)<\/script>/gi, "")
			.replace(/<style[^>]*>([\S\s]*?)<\/style>/gi, "")
			.replace(/<[^>]*>/g, " ")
			.replace(/\s+/g, " ")
			.trim();

		// Basic HTML entity decoding
		const entities: Record<string, string> = {
			"&amp;": "&",
			"&lt;": "<",
			"&gt;": ">",
			"&quot;": '"',
			"&#39;": "'",
			"&apos;": "'",
			"&nbsp;": " ",
			"&ldquo;": '"',
			"&rdquo;": '"',
			"&lsquo;": "'",
			"&rsquo;": "'",
		};
		text = text.replace(
			/&[a-z0-9#]+;/gi,
			(match) => entities[match] || match,
		);

		if (text.length > 180) {
			return text.substring(0, 180) + "...";
		}
		return text;
	}

	function formatDate(dateStr: string): string {
		if (!dateStr) return "";
		const d = new Date(dateStr.replace(/-/g, "/")); // ensure cross-browser parsing safety
		return d.toLocaleDateString("en-US", {
			month: "long",
			day: "numeric",
			year: "numeric",
		});
	}
</script>

<svelte:head>
	<title>Blog — Made Kevin Darmawan</title>
</svelte:head>

<section class="blog-section">
	<div class="section-headline">
		<BookOpen size={18} />
		<span>Articles</span>
	</div>

	<!-- Loading State -->
	{#if loading}
		<div class="loading-state">
			<RefreshCw size={24} class="spin-icon" />
			<span class="font-mono">PRINTING RECENT DISPATCHES...</span>
		</div>
	{/if}

	<!-- Error State -->
	{#if error}
		<div class="error-state">
			<AlertOctagon size={24} />
			<div class="error-details">
				<h4 class="font-serif">Chronicle Fetch Interrupted</h4>
				<p class="font-mono">{error}</p>
			</div>
		</div>
	{/if}

	<!-- Blog Feed -->
	{#if !loading && !error}
		{#if posts.length === 0}
			<p class="no-posts font-mono">
				NO RECENT DISPATCHES FOUND IN THE ARCHIVE.
			</p>
		{:else}
			{@const featuredPost = posts[0]}
			{@const remainingPosts = posts.slice(1)}

			<!-- Lead Article (Newest Post) -->
			<article class="lead-post border-b">
				<div class="newspaper-row">
					<div class="col-2 lead-content">
						<div class="post-meta font-mono">
							<span class="meta-tag">LEAD STORY</span>
							<span>•</span>
							<span class="meta-date">
								<Calendar
									size={11}
									style="display: inline; vertical-align: middle; margin-right: 2px;"
								/>
								{formatDate(featuredPost.pubDate)}
							</span>
						</div>

						<h3 class="lead-title font-serif">
							<a
								href={featuredPost.url}
								target="_blank"
								rel="noopener noreferrer"
							>
								{featuredPost.title}
							</a>
						</h3>

						<p class="lead-excerpt">
							{getExcerpt(featuredPost.description)}
						</p>

						{#if featuredPost.categories && featuredPost.categories.length > 0}
							<div class="post-categories">
								{#each featuredPost.categories.slice(0, 3) as category}
									<span class="badge-mono font-mono"
										>{category}</span
									>
								{/each}
							</div>
						{/if}

						<div class="read-more-wrapper">
							<a
								href={featuredPost.url}
								target="_blank"
								rel="noopener noreferrer"
								class="btn-mono"
							>
								<span>READ FULL STORY</span>
								<ExternalLink size={14} />
							</a>
						</div>
					</div>

					<div class="col-1 border-l lead-aside font-serif">
						<h4 class="aside-title">EDITORIAL NOTE</h4>
						<p class="aside-text">
							This article represents the latest technical log
							entry released by Kevin Darmawan. These notes focus
							on deployment strategies, backend design, and
							optimization workflows.
						</p>
						<p class="aside-quote italic">
							"Continuous investigation and architectural
							refinement is the core of robust engineering."
						</p>
					</div>
				</div>
			</article>

			<!-- Secondary Articles Grid -->
			<div class="secondary-posts-grid">
				{#each remainingPosts as post}
					<article class="post-card">
						<div class="post-meta font-mono">
							<span class="meta-date">
								<Calendar
									size={11}
									style="display: inline; vertical-align: middle; margin-right: 2px;"
								/>
								{formatDate(post.pubDate)}
							</span>
						</div>

						<h4 class="post-title font-serif">
							<a
								href={post.url}
								target="_blank"
								rel="noopener noreferrer"
							>
								{post.title}
							</a>
						</h4>

						<p class="post-excerpt font-mono">
							{getExcerpt(post.description)}
						</p>

						<div class="card-footer">
							<a
								href={post.url}
								target="_blank"
								rel="noopener noreferrer"
								class="read-link font-mono"
							>
								<span>READ ARTICLE</span>
								<ExternalLink size={12} />
							</a>
						</div>
					</article>
				{/each}
			</div>

			<div class="more-blog-box border-t">
				<p class="font-serif italic">
					View all technical publications, logs, and essays directly
					on the author's Medium journal:
				</p>
				<a
					href="https://medium.com/@kevindrm"
					target="_blank"
					rel="noopener noreferrer"
					class="btn-mono"
				>
					<ExternalLink size={16} />
					<span>BROWSE KEVIN'S MEDIUM CHANNEL</span>
				</a>
			</div>
		{/if}
	{/if}
</section>

<style>
	/* Loading & Error States */
	.loading-state {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 0.75rem;
		padding: 4rem 0;
		color: var(--fg-ink-muted);
	}

	.loading-state span {
		font-size: 0.8rem;
		letter-spacing: 0.05em;
	}

	.error-state {
		border: 2px dashed var(--border-color);
		padding: 1.5rem;
		display: flex;
		align-items: flex-start;
		gap: 1rem;
		margin-bottom: 2.5rem;
	}

	.error-details h4 {
		font-size: 1.2rem;
		margin-bottom: 0.25rem;
	}

	.error-details p {
		font-size: 0.8rem;
		color: var(--fg-ink-muted);
		margin: 0;
	}

	.no-posts {
		text-align: center;
		padding: 3rem 0;
		color: var(--fg-ink-muted);
	}

	/* Lead Featured Post */
	.lead-post {
		padding-bottom: 2.5rem;
		margin-bottom: 2.5rem;
	}

	.lead-content {
		padding-right: 1.5rem;
	}

	@media (max-width: 768px) {
		.lead-content {
			padding-right: 0;
		}
	}

	.post-meta {
		font-size: 0.75rem;
		color: var(--fg-ink-muted);
		display: flex;
		align-items: center;
		gap: 0.5rem;
		margin-bottom: 0.75rem;
	}

	.meta-tag {
		font-weight: bold;
		color: var(--fg-ink);
		border: 1px solid var(--border-color);
		padding: 0.1rem 0.4rem;
	}

	.lead-title {
		font-size: 2.4rem;
		font-weight: 900;
		line-height: 1.1;
		margin-bottom: 1rem;
	}

	.lead-title a {
		color: var(--fg-ink);
		text-decoration: none;
	}

	.lead-title a:hover {
		text-decoration: underline;
	}

	.lead-excerpt {
		font-size: 1.1rem;
		line-height: 1.6;
		color: var(--fg-ink-muted);
		margin-bottom: 1.5rem;
		text-align: justify;
	}

	.post-categories {
		display: flex;
		flex-wrap: wrap;
		gap: 0.5rem;
		margin-bottom: 1.5rem;
	}

	.read-more-wrapper {
		margin-top: 1rem;
	}

	/* Lead Aside Column */
	.lead-aside {
		padding-left: 1.5rem;
		display: flex;
		flex-direction: column;
		justify-content: flex-start;
		gap: 1rem;
	}

	@media (max-width: 768px) {
		.lead-aside {
			padding-left: 0;
		}
	}

	.aside-title {
		font-size: 1.1rem;
		font-weight: 800;
		letter-spacing: 0.05em;
		margin-bottom: 0;
		border-bottom: 1px dashed var(--border-color);
		padding-bottom: 0.25rem;
	}

	.aside-text {
		font-size: 0.95rem;
		line-height: 1.4;
		text-align: left;
		color: var(--fg-ink-muted);
		margin: 0;
	}

	.aside-quote {
		font-size: 1rem;
		line-height: 1.4;
		text-align: left;
		padding-left: 0.75rem;
		border-left: 3px solid var(--border-color);
		margin: 0;
		color: var(--fg-ink);
	}

	/* Secondary Articles Grid */
	.secondary-posts-grid {
		display: grid;
		grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
		gap: 2rem;
		margin-bottom: 3.5rem;
	}

	.post-card {
		border: 1px solid var(--border-color);
		padding: 1.25rem;
		display: flex;
		flex-direction: column;
		background-color: var(--bg-paper);
		transition: var(--theme-transition);
	}

	.post-card:hover {
		background-color: var(--fg-ink);
	}

	.post-card:hover .post-title a,
	.post-card:hover .post-excerpt,
	.post-card:hover .read-link,
	.post-card:hover .post-meta {
		color: var(--bg-paper);
	}

	.post-card:hover .card-footer {
		border-color: var(--bg-paper);
	}

	.post-card .post-title {
		font-size: 1.4rem;
		font-weight: 800;
		line-height: 1.2;
		margin-bottom: 0.75rem;
		margin-top: 0.25rem;
	}

	.post-card .post-title a {
		color: var(--fg-ink);
		text-decoration: none;
	}

	.post-card .post-title a:hover {
		text-decoration: underline;
	}

	.post-card .post-excerpt {
		font-size: 0.8rem;
		color: var(--fg-ink-muted);
		line-height: 1.4;
		margin-bottom: 1.5rem;
		flex-grow: 1;
		text-align: left;
	}

	.card-footer {
		margin-top: auto;
		border-top: 1px dashed var(--border-color);
		padding-top: 0.75rem;
	}

	.read-link {
		font-size: 0.75rem;
		font-weight: bold;
		text-decoration: none;
		color: var(--fg-ink);
		display: inline-flex;
		align-items: center;
		gap: 0.3rem;
	}

	.read-link:hover {
		text-decoration: underline;
		color: var(--fg-ink-muted);
	}

	/* More Blog Bottom Box */
	.more-blog-box {
		padding-top: 2.5rem;
		text-align: center;
		margin-bottom: 1rem;
	}

	.more-blog-box p {
		text-align: center;
		color: var(--fg-ink-muted);
		margin-bottom: 1.25rem;
	}
</style>
