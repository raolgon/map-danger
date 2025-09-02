<script lang="ts">
	import { Header } from '$lib';
	import { goto } from '$app/navigation';

	function handleReportClick() {
		// Navigate to the main map page for incident reporting
		goto('/');
	}
</script>

<svelte:head>
	<title>About - CommunityMap</title>
	<meta name="description" content="Learn about CommunityMap - a free, open-source platform for reporting and tracking local hazards" />
</svelte:head>

<div class="min-h-screen flex flex-col">
	<Header on:reportClick={handleReportClick} />
	<main class="flex-1 container mx-auto px-4 py-8">
	<!-- Hero Section -->
	<section class="text-center mb-12">
		<h1 class="text-4xl font-bold mb-4">About CommunityMap</h1>
		<p class="text-xl text-base-content/70 max-w-3xl mx-auto">
			A free, open-source platform designed to empower communities by enabling real-time reporting
			and tracking of local hazards, emergencies, and incidents. No registration required.
		</p>
	</section>

	<!-- Mission Section -->
	<section class="mb-12">
		<div class="card bg-gradient-to-r from-primary to-secondary text-primary-content shadow-xl">
			<div class="card-body text-center">
				<h2 class="card-title text-3xl justify-center mb-4">Our Mission</h2>
				<p class="text-lg opacity-90 max-w-4xl mx-auto">
					To provide a universally accessible platform where any community member can instantly 
					identify and communicate potential dangers, ensuring immediate awareness and action. 
					We believe safety information should be free, fast, and accessible to everyone.
				</p>
			</div>
		</div>
	</section>

	<!-- Features Grid -->
	<section class="mb-12">
		<h2 class="text-3xl font-bold text-center mb-8">Key Features</h2>
		<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
			<div class="card bg-base-100 shadow-lg">
				<div class="card-body text-center">
					<svg xmlns="http://www.w3.org/2000/svg" class="h-12 w-12 mx-auto text-primary mb-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z" />
					</svg>
					<h3 class="card-title justify-center">Lightning Fast</h3>
					<p class="text-base-content/70">
						Optimized for 2G networks and low-end devices. Report incidents in under 5 seconds.
					</p>
				</div>
			</div>

			<div class="card bg-base-100 shadow-lg">
				<div class="card-body text-center">
					<svg xmlns="http://www.w3.org/2000/svg" class="h-12 w-12 mx-auto text-primary mb-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z" />
					</svg>
					<h3 class="card-title justify-center">Privacy First</h3>
					<p class="text-base-content/70">
						No registration required. No personal data collected. Your privacy is protected.
					</p>
				</div>
			</div>

			<div class="card bg-base-100 shadow-lg">
				<div class="card-body text-center">
					<svg xmlns="http://www.w3.org/2000/svg" class="h-12 w-12 mx-auto text-primary mb-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
					</svg>
					<h3 class="card-title justify-center">Real-time Updates</h3>
					<p class="text-base-content/70">
						See incidents as they happen. Real-time map updates keep everyone informed.
					</p>
				</div>
			</div>

			<div class="card bg-base-100 shadow-lg">
				<div class="card-body text-center">
					<svg xmlns="http://www.w3.org/2000/svg" class="h-12 w-12 mx-auto text-primary mb-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 12a9 9 0 01-9 9m9-9a9 9 0 00-9-9m9 9H3m9 9v-9m0-9v9" />
					</svg>
					<h3 class="card-title justify-center">Universal Access</h3>
					<p class="text-base-content/70">
						Works on any device with a web browser. No app downloads required.
					</p>
				</div>
			</div>

			<div class="card bg-base-100 shadow-lg">
				<div class="card-body text-center">
					<svg xmlns="http://www.w3.org/2000/svg" class="h-12 w-12 mx-auto text-primary mb-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4" />
					</svg>
					<h3 class="card-title justify-center">Open Source</h3>
					<p class="text-base-content/70">
						Transparent, community-driven development. Contribute on GitHub.
					</p>
				</div>
			</div>

			<div class="card bg-base-100 shadow-lg">
				<div class="card-body text-center">
					<svg xmlns="http://www.w3.org/2000/svg" class="h-12 w-12 mx-auto text-primary mb-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />
					</svg>
					<h3 class="card-title justify-center">Community Moderated</h3>
					<p class="text-base-content/70">
						Community-driven moderation ensures quality and prevents abuse.
					</p>
				</div>
			</div>
		</div>
	</section>

	<!-- Technology Stack -->
	<section class="mb-12">
		<h2 class="text-3xl font-bold text-center mb-8">Built With Modern Technology</h2>
		<div class="card bg-base-100 shadow-lg">
			<div class="card-body">
				<div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
					<div>
						<h4 class="font-semibold mb-2">Frontend</h4>
						<p class="text-sm text-base-content/70">SvelteKit</p>
						<p class="text-sm text-base-content/70">Tailwind CSS</p>
						<p class="text-sm text-base-content/70">DaisyUI</p>
					</div>
					<div>
						<h4 class="font-semibold mb-2">Mapping</h4>
						<p class="text-sm text-base-content/70">MapLibre GL JS</p>
						<p class="text-sm text-base-content/70">OpenStreetMap</p>
					</div>
					<div>
						<h4 class="font-semibold mb-2">Backend</h4>
						<p class="text-sm text-base-content/70">Supabase</p>
						<p class="text-sm text-base-content/70">PostgreSQL</p>
						<p class="text-sm text-base-content/70">Real-time</p>
					</div>
					<div>
						<h4 class="font-semibold mb-2">Deployment</h4>
						<p class="text-sm text-base-content/70">Vercel</p>
						<p class="text-sm text-base-content/70">CDN</p>
						<p class="text-sm text-base-content/70">Edge Functions</p>
					</div>
				</div>
			</div>
		</div>
	</section>

	<!-- How It Works -->
	<section class="mb-12">
		<h2 class="text-3xl font-bold text-center mb-8">How It Works</h2>
		<div class="steps steps-vertical lg:steps-horizontal w-full">
			<div class="step step-primary">
				<div class="text-center">
					<h3 class="font-semibold">Spot an Issue</h3>
					<p class="text-sm text-base-content/70">Notice a hazard or emergency in your area</p>
				</div>
			</div>
			<div class="step step-primary">
				<div class="text-center">
					<h3 class="font-semibold">Click the Map</h3>
					<p class="text-sm text-base-content/70">Click on the location where the incident occurred</p>
				</div>
			</div>
			<div class="step step-primary">
				<div class="text-center">
					<h3 class="font-semibold">Fill the Form</h3>
					<p class="text-sm text-base-content/70">Provide details about the incident</p>
				</div>
			</div>
			<div class="step step-primary">
				<div class="text-center">
					<h3 class="font-semibold">Help Others</h3>
					<p class="text-sm text-base-content/70">Your report appears instantly for everyone to see</p>
				</div>
			</div>
		</div>
	</section>

	<!-- Call to Action -->
	<section class="text-center">
		<div class="card bg-base-200 shadow-lg">
			<div class="card-body">
				<h2 class="card-title text-2xl justify-center mb-4">Ready to Make Your Community Safer?</h2>
				<p class="text-base-content/70 mb-6">
					Start reporting incidents and help keep your community informed and safe.
				</p>
				<div class="flex flex-col sm:flex-row gap-4 justify-center">
					<a href="/" class="btn btn-primary">
						<svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
							<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
							<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
						</svg>
						View Map
					</a>
					<a href="/incidents" class="btn btn-outline">
						<svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
							<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
						</svg>
						Browse Incidents
					</a>
				</div>
			</div>
		</div>
	</section>
</main>
</div>
