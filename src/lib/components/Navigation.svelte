<script lang="ts">
	import { page } from '$app/stores';

	export let mobile = false;

	// Navigation items based on PRD requirements
	const navItems = [
		{
			href: '/',
			label: 'Map',
			icon: 'M9 20l-5.447-2.724A1 1 0 013 16.382V5.618a1 1 0 011.447-.894L9 7m0 13l6-3m-6 3V7m6 10l4.553 2.276A1 1 0 0021 18.382V7.618a1 1 0 00-1.447-.894L15 4m0 13V4m0 0L9 7'
		},
		{
			href: '/incidents',
			label: 'Incidents',
			icon: 'M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-2.5L13.732 4c-.77-.833-1.732-.833-2.464 0L4.35 16.5c-.77.833.192 2.5 1.732 2.5z'
		},
		{
			href: '/about',
			label: 'About',
			icon: 'M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z'
		}
	];

	// Check if current route is active
	function isActive(href: string): boolean {
		if (href === '/') {
			return $page.url.pathname === '/';
		}
		return $page.url.pathname.startsWith(href);
	}
</script>

{#each navItems as item}
	<li>
		<a
			href={item.href}
			class="flex items-center gap-2 {mobile ? 'text-sm' : ''} {isActive(item.href) ? 'bg-primary text-primary-content' : 'hover:bg-base-200'}"
			aria-current={isActive(item.href) ? 'page' : undefined}
		>
			<svg
				xmlns="http://www.w3.org/2000/svg"
				class="h-4 w-4"
				fill="none"
				viewBox="0 0 24 24"
				stroke="currentColor"
			>
				<path
					stroke-linecap="round"
					stroke-linejoin="round"
					stroke-width="2"
					d={item.icon}
				/>
			</svg>
			{item.label}
		</a>
	</li>
{/each}


