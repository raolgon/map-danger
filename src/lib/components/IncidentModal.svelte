<script lang="ts">
	import { createEventDispatcher } from 'svelte';

	const dispatch = createEventDispatcher();

	export let isOpen = false;
	export let initialPosition: [number, number] | null = null;

	let title = '';
	let description = '';
	let incidentType = 'road-hazard';
	let severity = 'medium';

	const incidentTypes = [
		{ value: 'road-hazard', label: 'Road Hazard', icon: '🚧' },
		{ value: 'crime', label: 'Crime', icon: '🚨' },
		{ value: 'medical', label: 'Medical Emergency', icon: '🏥' },
		{ value: 'environmental', label: 'Environmental', icon: '🌿' },
		{ value: 'fire', label: 'Fire', icon: '🔥' },
		{ value: 'flood', label: 'Flood', icon: '🌊' },
		{ value: 'other', label: 'Other', icon: '⚠️' }
	];

	const severityLevels = [
		{ value: 'low', label: 'Low', color: 'badge-success' },
		{ value: 'medium', label: 'Medium', color: 'badge-warning' },
		{ value: 'high', label: 'High', color: 'badge-error' },
		{ value: 'critical', label: 'Critical', color: 'badge-error' }
	];

	function handleSubmit() {
		if (!title.trim()) {
			alert('Please enter a title for the incident');
			return;
		}

		const incident = {
			id: Date.now().toString(),
			title: title.trim(),
			description: description.trim(),
			type: incidentType,
			severity,
			position: initialPosition,
			timestamp: new Date().toISOString(),
			status: 'draft' // Will be 'active' after position is confirmed
		};

		dispatch('submit', incident);
		closeModal();
	}

	function closeModal() {
		isOpen = false;
		title = '';
		description = '';
		incidentType = 'road-hazard';
		severity = 'medium';
		dispatch('close');
	}

	function handleBackdropClick(event: MouseEvent) {
		if (event.target === event.currentTarget) {
			closeModal();
		}
	}
</script>

{#if isOpen}
	<!-- Modal backdrop -->
	<div 
		class="fixed inset-0 bg-black/50 backdrop-blur-sm z-[100] flex items-center justify-center p-4"
		on:click={handleBackdropClick}
		role="dialog"
		aria-modal="true"
		aria-labelledby="modal-title"
	>
		<!-- Modal content -->
		<div class="card bg-base-100 w-full max-w-md shadow-2xl">
			<div class="card-body">
				<!-- Header -->
				<div class="flex items-center justify-between mb-4">
					<h2 id="modal-title" class="card-title text-lg">
						<svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-primary" fill="none" viewBox="0 0 24 24" stroke="currentColor">
							<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v3m0 0v3m0-3h3m-3 0H9m12 0a9 9 0 11-18 0 9 9 0 0118 0z" />
						</svg>
						Report Incident
					</h2>
					<button 
						class="btn btn-ghost btn-sm btn-circle"
						on:click={closeModal}
						aria-label="Close modal"
					>
						<svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
							<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
						</svg>
					</button>
				</div>

				<!-- Form -->
				<form on:submit|preventDefault={handleSubmit} class="space-y-4">
					<!-- Title -->
					<div class="form-control">
						<label class="label" for="incident-title">
							<span class="label-text font-medium">Title *</span>
						</label>
						<input 
							id="incident-title"
							type="text" 
							bind:value={title}
							placeholder="Brief description of the incident"
							class="input input-bordered w-full"
							maxlength="100"
							required
						/>
						<label class="label">
							<span class="label-text-alt text-base-content/60">{title.length}/100 characters</span>
						</label>
					</div>

					<!-- Incident Type -->
					<div class="form-control">
						<label class="label" for="incident-type">
							<span class="label-text font-medium">Type</span>
						</label>
						<select 
							id="incident-type"
							bind:value={incidentType}
							class="select select-bordered w-full"
						>
							{#each incidentTypes as type}
								<option value={type.value}>{type.icon} {type.label}</option>
							{/each}
						</select>
					</div>

					<!-- Severity -->
					<div class="form-control">
						<label class="label" for="incident-severity">
							<span class="label-text font-medium">Severity</span>
						</label>
						<select 
							id="incident-severity"
							bind:value={severity}
							class="select select-bordered w-full"
						>
							{#each severityLevels as level}
								<option value={level.value}>{level.label}</option>
							{/each}
						</select>
					</div>

					<!-- Description -->
					<div class="form-control">
						<label class="label" for="incident-description">
							<span class="label-text font-medium">Description</span>
						</label>
						<textarea 
							id="incident-description"
							bind:value={description}
							placeholder="Provide more details about the incident..."
							class="textarea textarea-bordered w-full h-24 resize-none"
							maxlength="500"
						></textarea>
						<label class="label">
							<span class="label-text-alt text-base-content/60">{description.length}/500 characters</span>
						</label>
					</div>

					<!-- Info message -->
					<div class="alert alert-info">
						<svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
							<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
						</svg>
						<span class="text-sm">After submitting, you'll be able to drag the marker to the exact location and save it.</span>
					</div>

					<!-- Actions -->
					<div class="flex gap-3 pt-2">
						<button 
							type="button"
							class="btn btn-ghost flex-1"
							on:click={closeModal}
						>
							Cancel
						</button>
						<button 
							type="submit"
							class="btn btn-primary flex-1"
							disabled={!title.trim()}
						>
							Create Marker
						</button>
					</div>
				</form>
			</div>
		</div>
	</div>
{/if}

<style>
	/* Ensure modal appears above everything */
	:global(body:has(.fixed.z-\[100\])) {
		overflow: hidden;
	}
</style>
