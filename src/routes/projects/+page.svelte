<script lang="ts">
	import { onMount } from "svelte";
	import {
		Star,
		ExternalLink,
		Terminal,
		FolderGit2,
		AlertOctagon,
		RefreshCw,
	} from "@lucide/svelte";
	import Github from "$lib/icons/Github.svelte";

	let projects = $state<any[]>([]);
	let loading = $state(true);
	let error = $state<string | null>(null);

	const featuredRepos = [
		"veloquent",
		"image-roaster",
		"2d-survival-game",
		"exprc",
		"velo-flashcard",
		"tracks",
		"spring-blog",
		"work-my-sets",
	];
	const demoUrls: Record<string, string> = {
		veloquent: "https://demo.velophp.com",
		"velo-flashcard": "https://kevintherm.github.io/velo-flashcard",
	};

	onMount(async () => {
		try {
			const response = await fetch(
				"https://api.github.com/users/kevintherm/repos?sort=updated",
			);
			if (!response.ok)
				throw new Error(
					"Failed to retrieve project catalog from GitHub API.",
				);
			const data = await response.json();

			projects = data
				.filter((repo: any) => featuredRepos.includes(repo.name))
				.map((repo: any) => ({
					...repo,
					demo_url: demoUrls[repo.name] || repo.homepage || null,
				}))
				.sort((a: any, b: any) => {
					// Sort by stars descending
					if (b.stargazers_count !== a.stargazers_count) {
						return b.stargazers_count - a.stargazers_count;
					}
					// Sort by activity date (pushed_at or updated_at) descending as tie-breaker
					const dateA = new Date(
						a.pushed_at || a.updated_at || 0,
					).getTime();
					const dateB = new Date(
						b.pushed_at || b.updated_at || 0,
					).getTime();
					return dateB - dateA;
				});
		} catch (e: any) {
			error =
				e.message ||
				"Unable to connect to the GitHub repository registry.";
		} finally {
			loading = false;
		}
	});

	function getLanguageColorClass(lang: string): string {
		switch (lang?.toLowerCase()) {
			case "php":
				return "lang-php";
			case "javascript":
				return "lang-js";
			case "java":
				return "lang-java";
			case "kotlin":
				return "lang-kotlin";
			case "go":
				return "lang-go";
			default:
				return "lang-other";
		}
	}
</script>

<svelte:head>
	<title>Projects Showcase — Made Kevin Darmawan</title>
</svelte:head>

