<script lang="ts">
	import { createEventDispatcher } from 'svelte';

	const dispatch = createEventDispatcher();

	export let incident: {
		id: string;
		title: string;
		description: string;
		type: string;
		severity: string;
		position: [number, number];
		timestamp: string;
		status: 'draft' | 'active';
	};

	export let isDragging = false;
	export let showSaveTooltip = false;

	const typeIcons: Record<string, string> = {
		'road-hazard': '🚧',
		'crime': '🚨',
		'medical': '🏥',
		'environmental': '🌿',
		'fire': '🔥',
		'flood': '🌊',
		'other': '⚠️'
	};

	const severityColors: Record<string, string> = {
		'low': '#22c55e',      // green
		'medium': '#f59e0b',   // amber
		'high': '#ef4444',     // red
		'critical': '#dc2626'  // dark red
	};

	function handleSave() {
		dispatch('save', incident);
	}

	function handleDelete() {
		if (confirm('Are you sure you want to delete this incident?')) {
			dispatch('delete', incident);
		}
	}

	function formatTimestamp(timestamp: string) {
		return new Date(timestamp).toLocaleString();
	}

	$: markerColor = severityColors[incident.severity] || severityColors.medium;
	$: typeIcon = typeIcons[incident.type] || typeIcons.other;
</script>

<!-- Marker Icon (this will be rendered by Leaflet) -->
<div class="incident-marker" data-severity={incident.severity} data-type={incident.type}>
	<div 
		class="marker-icon"
		style="background-color: {markerColor};"
	>
		<span class="marker-emoji">{typeIcon}</span>
		{#if incident.status === 'draft'}
			<div class="draft-indicator"></div>
		{/if}
	</div>
</div>

<!-- Save Tooltip (positioned by parent) -->
{#if showSaveTooltip && incident.status === 'draft'}
	<div class="save-tooltip">
		<div class="tooltip-content">
			<div class="flex items-center gap-2 mb-2">
				<span class="text-sm font-medium">Position the marker</span>
				{#if isDragging}
					<div class="badge badge-warning badge-xs">Dragging</div>
				{/if}
			</div>
			<p class="text-xs text-base-content/70 mb-3">
				Drag the marker to the exact location of the incident
			</p>
			<div class="flex gap-2">
				<button 
					class="btn btn-primary btn-xs flex-1"
					on:click={handleSave}
				>
					<svg xmlns="http://www.w3.org/2000/svg" class="h-3 w-3" fill="none" viewBox="0 0 24 24" stroke="currentColor">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
					</svg>
					Save
				</button>
				<button 
					class="btn btn-ghost btn-xs"
					on:click={handleDelete}
				>
					<svg xmlns="http://www.w3.org/2000/svg" class="h-3 w-3" fill="none" viewBox="0 0 24 24" stroke="currentColor">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
					</svg>
				</button>
			</div>
		</div>
	</div>
{/if}

<!-- Incident Info Popup (for active incidents) -->
{#if incident.status === 'active'}
	<div class="incident-popup">
		<div class="popup-header">
			<div class="flex items-center gap-2">
				<span class="text-lg">{typeIcon}</span>
				<h3 class="font-semibold text-sm">{incident.title}</h3>
			</div>
			<div class="badge {incident.severity === 'critical' ? 'badge-error' : incident.severity === 'high' ? 'badge-warning' : incident.severity === 'medium' ? 'badge-info' : 'badge-success'} badge-xs">
				{incident.severity}
			</div>
		</div>
		
		{#if incident.description}
			<p class="text-xs text-base-content/80 mt-2">{incident.description}</p>
		{/if}
		
		<div class="popup-footer">
			<span class="text-xs text-base-content/60">
				{formatTimestamp(incident.timestamp)}
			</span>
			<button 
				class="btn btn-ghost btn-xs text-error"
				on:click={handleDelete}
			>
				Report Abuse
			</button>
		</div>
	</div>
{/if}

<style>
	.incident-marker {
		position: relative;
		display: flex;
		align-items: center;
		justify-content: center;
	}

	.marker-icon {
		width: 32px;
		height: 32px;
		border-radius: 50% 50% 50% 0;
		transform: rotate(-45deg);
		display: flex;
		align-items: center;
		justify-content: center;
		border: 2px solid white;
		box-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
		position: relative;
		cursor: pointer;
	}

	.marker-emoji {
		transform: rotate(45deg);
		font-size: 14px;
		line-height: 1;
	}

	.draft-indicator {
		position: absolute;
		top: -2px;
		right: -2px;
		width: 8px;
		height: 8px;
		background-color: #fbbf24;
		border: 1px solid white;
		border-radius: 50%;
		animation: pulse 2s infinite;
	}

	.save-tooltip {
		position: absolute;
		bottom: 40px;
		left: 50%;
		transform: translateX(-50%);
		z-index: 1000;
	}

	.tooltip-content {
		background: white;
		border: 1px solid #e5e7eb;
		border-radius: 8px;
		padding: 12px;
		box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
		min-width: 200px;
		position: relative;
	}

	.tooltip-content::after {
		content: '';
		position: absolute;
		top: 100%;
		left: 50%;
		transform: translateX(-50%);
		border: 6px solid transparent;
		border-top-color: white;
	}

	.incident-popup {
		background: white;
		border: 1px solid #e5e7eb;
		border-radius: 8px;
		padding: 12px;
		box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
		min-width: 250px;
		max-width: 300px;
	}

	.popup-header {
		display: flex;
		align-items: center;
		justify-content: space-between;
		margin-bottom: 8px;
	}

	.popup-footer {
		display: flex;
		align-items: center;
		justify-content: space-between;
		margin-top: 12px;
		padding-top: 8px;
		border-top: 1px solid #f3f4f6;
	}

	@keyframes pulse {
		0%, 100% {
			opacity: 1;
		}
		50% {
			opacity: 0.5;
		}
	}

	/* Dragging state */
	.incident-marker[data-dragging="true"] .marker-icon {
		transform: rotate(-45deg) scale(1.1);
		box-shadow: 0 4px 16px rgba(0, 0, 0, 0.4);
	}
</style>
