<script lang="ts">
	import Navigation from './Navigation.svelte';

	// Props for customization
	export let title = 'CommunityMap';
	export let showNavigation = true;
</script>

<header class="navbar bg-base-100 shadow-lg border-b border-base-300 z-50">
	<div class="navbar-start">
		<!-- Mobile menu button -->
		<div class="dropdown lg:hidden">
			<div tabindex="0" role="button" class="btn btn-ghost btn-circle">
				<svg
					xmlns="http://www.w3.org/2000/svg"
					class="h-5 w-5"
					fill="none"
					viewBox="0 0 24 24"
					stroke="currentColor"
				>
					<path
						stroke-linecap="round"
						stroke-linejoin="round"
						stroke-width="2"
						d="M4 6h16M4 12h16M4 18h7"
					/>
				</svg>
			</div>
			{#if showNavigation}
				<!-- svelte-ignore a11y-no-noninteractive-tabindex -->
				<ul
					tabindex="0"
					class="menu menu-sm dropdown-content bg-base-100 rounded-box z-[1] mt-3 w-52 p-2 shadow-lg border border-base-300"
				>
					<Navigation mobile={true} />
				</ul>
			{/if}
		</div>

		<!-- Logo and title -->
		<a href="/" class="btn btn-ghost text-xl font-bold text-primary">
			<svg
				xmlns="http://www.w3.org/2000/svg"
				class="h-6 w-6 mr-2"
				fill="none"
				viewBox="0 0 24 24"
				stroke="currentColor"
			>
				<path
					stroke-linecap="round"
					stroke-linejoin="round"
					stroke-width="2"
					d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"
				/>
				<path
					stroke-linecap="round"
					stroke-linejoin="round"
					stroke-width="2"
					d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"
				/>
			</svg>
			{title}
		</a>
	</div>

	<!-- Desktop navigation -->
	{#if showNavigation}
		<div class="navbar-center hidden lg:flex">
			<ul class="menu menu-horizontal px-1">
				<Navigation mobile={false} />
			</ul>
		</div>
	{/if}

	<div class="navbar-end">
		<!-- Report incident button -->
		<button class="btn btn-primary btn-sm mr-2">
			<svg
				xmlns="http://www.w3.org/2000/svg"
				class="h-4 w-4 mr-1"
				fill="none"
				viewBox="0 0 24 24"
				stroke="currentColor"
			>
				<path
					stroke-linecap="round"
					stroke-linejoin="round"
					stroke-width="2"
					d="M12 9v3m0 0v3m0-3h3m-3 0H9m12 0a9 9 0 11-18 0 9 9 0 0118 0z"
				/>
			</svg>
			Report
		</button>

		<!-- Theme toggle -->
		<div class="dropdown dropdown-end">
			<div tabindex="0" role="button" class="btn btn-ghost btn-circle">
				<svg
					xmlns="http://www.w3.org/2000/svg"
					class="h-5 w-5"
					fill="none"
					viewBox="0 0 24 24"
					stroke="currentColor"
				>
					<path
						stroke-linecap="round"
						stroke-linejoin="round"
						stroke-width="2"
						d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z"
					/>
				</svg>
			</div>
			<!-- svelte-ignore a11y-no-noninteractive-tabindex -->
			<ul
				tabindex="0"
				class="dropdown-content menu bg-base-100 rounded-box z-[1] w-32 p-2 shadow-lg border border-base-300"
			>
				<li><button class="text-sm" data-theme="light">Light</button></li>
				<li><button class="text-sm" data-theme="dark">Dark</button></li>
				<li><button class="text-sm" data-theme="auto">Auto</button></li>
			</ul>
		</div>
	</div>
</header>

<style>
	/* Ensure header stays on top */
	header {
		position: sticky;
		top: 0;
		z-index: 1000;
	}
</style>
