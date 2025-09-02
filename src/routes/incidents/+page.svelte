<script lang="ts">
	import { Header } from '$lib';
	import { goto } from '$app/navigation';

	function handleReportClick() {
		// Navigate to the main map page for incident reporting
		goto('/');
	}

	// Placeholder data for incidents
	const incidents = [
		{
			id: 1,
			title: 'Road Closure - Main St',
			type: 'Road Hazard',
			severity: 'High',
			timestamp: '2025-08-30T10:30:00Z',
			location: 'Main St & 1st Ave',
			description: 'Water main break causing road closure',
			status: 'Active'
		},
		{
			id: 2,
			title: 'Fallen Tree',
			type: 'Environmental',
			severity: 'Medium',
			timestamp: '2025-08-30T09:15:00Z',
			location: 'Oak Park',
			description: 'Large tree blocking pedestrian path',
			status: 'Resolved'
		}
	];

	function getSeverityColor(severity: string) {
		switch (severity.toLowerCase()) {
			case 'critical': return 'badge-error';
			case 'high': return 'badge-warning';
			case 'medium': return 'badge-info';
			case 'low': return 'badge-success';
			default: return 'badge-neutral';
		}
	}

	function getTypeIcon(type: string) {
		switch (type.toLowerCase()) {
			case 'road hazard': return 'M9 17a2 2 0 11-4 0 2 2 0 014 0zM21 17a2 2 0 11-4 0 2 2 0 014 0zM13 16v6h4l2-2V8l-2-2H9L7 8v8h2';
			case 'crime': return 'M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-2.5L13.732 4c-.77-.833-1.732-.833-2.464 0L4.35 16.5c-.77.833.192 2.5 1.732 2.5z';
			case 'medical': return 'M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z';
			case 'environmental': return 'M5 3v4M3 5h4M6 17v4m-2-2h4m5-16l2.286 6.857L21 12l-5.714 2.143L13 21l-2.286-6.857L5 12l5.714-2.143L13 3z';
			default: return 'M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z';
		}
	}

	function formatTimestamp(timestamp: string) {
		return new Date(timestamp).toLocaleString();
	}
</script>

<svelte:head>
	<title>Incidents - CommunityMap</title>
	<meta name="description" content="View all reported incidents and hazards in your community" />
</svelte:head>

<div class="min-h-screen flex flex-col">
	<Header on:reportClick={handleReportClick} />
	<main class="flex-1 container mx-auto px-4 py-8">
	<div class="mb-8">
		<h1 class="text-3xl font-bold mb-4">Reported Incidents</h1>
		<p class="text-base-content/70">
			View and track all reported incidents in your community. Click on any incident to see more details.
		</p>
	</div>

	<!-- Filters -->
	<div class="card bg-base-100 shadow-lg mb-6">
		<div class="card-body">
			<h2 class="card-title mb-4">Filters</h2>
			<div class="flex flex-wrap gap-4">
				<div class="form-control">
					<label class="label" for="type-filter">
						<span class="label-text">Type</span>
					</label>
					<select id="type-filter" class="select select-bordered w-full max-w-xs">
						<option value="">All Types</option>
						<option value="road-hazard">Road Hazard</option>
						<option value="crime">Crime</option>
						<option value="medical">Medical</option>
						<option value="environmental">Environmental</option>
						<option value="other">Other</option>
					</select>
				</div>
				
				<div class="form-control">
					<label class="label" for="severity-filter">
						<span class="label-text">Severity</span>
					</label>
					<select id="severity-filter" class="select select-bordered w-full max-w-xs">
						<option value="">All Severities</option>
						<option value="critical">Critical</option>
						<option value="high">High</option>
						<option value="medium">Medium</option>
						<option value="low">Low</option>
					</select>
				</div>

				<div class="form-control">
					<label class="label" for="status-filter">
						<span class="label-text">Status</span>
					</label>
					<select id="status-filter" class="select select-bordered w-full max-w-xs">
						<option value="">All Statuses</option>
						<option value="active">Active</option>
						<option value="resolved">Resolved</option>
						<option value="verified">Verified</option>
					</select>
				</div>

				<div class="form-control">
					<label class="label" for="search">
						<span class="label-text">Search</span>
					</label>
					<input 
						id="search"
						type="text" 
						placeholder="Search incidents..." 
						class="input input-bordered w-full max-w-xs" 
					/>
				</div>
			</div>
		</div>
	</div>

	<!-- Incidents List -->
	<div class="space-y-4">
		{#each incidents as incident}
			<div class="card bg-base-100 shadow-lg hover:shadow-xl transition-shadow">
				<div class="card-body">
					<div class="flex justify-between items-start">
						<div class="flex-1">
							<div class="flex items-center gap-3 mb-2">
								<svg
									xmlns="http://www.w3.org/2000/svg"
									class="h-5 w-5 text-primary"
									fill="none"
									viewBox="0 0 24 24"
									stroke="currentColor"
								>
									<path
										stroke-linecap="round"
										stroke-linejoin="round"
										stroke-width="2"
										d={getTypeIcon(incident.type)}
									/>
								</svg>
								<h3 class="card-title text-lg">{incident.title}</h3>
								<div class="badge {getSeverityColor(incident.severity)}">{incident.severity}</div>
							</div>
							
							<p class="text-base-content/70 mb-3">{incident.description}</p>
							
							<div class="flex flex-wrap gap-4 text-sm text-base-content/60">
								<div class="flex items-center gap-1">
									<svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
										<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
										<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
									</svg>
									{incident.location}
								</div>
								<div class="flex items-center gap-1">
									<svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
										<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
									</svg>
									{formatTimestamp(incident.timestamp)}
								</div>
								<div class="flex items-center gap-1">
									<svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
										<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 7h.01M7 3h5c.512 0 1.024.195 1.414.586l7 7a2 2 0 010 2.828l-7 7a2 2 0 01-2.828 0l-7-7A1.994 1.994 0 013 12V7a4 4 0 014-4z" />
									</svg>
									{incident.type}
								</div>
							</div>
						</div>
						
						<div class="flex flex-col items-end gap-2">
							<div class="badge {incident.status === 'Active' ? 'badge-warning' : 'badge-success'}">
								{incident.status}
							</div>
							<div class="flex gap-2">
								<button class="btn btn-sm btn-outline">View on Map</button>
								<button class="btn btn-sm btn-error btn-outline">Report Abuse</button>
							</div>
						</div>
					</div>
				</div>
			</div>
		{/each}
	</div>

	<!-- Empty state -->
	{#if incidents.length === 0}
		<div class="text-center py-12">
			<svg xmlns="http://www.w3.org/2000/svg" class="h-16 w-16 mx-auto text-base-content/30 mb-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
				<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
			</svg>
			<h3 class="text-xl font-semibold mb-2">No incidents found</h3>
			<p class="text-base-content/60 mb-4">No incidents match your current filters.</p>
			<a href="/" class="btn btn-primary">View Map</a>
		</div>
	{/if}
</main>
</div>
