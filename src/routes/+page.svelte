<script lang="ts">
	import {
		Mail,
		Cpu,
		Layers,
		Flame,
		FileCode,
		ExternalLink,
		ChevronRight,
		MessageSquare,
	} from "@lucide/svelte";

	const skillCategories = [
		{
			title: "Languages & Core",
			icon: FileCode,
			skills: [
				{
					name: "PHP",
					desc: "Server-side language for modern web engines.",
				},
				{
					name: "JavaScript",
					desc: "The standard programming language of the browser.",
				},
				{
					name: "Java",
					desc: "Robust object-oriented programming for back-end and Android.",
				},
				{
					name: "Kotlin",
					desc: "Modern expressive language for Android and multiplatform.",
				},
				{
					name: "Go",
					desc: "Fast, concurrent language for system APIs and microservices.",
				},
			],
		},
		{
			title: "Frameworks & UI Stacks",
			icon: Cpu,
			skills: [
				{
					name: "Laravel",
					desc: "Elegant PHP framework for building web systems.",
				},
				{
					name: "Svelte",
					desc: "High-performance compiler-based reactive UI framework.",
				},
				{
					name: "Vue.js",
					desc: "Intuitive progressive JavaScript UI framework.",
				},
				{
					name: "Flutter",
					desc: "Google's multi-platform UI framework for native apps.",
				},
				{
					name: "Jetpack Compose",
					desc: "Modern declarative UI toolkit for native Android.",
				},
			],
		},
	];
</script>

<svelte:head>
	<title>About — Made Kevin Darmawan</title>
</svelte:head>

