<script lang="ts">
	import '../app.css';
	import { onMount } from 'svelte';
	import { page } from '$app/stores';
	import { 
		Sun, 
		Moon, 
		Newspaper, 
		Terminal, 
		BookOpen, 
		Mail, 
		Globe, 
		ExternalLink 
	} from '@lucide/svelte';
	import Github from '$lib/icons/Github.svelte';

	let { children } = $props();
	let isDark = $state(false);
	let formattedDate = $state('');

	onMount(() => {
		// Set theme from localStorage or system preference
		if (
			localStorage.theme === 'dark' || 
			(!('theme' in localStorage) && window.matchMedia('(prefers-color-scheme: dark)').matches)
		) {
			document.documentElement.classList.add('dark');
			isDark = true;
		} else {
			document.documentElement.classList.remove('dark');
			isDark = false;
		}

		// Dynamically format date in the client to avoid prerendering timezone differences
		const options: Intl.DateTimeFormatOptions = { 
			weekday: 'long', 
			year: 'numeric', 
			month: 'long', 
			day: 'numeric' 
		};
		formattedDate = new Date().toLocaleDateString('en-US', options);
	});

	function toggleTheme() {
		if (isDark) {
			document.documentElement.classList.remove('dark');
			localStorage.theme = 'light';
			isDark = false;
		} else {
			document.documentElement.classList.add('dark');
			localStorage.theme = 'dark';
			isDark = true;
		}
	}
</script>

