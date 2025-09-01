<script lang="ts">
	import { Map, Navigation, IncidentModal } from '$lib';
	import type { Marker } from 'leaflet';

	// Map reference
	let mapComponent: Map;
	let mapInstance: any = null;

	// Incident reporting state
	let showIncidentModal = false;
	let clickedPosition: [number, number] | null = null;
	let incidents: any[] = [];
	let incidentMarkers: Record<string, Marker> = {};

	// Navigation menu state
	let showNavMenu = false;
	let showFilters = false;

	// Handle map events
	function handleMapLoaded(event: Event) {
		const customEvent = event as CustomEvent;
		mapInstance = customEvent.detail.map;
		console.log('Map loaded:', mapInstance);
	}

	function handleMapClick(event: Event) {
		const customEvent = event as CustomEvent;
		const latlng = customEvent.detail.latlng;
		console.log('Map clicked at:', latlng);

		// Store clicked position for incident reporting
		clickedPosition = [latlng.lat, latlng.lng];
	}

	// Incident reporting functions
	function openIncidentModal() {
		showIncidentModal = true;
	}

	function handleIncidentSubmit(event: CustomEvent) {
		const incident = event.detail;

		// Use current map center as the initial position
		if (mapComponent) {
			const map = mapComponent.getMap();
			if (map) {
				const center = map.getCenter();
				incident.position = [center.lat, center.lng];
				console.log('Using map center:', incident.position);
			} else {
				incident.position = [40.7128, -74.006]; // Default fallback
			}
		} else if (clickedPosition) {
			incident.position = clickedPosition;
		} else {
			incident.position = [40.7128, -74.006]; // Default to NYC
		}

		// Add to incidents array
		incidents = [...incidents, incident];

		// Create marker on map
		if (mapComponent) {
			const marker = mapComponent.addIncidentMarker(incident);
			if (marker) {
				incidentMarkers[incident.id] = marker;

				// Handle marker drag events for draft incidents
				if (incident.status === 'draft') {
					marker.on('dragend', (e) => {
						const newPos = e.target.getLatLng();
						incident.position = [newPos.lat, newPos.lng];

						// Update incident in array
						incidents = incidents.map(inc =>
							inc.id === incident.id ? { ...inc, position: [newPos.lat, newPos.lng] } : inc
						);
					});

					// Show save tooltip on click for draft markers
					marker.on('click', () => {
						if (incident.status === 'draft') {
							showSaveTooltip(incident);
						}
					});
				}
			}
		}

		console.log('Incident created:', incident);
	}

	function showSaveTooltip(incident: any) {
		// Create a temporary tooltip popup
		const marker = incidentMarkers[incident.id];
		if (marker) {
			const savePopup = `
				<div style="text-align: center; padding: 8px;">
					<p style="margin: 0 0 8px 0; font-size: 12px;">Position the marker correctly</p>
					<div style="display: flex; gap: 8px; justify-content: center;">
						<button onclick="saveIncident('${incident.id}')" class="btn btn-primary btn-xs">Save</button>
						<button onclick="deleteIncident('${incident.id}')" class="btn btn-ghost btn-xs">Delete</button>
					</div>
				</div>
			`;
			marker.bindPopup(savePopup).openPopup();
		}
	}

	// Make functions globally available for popup buttons
	if (typeof window !== 'undefined') {
		(window as any).saveIncident = function(incidentId: string) {
			const incident = incidents.find(inc => inc.id === incidentId);
			if (incident) {
				incident.status = 'active';
				incidents = incidents.map(inc =>
					inc.id === incidentId ? { ...inc, status: 'active' } : inc
				);

				// Update marker to be non-draggable and update popup
				const marker = incidentMarkers[incidentId];
				if (marker) {
					// Remove draggable option
					(marker as any).dragging?.disable();
					marker.closePopup();

					// Update marker with new popup content
					mapComponent.removeMarker(marker);
					const newMarker = mapComponent.addIncidentMarker(incident);
					if (newMarker) {
						incidentMarkers[incidentId] = newMarker;
					}
				}

				console.log('Incident saved:', incident);
			}
		};

		(window as any).deleteIncident = function(incidentId: string) {
			const marker = incidentMarkers[incidentId];
			if (marker) {
				mapComponent.removeMarker(marker);
				delete incidentMarkers[incidentId];
			}
			incidents = incidents.filter(inc => inc.id !== incidentId);
			console.log('Incident deleted:', incidentId);
		};
	}

	function toggleNavMenu() {
		showNavMenu = !showNavMenu;
		if (showNavMenu) showFilters = false;
	}

	function toggleFilters() {
		showFilters = !showFilters;
		if (showFilters) showNavMenu = false;
	}
</script>

<svelte:head>
	<title>CommunityMap - Report and Track Local Hazards</title>
	<meta name="description" content="Report and track local hazards, emergencies, and incidents in real-time on an interactive map. No registration required." />
</svelte:head>

