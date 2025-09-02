<script lang="ts">
	import { onMount, onDestroy } from 'svelte';
	import { browser } from '$app/environment';
	import type { Map as LeafletMap, LatLngExpression, Marker } from 'leaflet';

	// Props for map configuration
	export let center: [number, number] = [40.7128, -74.006]; // Default to NYC (lat, lng for Leaflet)
	export let zoom = 10;
	export let height = '100%';
	export let width = '100%';

	let mapContainer: HTMLDivElement;
	let map: LeafletMap | null = null;
	let L: any = null;

	// Map initialization
	onMount(async () => {
		if (!browser) return;

		try {
			// Dynamic import for better performance
			L = await import('leaflet');

			// Import CSS
			await import('leaflet/dist/leaflet.css');

			// Fix for default markers in Leaflet
			delete (L.Icon.Default.prototype as any)._getIconUrl;
			L.Icon.Default.mergeOptions({
				iconRetinaUrl: 'https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/images/marker-icon-2x.png',
				iconUrl: 'https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/images/marker-icon.png',
				shadowUrl: 'https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/images/marker-shadow.png',
			});

			// Create map with performance optimizations
			map = L.map(mapContainer, {
				center: center as LatLngExpression,
				zoom: zoom,
				zoomControl: false, // We'll add custom controls
				attributionControl: true,
				// Performance optimizations
				preferCanvas: true, // Better performance on mobile
				fadeAnimation: false, // Disable fade for better performance
				zoomAnimation: true, // Keep zoom animation as it's smooth
				markerZoomAnimation: false, // Disable marker animations
				maxZoom: 18,
				minZoom: 1
			});

			// Add OpenStreetMap tiles with performance optimizations
			L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', {
				attribution: '© OpenStreetMap contributors',
				maxZoom: 18,
				tileSize: 256,
				// Performance optimizations
				updateWhenIdle: true, // Only update tiles when map is idle
				updateWhenZooming: false, // Don't update during zoom
				keepBuffer: 2, // Keep fewer tiles in memory
				crossOrigin: true
			}).addTo(map);

			// Add zoom controls in top-right
			L.control.zoom({
				position: 'topright'
			}).addTo(map);

			// Add scale control
			L.control.scale({
				position: 'bottomleft',
				metric: true,
				imperial: true
			}).addTo(map);

			// Map event handlers
			if (map) {
				map.whenReady(() => {
					console.log('Map loaded successfully');
					// Dispatch custom event for parent components
					mapContainer.dispatchEvent(new CustomEvent('mapLoaded', { detail: { map } }));
				});

				map.on('click', (e) => {
					console.log('Map clicked at:', e.latlng);
					// Dispatch click event for incident reporting
					mapContainer.dispatchEvent(new CustomEvent('mapClick', {
						detail: {
							latlng: e.latlng,
							containerPoint: e.containerPoint
						}
					}));
				});
			}

			// Add geolocation functionality
			if (navigator.geolocation) {
				const geoButton = L.control({ position: 'topright' });
				geoButton.onAdd = function() {
					const div = L.DomUtil.create('div', 'leaflet-bar leaflet-control leaflet-control-custom');
					div.innerHTML = '<button style="background: white; width: 30px; height: 30px; border: none; cursor: pointer;" title="Find my location">📍</button>';
					div.onclick = function() {
						navigator.geolocation.getCurrentPosition(
							(position) => {
								const lat = position.coords.latitude;
								const lng = position.coords.longitude;
								map?.setView([lat, lng], 15);

								// Add a marker for user location
								if (L && map) {
									L.marker([lat, lng])
										.addTo(map)
										.bindPopup('You are here!')
										.openPopup();
								}
							},
							(error) => {
								console.error('Geolocation error:', error);
								alert('Unable to get your location');
							}
						);
					};
					return div;
				};
				geoButton.addTo(map);
			}

		} catch (error) {
			console.error('Failed to load map:', error);
		}
	});

	// Cleanup on component destroy
	onDestroy(() => {
		if (map) {
			map.remove();
			map = null;
		}
	});

	// Reactive statements for prop changes
	$: if (map && center) {
		map.setView(center as LatLngExpression, map.getZoom());
	}

	$: if (map && zoom) {
		map.setZoom(zoom);
	}

	// Public methods for parent components
	export function getMap(): LeafletMap | null {
		return map;
	}

	export function flyTo(center: [number, number], zoom?: number) {
		if (map) {
			map.flyTo(center as LatLngExpression, zoom || map.getZoom());
		}
	}

	export function addMarker(latlng: [number, number], options?: any): Marker | null {
		if (!map || !L) return null;

		const marker = L.marker(latlng as LatLngExpression, options).addTo(map);
		return marker;
	}

	export function addPopupMarker(latlng: [number, number], popupContent: string, options?: any): Marker | null {
		if (!map || !L) return null;

		const marker = L.marker(latlng as LatLngExpression, options)
			.addTo(map)
			.bindPopup(popupContent);
		return marker;
	}

	export function addIncidentMarker(incident: any): Marker | null {
		if (!map || !L) return null;

		// Create custom icon based on incident type and severity
		const severityColors: Record<string, string> = {
			'low': '#22c55e',
			'medium': '#f59e0b',
			'high': '#ef4444',
			'critical': '#dc2626'
		};

		const typeIcons: Record<string, string> = {
			'road-hazard': '🚧',
			'crime': '🚨',
			'medical': '🏥',
			'environmental': '🌿',
			'fire': '🔥',
			'flood': '🌊',
			'other': '⚠️'
		};

		const color = severityColors[incident.severity] || severityColors.medium;
		const icon = typeIcons[incident.type] || typeIcons.other;

		// Create custom HTML for the marker
		const markerHtml = `
			<div class="incident-marker-container" style="position: relative;">
				<div class="incident-marker-icon" style="
					width: 32px;
					height: 32px;
					background-color: ${color};
					border: 2px solid white;
					border-radius: 50% 50% 50% 0;
					transform: rotate(-45deg);
					display: flex;
					align-items: center;
					justify-content: center;
					box-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
					cursor: pointer;
				">
					<span style="transform: rotate(45deg); font-size: 14px;">${icon}</span>
					${incident.status === 'draft' ? `
						<div style="
							position: absolute;
							top: -2px;
							right: -2px;
							width: 8px;
							height: 8px;
							background-color: #fbbf24;
							border: 1px solid white;
							border-radius: 50%;
							animation: pulse 2s infinite;
						"></div>
					` : ''}
				</div>
			</div>
		`;

		const customIcon = L.divIcon({
			html: markerHtml,
			className: 'custom-incident-marker',
			iconSize: [32, 32],
			iconAnchor: [16, 32],
			popupAnchor: [0, -32]
		});

		const marker = L.marker(incident.position as LatLngExpression, {
			icon: customIcon,
			draggable: incident.status === 'draft'
		}).addTo(map);

		// Add popup content
		const popupContent = `
			<div class="incident-popup" style="min-width: 200px;">
				<div style="display: flex; align-items: center; justify-content: space-between; margin-bottom: 8px;">
					<div style="display: flex; align-items: center; gap: 8px;">
						<span style="font-size: 16px;">${icon}</span>
						<h3 style="font-weight: 600; margin: 0; font-size: 14px;">${incident.title}</h3>
					</div>
					<span class="badge badge-${incident.severity === 'critical' ? 'error' : incident.severity === 'high' ? 'warning' : incident.severity === 'medium' ? 'info' : 'success'} badge-xs">
						${incident.severity}
					</span>
				</div>
				${incident.description ? `<p style="font-size: 12px; color: #666; margin: 8px 0;">${incident.description}</p>` : ''}
				<div style="display: flex; align-items: center; justify-content: space-between; margin-top: 12px; padding-top: 8px; border-top: 1px solid #f3f4f6; font-size: 11px; color: #999;">
					<span>${new Date(incident.timestamp).toLocaleString()}</span>
					${incident.status === 'active' ? '<button class="btn btn-ghost btn-xs text-error">Report Abuse</button>' : ''}
				</div>
			</div>
		`;

		marker.bindPopup(popupContent);

		// Store incident data with marker
		(marker as any).incidentData = incident;

		return marker;
	}

	export function removeMarker(marker: Marker) {
		if (map && marker) {
			map.removeLayer(marker);
		}
	}
</script>

<!-- Map container -->
<!-- svelte-ignore a11y-no-static-element-interactions -->
<div
	bind:this={mapContainer}
	class="relative overflow-hidden rounded-lg w-full h-full"
	style="width: {width}; height: {height};"
>
	<!-- Loading indicator -->
	{#if !map}
		<div class="absolute inset-0 flex flex-col items-center justify-center z-10 bg-base-100/50 backdrop-blur-sm">
			<div class="loading loading-spinner loading-lg text-primary"></div>
			<p class="text-sm text-base-content/70 mt-2">Loading map...</p>
		</div>
	{/if}
</div>