<div class="container fade-in">
	<header class="masthead-container">
		<div class="masthead-top">
			<span class="masthead-vol-no">VOL. I • NO. 1</span>
			<span class="edition-notice font-mono">DAILY PORTFOLIO EDITION</span>
			<div class="masthead-theme-toggle">
				<button onclick={toggleTheme} aria-label="Toggle Theme" class="theme-btn">
					{#if isDark}
						<Sun size={12} />
						<span>LIGHT MODE</span>
					{:else}
						<Moon size={12} />
						<span>DARK MODE</span>
					{/if}
				</button>
			</div>
		</div>
		
		<h1>The Darmawan Gazette</h1>
		
		<div class="masthead-meta-bar double-border-y">
			<span class="meta-item">
				<Globe size={13} />
				<span>Jakarta, Indonesia</span>
			</span>
			<span class="meta-item date-item">
				<Newspaper size={13} />
				<span class="font-bold">{formattedDate || 'DAILY EDITION'}</span>
			</span>
			<span class="meta-item">
				<Mail size={13} />
				<a href="mailto:kevindrm0@gmail.com" class="email-link">kevindrm0@gmail.com</a>
			</span>
		</div>
		
		<nav class="nav-bar border-b">
			<a href="/" class="nav-link" class:active={$page.url.pathname === '/'}>
				<Newspaper size={16} />
				<span>ABOUT ME</span>
			</a>
			<a href="/projects/" class="nav-link" class:active={$page.url.pathname === '/projects/'}>
				<Terminal size={16} />
				<span>PROJECTS</span>
			</a>
			<a href="/blog/" class="nav-link" class:active={$page.url.pathname === '/blog/'}>
				<BookOpen size={16} />
				<span>BLOG</span>
			</a>
		</nav>
	</header>

	<main class="page-content">
		{@render children()}
	</main>

	<footer class="footer border-t">
		<div class="footer-edition">THE DARMAWAN GAZETTE &bull; PUBLISHED DAILY</div>
		<div>All rights reserved &copy; {new Date().getFullYear()} &bull; Made Kevin Darmawan</div>
		<div class="footer-links">
			<a href="https://github.com/kevintherm" target="_blank" rel="noopener noreferrer">
				<Github size={12} style="display: inline; vertical-align: middle; margin-right: 2px;" />
				<span>GitHub</span>
			</a>
			<a href="mailto:kevindrm0@gmail.com">
				<Mail size={12} style="display: inline; vertical-align: middle; margin-right: 2px;" />
				<span>Email</span>
			</a>
			<a href="https://medium.com/@kevindrm" target="_blank" rel="noopener noreferrer">
				<ExternalLink size={12} style="display: inline; vertical-align: middle; margin-right: 2px;" />
				<span>Medium</span>
			</a>
		</div>
	</footer>
</div>

<style>
	.masthead-container {
		margin-top: 1rem;
		margin-bottom: 2rem;
		text-align: center;
	}

	.masthead-top {
		display: flex;
		justify-content: space-between;
		align-items: center;
		font-family: var(--font-mono);
		font-size: 0.75rem;
		border-bottom: 1px solid var(--border-color);
		padding-bottom: 0.5rem;
		margin-bottom: 1rem;
	}

	.masthead-vol-no {
		letter-spacing: 0.1em;
		font-weight: bold;
	}

	.edition-notice {
		letter-spacing: 0.05em;
		font-weight: 500;
	}

	.theme-btn {
		background: none;
		border: 1px solid var(--border-color);
		color: var(--fg-ink);
		font-family: var(--font-mono);
		font-size: 0.7rem;
		padding: 0.25rem 0.6rem;
		cursor: pointer;
		display: inline-flex;
		align-items: center;
		gap: 0.4rem;
		transition: var(--theme-transition);
	}

	.theme-btn:hover {
		background-color: var(--fg-ink);
		color: var(--bg-paper);
	}

	.masthead-container h1 {
		font-family: var(--font-serif);
		font-size: 4.2rem;
		font-weight: 900;
		letter-spacing: -0.04em;
		margin: 0.75rem 0 1.25rem 0;
		text-transform: uppercase;
		line-height: 0.85;
	}

	@media (max-width: 768px) {
		.masthead-container h1 {
			font-size: 2.5rem;
		}
		.edition-notice {
			display: none;
		}
	}

	.masthead-meta-bar {
		display: flex;
		justify-content: space-between;
		align-items: center;
		padding: 0.6rem 0.5rem;
		font-family: var(--font-mono);
		font-size: 0.8rem;
		gap: 1rem;
		text-transform: uppercase;
	}

	@media (max-width: 768px) {
		.masthead-meta-bar {
			flex-direction: column;
			gap: 0.4rem;
			align-items: center;
			text-align: center;
			padding: 0.75rem 0.5rem;
		}
	}

	.meta-item {
		display: inline-flex;
		align-items: center;
		gap: 0.4rem;
	}

	.email-link {
		color: var(--fg-ink);
		text-decoration: none;
	}

	.email-link:hover {
		text-decoration: underline;
	}

	.nav-bar {
		display: flex;
		justify-content: center;
		gap: 3rem;
		padding: 0.75rem 0;
		margin-top: 1rem;
	}

	@media (max-width: 480px) {
		.nav-bar {
			gap: 1.25rem;
			justify-content: space-around;
		}
	}

	.nav-link {
		color: var(--fg-ink);
		text-decoration: none;
		font-family: var(--font-serif);
		font-size: 1.2rem;
		font-weight: 800;
		display: inline-flex;
		align-items: center;
		gap: 0.4rem;
		transition: var(--theme-transition);
		position: relative;
		padding: 0.2rem 0;
	}

	.nav-link::after {
		content: '';
		position: absolute;
		width: 100%;
		height: 2px;
		bottom: 0;
		left: 0;
		background-color: var(--fg-ink);
		transform: scaleX(0);
		transform-origin: bottom right;
		transition: transform 0.3s ease;
	}

	.nav-link:hover::after {
		transform: scaleX(1);
		transform-origin: bottom left;
	}

	.nav-link.active {
		border-bottom: 2px solid var(--fg-ink);
	}

	.nav-link.active::after {
		display: none;
	}

	.page-content {
		min-height: 40vh;
		padding: 1rem 0;
	}

	.footer {
		margin-top: 5rem;
		padding: 2.5rem 0;
		text-align: center;
		font-family: var(--font-mono);
		font-size: 0.75rem;
		text-transform: uppercase;
		color: var(--fg-ink-muted);
		border-top: 1px solid var(--border-color);
		display: flex;
		flex-direction: column;
		gap: 0.5rem;
	}

	.footer-edition {
		font-weight: bold;
		letter-spacing: 0.05em;
		color: var(--fg-ink);
		margin-bottom: 0.25rem;
	}

	.footer-links {
		display: flex;
		justify-content: center;
		gap: 2rem;
		margin-top: 0.75rem;
	}

	.footer-links a {
		color: var(--fg-ink-muted);
		text-decoration: none;
		display: inline-flex;
		align-items: center;
		gap: 0.3rem;
		transition: var(--theme-transition);
	}

	.footer-links a:hover {
		color: var(--fg-ink);
		text-decoration: underline;
	}
</style>