<section class="projects-section">
	<div class="section-headline">
		<FolderGit2 size={18} />
		<span>Project Showcase</span>
	</div>

	<!-- Loading State -->
	{#if loading}
		<div class="loading-state">
			<RefreshCw size={24} class="spin-icon" />
			<span class="font-mono">RETRIEVING LIVE DATABASE ENTRIES...</span>
		</div>
	{/if}

	<!-- Error State -->
	{#if error}
		<div class="error-state">
			<AlertOctagon size={24} />
			<div class="error-details">
				<h4 class="font-serif">Registry Connection Error</h4>
				<p class="font-mono">{error}</p>
			</div>
		</div>
	{/if}

	<!-- Projects Board -->
	{#if !loading && !error}
		<div class="projects-grid">
			{#each projects as project}
				<article class="project-card">
					<div class="card-header border-b">
						<div class="lang-indicator">
							<span
								class="dot {getLanguageColorClass(
									project.language,
								)}"
							></span>
							<span class="lang-text font-mono"
								>{project.language || "HTML/Other"}</span
							>
						</div>

						<div
							class="star-count font-mono"
							title="{project.stargazers_count} stars on GitHub"
						>
							<Star size={12} class="star-icon" />
							<span>{project.stargazers_count}</span>
						</div>
					</div>

					<div class="card-body">
						<h3 class="project-title">{project.name}</h3>
						<p class="project-desc font-mono">
							{project.description ||
								"No description provided by the author."}
						</p>
					</div>

					<div class="card-actions border-t">
						<a
							href={project.html_url}
							target="_blank"
							rel="noopener noreferrer"
							class="action-link"
						>
							<Github size={12} />
							<span>REPOSITORY</span>
						</a>

						{#if project.demo_url}
							<a
								href={project.demo_url}
								target="_blank"
								rel="noopener noreferrer"
								class="action-link"
							>
								<ExternalLink size={12} />
								<span>LIVE DEMO</span>
							</a>
						{/if}
					</div>
				</article>
			{/each}
		</div>

		<div class="more-projects-box border-t">
			<p class="font-serif italic">
				For an exhaustive index of all public projects and repositories,
				view the primary archive:
			</p>
			<a
				href="https://github.com/kevintherm?tab=repositories&q=&type=&language=&sort=stargazers"
				target="_blank"
				rel="noopener noreferrer"
				class="btn-mono"
			>
				<Github size={16} />
				<span>VIEW EXPANDED REPOSITORY ARCHIVE</span>
			</a>
		</div>
	{/if}
</section>

<style>
	.projects-banner {
		border: 1px solid var(--border-color);
		padding: 1.5rem;
		background-color: var(--bg-paper);
		margin-bottom: 2.5rem;
		text-align: center;
		transition: var(--theme-transition);
	}

	.banner-title {
		font-size: 1.8rem;
		font-weight: 800;
		margin-bottom: 0.25rem;
	}

	.banner-subtitle {
		font-size: 0.75rem;
		color: var(--fg-ink-muted);
		margin-bottom: 1rem;
		letter-spacing: 0.05em;
	}

	.banner-desc {
		font-size: 1rem;
		max-width: 700px;
		margin: 0 auto;
		text-align: center;
	}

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

	:global(.spin-icon) {
		animation: rotate 2s linear infinite;
	}

	@keyframes rotate {
		from {
			transform: rotate(0deg);
		}
		to {
			transform: rotate(360deg);
		}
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

	/* Projects Grid */
	.projects-grid {
		display: grid;
		grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
		gap: 1.5rem;
		margin-bottom: 3rem;
	}

	.project-card {
		border: 1px solid var(--border-color);
		background-color: var(--bg-paper);
		display: flex;
		flex-direction: column;
		justify-content: space-between;
		transition: var(--theme-transition);
	}

	.project-card:hover {
		background-color: var(--fg-ink);
	}

	.project-card:hover .project-title,
	.project-card:hover .project-desc,
	.project-card:hover .lang-text,
	.project-card:hover .star-count,
	.project-card:hover .action-link {
		color: var(--bg-paper);
	}

	.project-card:hover .card-header,
	.project-card:hover .card-actions {
		border-color: var(--bg-paper);
		background-color: transparent;
	}

	.project-card:hover .dot.lang-java,
	.project-card:hover .dot.lang-go {
		border-color: var(--bg-paper);
	}

	.project-card:hover .dot:not(.lang-java):not(.lang-go) {
		background-color: var(--bg-paper);
	}

	.card-header {
		display: flex;
		justify-content: space-between;
		align-items: center;
		padding: 0.5rem 0.75rem;
		background-color: rgba(0, 0, 0, 0.02);
	}

	:root.dark .card-header {
		background-color: rgba(255, 255, 255, 0.01);
	}

	.lang-indicator {
		display: inline-flex;
		align-items: center;
		gap: 0.4rem;
	}

	.dot {
		width: 6px;
		height: 6px;
		border-radius: 50%;
		background-color: var(--border-color);
	}

	/* Simulated monochrome shades for different languages */
	.dot.lang-php {
		background-color: var(--fg-ink);
	}
	.dot.lang-js {
		background-color: var(--fg-ink-muted);
	}
	.dot.lang-java {
		border: 1px solid var(--border-color);
		background-color: transparent;
	}
	.dot.lang-kotlin {
		background-color: var(--fg-ink);
		opacity: 0.6;
	}
	.dot.lang-go {
		border: 1px dashed var(--border-color);
		background-color: transparent;
	}
	.dot.lang-other {
		background-color: var(--border-color);
	}

	.lang-text {
		font-size: 0.7rem;
		text-transform: uppercase;
		font-weight: bold;
		color: var(--fg-ink-muted);
	}

	.star-count {
		font-size: 0.75rem;
		color: var(--fg-ink);
		display: flex;
		align-items: center;
		gap: 0.25rem;
		font-weight: bold;
	}

	.card-body {
		padding: 1.25rem;
		flex-grow: 1;
	}

	.project-title {
		font-size: 1.3rem;
		font-weight: 800;
		margin-bottom: 0.5rem;
		text-transform: capitalize;
	}

	.project-desc {
		font-size: 0.8rem;
		color: var(--fg-ink-muted);
		margin: 0;
		line-height: 1.4;
		text-align: left;
	}

	.card-actions {
		display: flex;
		padding: 0.5rem 0.75rem;
		gap: 1.25rem;
		background-color: rgba(0, 0, 0, 0.01);
	}

	.action-link {
		font-size: 0.7rem;
		font-family: var(--font-mono);
		font-weight: bold;
		text-decoration: none;
		color: var(--fg-ink-muted);
		display: inline-flex;
		align-items: center;
		gap: 0.3rem;
	}

	.action-link:hover {
		color: var(--fg-ink);
		text-decoration: underline;
	}

	/* More Projects Footer Box */
	.more-projects-box {
		padding-top: 2rem;
		text-align: center;
		margin-bottom: 1rem;
	}

	.more-projects-box p {
		text-align: center;
		color: var(--fg-ink-muted);
		margin-bottom: 1rem;
	}
</style>