<div class="newspaper-row">
	<!-- Left Main Section: Biography Story -->
	<section class="col-2 bio-story">
		<h2 class="story-headline">
			Developer Navigates the Full-Stack Web Landscape
		</h2>

		<div class="story-meta font-mono">
			<span>BY GAZETTE STAFF</span>
			<span>•</span>
			<span>READ TIME: 2 MIN</span>
		</div>

		<div class="story-content">
			<div class="bio-image-wrapper">
				<img
					src="/me.png"
					alt="Portrait of Made Kevin Darmawan"
					class="bio-image"
				/>
				<div class="image-caption font-mono">
					FIG I. Made Kevin Darmawan, photographed in Jakarta, 2024.
				</div>
			</div>

			<p class="drop-cap">
				Hi, I'm Made Kevin Darmawan, a full-stack web developer based in
				Jakarta. I love exploring new technologies, solving complex
				logical hurdles, and trying something new. Building elegant
				systems that make peoples' lives easier is my ultimate drive.
			</p>

			<p>
				My programming journey centers on crafting performant, clean
				code. Whether it is tuning back-end architectures, styling
				modern front-end layouts, or bridging the gap with lightweight
				state-management libraries, I enjoy finding the most optimal
				paths to bring ideas to life.
			</p>

			<p>
				Currently, I focus on creating high-quality web applications
				using modern, robust stacks. I believe that web experiences
				should be fast, accessible, and intuitive.
			</p>
		</div>

		<!-- Correspondence Section (Notice Box) -->
		<div class="correspondence-notice">
			<div class="notice-header">
				<MessageSquare size={14} />
				<span>OFFICIAL CORRESPONDENCE</span>
			</div>
			<div class="notice-body">
				<h3>Inquiries & Collaborations</h3>
				<p>
					The author is currently open to discussions, contract
					projects, and developer exchanges. Letters may be dispatched
					electronically.
				</p>
				<div style="text-align: center; margin-top: 1rem;">
					<a href="mailto:kevindrm0@gmail.com" class="btn-mono">
						<Mail size={16} />
						<span>WRITE AN EMAIL</span>
					</a>
				</div>
			</div>
		</div>
	</section>

	<!-- Right Column: Skills Classifieds -->
	<aside class="col-1 border-l skills-classifieds">
		<div class="section-headline">
			<Flame size={18} />
			<span>THE SKILLS BOARD</span>
		</div>

		<p class="section-intro font-serif">
			A categorized directory of technologies, architectures, and tools
			employed by the developer.
		</p>

		<div class="classifieds-list">
			{#each skillCategories as category}
				<div class="classified-section">
					<h3 class="category-title">
						<category.icon size={16} />
						<span>{category.title}</span>
					</h3>

					<div class="classified-box-container">
						{#each category.skills as skill}
							<div class="classified-box">
								<h4 class="skill-name">
									<ChevronRight size={12} class="bullet" />
									<span>{skill.name}</span>
								</h4>
								<p class="skill-desc font-mono">{skill.desc}</p>
							</div>
						{/each}
					</div>
				</div>
			{/each}
		</div>
	</aside>
</div>

<style>
	.bio-story {
		padding-right: 1rem;
	}

	.story-headline {
		font-size: 2.2rem;
		font-weight: 900;
		letter-spacing: -0.02em;
		margin-bottom: 0.5rem;
		line-height: 1.1;
		text-align: left;
	}

	.story-meta {
		font-size: 0.75rem;
		color: var(--fg-ink-muted);
		display: flex;
		gap: 0.5rem;
		margin-bottom: 1.5rem;
		border-bottom: 1px dashed var(--border-color);
		padding-bottom: 0.5rem;
	}

	.bio-image-wrapper {
		float: right;
		width: 45%;
		margin-left: 1.5rem;
		margin-bottom: 1rem;
		border: 1px solid var(--border-color);
		padding: 6px;
		background-color: var(--bg-paper);
		transition: var(--theme-transition);
	}

	@media (max-width: 600px) {
		.bio-image-wrapper {
			float: none;
			width: 100%;
			margin-left: 0;
			margin-bottom: 1.5rem;
		}
	}

	.bio-image {
		width: 100%;
		height: auto;
		display: block;
		filter: grayscale(1);
		transition: filter 0.5s ease;
	}

	.bio-image-wrapper:hover .bio-image {
		filter: grayscale(0);
	}

	.image-caption {
		font-size: 0.65rem;
		text-align: center;
		margin-top: 6px;
		color: var(--fg-ink-muted);
		line-height: 1.2;
		text-transform: uppercase;
	}

	.story-content p {
		margin-bottom: 1.5rem;
		line-height: 1.6;
		text-align: justify;
		text-justify: inter-word;
	}

	/* Correspondence Box */
	.correspondence-notice {
		border: 2px solid var(--border-color);
		margin-top: 3rem;
		background-color: var(--bg-paper);
		transition: var(--theme-transition);
	}

	.notice-header {
		background-color: var(--border-color);
		color: var(--bg-paper);
		padding: 0.4rem 0.75rem;
		font-family: var(--font-mono);
		font-size: 0.75rem;
		font-weight: bold;
		letter-spacing: 0.05em;
		display: flex;
		align-items: center;
		gap: 0.5rem;
		transition: var(--theme-transition);
	}

	.notice-body {
		padding: 1.25rem;
	}

	.notice-body h3 {
		font-size: 1.3rem;
		margin-bottom: 0.5rem;
		font-weight: 800;
	}

	.notice-body p {
		font-size: 0.95rem;
		color: var(--fg-ink-muted);
		text-align: left;
		margin-bottom: 1rem;
	}

	/* Skills Classifieds Aside */
	.skills-classifieds {
		padding-left: 1.5rem;
	}

	@media (max-width: 768px) {
		.skills-classifieds {
			padding-left: 0;
			margin-top: 2rem;
		}
	}

	.section-intro {
		font-style: italic;
		font-size: 1.1rem;
		color: var(--fg-ink-muted);
		line-height: 1.4;
		margin-bottom: 2rem;
		text-align: left;
	}

	.classifieds-list {
		display: flex;
		flex-direction: column;
		gap: 2rem;
	}

	.category-title {
		font-size: 1.2rem;
		font-weight: 800;
		border-bottom: 1px solid var(--border-color);
		padding-bottom: 0.2rem;
		margin-bottom: 0.75rem;
		display: flex;
		align-items: center;
		gap: 0.4rem;
		text-transform: uppercase;
	}

	.classified-box-container {
		display: flex;
		flex-direction: column;
		gap: 0.75rem;
	}

	.classified-box {
		border: 1px solid var(--border-color);
		padding: 0.6rem;
		background-color: var(--bg-paper);
		transition: var(--theme-transition);
	}

	.classified-box:hover {
		background-color: var(--fg-ink);
	}

	.classified-box:hover .skill-name,
	.classified-box:hover .skill-desc,
	.classified-box:hover :global(.bullet) {
		color: var(--bg-paper);
	}

	.skill-name {
		font-size: 1rem;
		font-weight: 700;
		margin-bottom: 0.2rem;
		display: flex;
		align-items: center;
		gap: 0.2rem;
	}

	.skill-name :global(.bullet) {
		color: var(--fg-ink-muted);
	}

	.skill-desc {
		font-size: 0.75rem;
		color: var(--fg-ink-muted);
		margin: 0;
		text-align: left;
		line-height: 1.3;
	}
</style>
