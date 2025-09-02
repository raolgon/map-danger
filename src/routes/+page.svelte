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
					<h2 class="text-sm font-semibold">
						CommiunityMap 
						<div class="badge badge-info">
							Beta
						</div>
					</h2>
				</div>

				{#if showNavMenu}
					<div class="min-w-48">
						<ul class="menu menu-sm p-0">
							<Navigation mobile={true} showReportButton={true} on:reportClick={openIncidentModal} />
						</ul>
					</div>
				{/if}
			</div>
		</div>
	</div>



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