<!-- Full-screen map container -->
<main class="relative w-full h-screen overflow-hidden">
	<!-- Map component covering full screen -->
	<div class="absolute inset-0 z-0">
		<Map
			bind:this={mapComponent}
			height="100vh"
			width="100vw"
			on:mapLoaded={handleMapLoaded}
			on:mapClick={handleMapClick}
		/>
	</div>

	<!-- Floating navigation card - top left -->
	<div class="absolute top-4 left-4 z-50 pointer-events-auto">
		<div class="card bg-base-100/95 backdrop-blur-sm shadow-2xl border border-base-300">
			<div class="card-body p-3">
				<div class="flex items-center gap-2 mb-2">
					<button
						class="btn btn-ghost btn-sm"
						on:click={toggleNavMenu}
						aria-label="Toggle navigation menu"
					>
						<svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
							<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h7" />
						</svg>
					</button>
					<h2 class="text-sm font-semibold">Navigation</h2>
				</div>

				{#if showNavMenu}
					<div class="min-w-48">
						<ul class="menu menu-sm p-0">
							<Navigation mobile={true} />
						</ul>
					</div>
				{/if}
			</div>
		</div>
	</div>

	<!-- Floating controls card - top right -->
	<div class="absolute top-4 right-4 z-50 pointer-events-auto">
		<div class="card bg-base-100/95 backdrop-blur-sm shadow-2xl border border-base-300">
			<div class="card-body p-3">
				<div class="flex flex-col gap-2">
					<!-- Report Incident Button -->
					<button class="btn btn-primary btn-sm" on:click={openIncidentModal}>
						<svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
							<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v3m0 0v3m0-3h3m-3 0H9m12 0a9 9 0 11-18 0 9 9 0 0118 0z" />
						</svg>
						Report
					</button>

					<!-- Filter Toggle -->
					<button
						class="btn btn-outline btn-sm"
						on:click={toggleFilters}
					>
						<svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
							<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 4a1 1 0 011-1h16a1 1 0 011 1v2.586a1 1 0 01-.293.707l-6.414 6.414a1 1 0 00-.293.707V17l-4 4v-6.586a1 1 0 00-.293-.707L3.293 7.293A1 1 0 013 6.586V4z" />
						</svg>
						Filter
					</button>
				</div>
			</div>
		</div>
	</div>

	<!-- Floating filters panel - right side -->
	{#if showFilters}
		<div class="absolute top-20 right-4 z-[60] pointer-events-auto">
			<div class="card bg-base-100/95 backdrop-blur-sm shadow-2xl border border-base-300 w-64">
				<div class="card-body p-4">
					<div class="flex items-center justify-between mb-3">
						<h3 class="font-semibold">Filters</h3>
						<button
							class="btn btn-ghost btn-xs"
							on:click={() => showFilters = false}
							aria-label="Close filters"
						>
							<svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
								<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
							</svg>
						</button>
					</div>

					<div class="space-y-3">
						<!-- Incident Type Filter -->
						<div class="form-control">
							<label class="label" for="type-filter">
								<span class="label-text text-xs">Type</span>
							</label>
							<select id="type-filter" class="select select-bordered select-xs">
								<option value="">All Types</option>
								<option value="road-hazard">Road Hazard</option>
								<option value="crime">Crime</option>
								<option value="medical">Medical</option>
								<option value="environmental">Environmental</option>
								<option value="other">Other</option>
							</select>
						</div>

						<!-- Severity Filter -->
						<div class="form-control">
							<label class="label" for="severity-filter">
								<span class="label-text text-xs">Severity</span>
							</label>
							<select id="severity-filter" class="select select-bordered select-xs">
								<option value="">All Severities</option>
								<option value="critical">Critical</option>
								<option value="high">High</option>
								<option value="medium">Medium</option>
								<option value="low">Low</option>
							</select>
						</div>

						<!-- Time Range Filter -->
						<div class="form-control">
							<label class="label" for="time-filter">
								<span class="label-text text-xs">Time Range</span>
							</label>
							<select id="time-filter" class="select select-bordered select-xs">
								<option value="">All Time</option>
								<option value="1h">Last Hour</option>
								<option value="24h">Last 24 Hours</option>
								<option value="7d">Last Week</option>
								<option value="30d">Last Month</option>
							</select>
						</div>

						<!-- Apply/Clear Buttons -->
						<div class="flex gap-2 pt-2">
							<button class="btn btn-primary btn-xs flex-1">Apply</button>
							<button class="btn btn-ghost btn-xs flex-1">Clear</button>
						</div>
					</div>
				</div>
			</div>
		</div>
	{/if}

	<!-- Stats overlay - bottom left -->
	<div class="absolute bottom-4 left-4 z-50 pointer-events-auto">
		<div class="card bg-base-100/90 backdrop-blur-sm shadow-xl border border-base-300">
			<div class="card-body p-3">
				<div class="stats stats-horizontal stats-sm">
					<div class="stat">
						<div class="stat-title text-xs">Active</div>
						<div class="stat-value text-sm text-primary">0</div>
					</div>
					<div class="stat">
						<div class="stat-title text-xs">Today</div>
						<div class="stat-value text-sm text-secondary">0</div>
					</div>
				</div>
			</div>
		</div>
	</div>

	<!-- Incident Reporting Modal -->
	<IncidentModal
		bind:isOpen={showIncidentModal}
		initialPosition={clickedPosition}
		on:submit={handleIncidentSubmit}
		on:close={() => showIncidentModal = false}
	/>
</main>

<style>
	/* Ensure UI elements are always visible regardless of Leaflet state */
	:global(.leaflet-container) {
		z-index: 1 !important;
	}

	/* Prevent Leaflet dragging state from affecting our UI */
	:global(.leaflet-dragging) .absolute {
		visibility: visible !important;
		opacity: 1 !important;
		pointer-events: auto !important;
	}

	/* Ensure our UI elements stay on top during all Leaflet interactions */
	main > .absolute {
		position: absolute !important;
		z-index: 50 !important;
	}
</style>
