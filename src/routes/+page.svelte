<script lang="ts">
	import { onMount } from 'svelte';
	import StatusBadge from '#lib/components/StatusBadge.svelte';
	import CustomerModal from '#lib/components/CustomerModal.svelte';



	interface Customer {
		id: number;
		name: string;
		email: string;
		status: 'ACTIVE' | 'PENDING' | 'BLOCKED' | string;
		created_at: string;
	}

	let customers = $state<Customer[]>([]);
	let loading = $state<boolean>(true);
	let error = $state<string | null>(null);

	let statusFilter = $state<string>('ALL');
	let searchEmail = $state<string>('');
	let selectedCustomer = $state<Customer | null>(null);

	async function fetchCustomers() {
		loading = true;
		error = null;
		try {
			const res = await fetch('http://127.0.0.1:8000/customers');
			if (!res.ok) {
				throw new Error(`Error HTTP: ${res.status} ${res.statusText}`);
			}
			customers = await res.json();
		} catch (err: unknown) {
			if (err instanceof Error) {
				error = err.message;
			} else {
				error = 'No se pudo conectar con el servidor de la API.';
			}
		} finally {
			loading = false;
		}
	}

	onMount(() => {
		fetchCustomers();
	});

	let filteredCustomers = $derived(
		customers.filter((c) => {
			const customerEmail = (c.email || '').toString().trim().toLowerCase();
			const queryEmail = searchEmail.trim().toLowerCase();
			const matchesStatus = statusFilter === 'ALL' || c.status === statusFilter;
			const matchesEmail = queryEmail === '' || customerEmail.includes(queryEmail);
			return matchesStatus && matchesEmail;
		})
	);
</script>

<div class="min-h-screen bg-slate-50 text-slate-800 antialiased flex flex-col justify-between">
	<main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 w-full">
		<!-- Header -->
		<header class="flex flex-col md:flex-row justify-between items-start md:items-center mb-8 gap-4 border-b border-slate-200 pb-6">
			<div>
				<h1 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-slate-950">Customer Dashboard</h1>
				<p class="text-slate-500 mt-1.5 text-sm sm:text-base">Gestión y monitoreo de clientes obtenidos desde la API FastAPI (<code class="font-mono text-xs bg-slate-100 px-1.5 py-0.5 rounded border border-slate-200">/customers</code>).</p>
			</div>
			<button
				onclick={fetchCustomers}
				class="inline-flex items-center gap-2 bg-indigo-600 hover:bg-indigo-700 text-white font-medium px-4 py-2.5 rounded-xl shadow-sm transition-colors duration-150 focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:ring-offset-2 shrink-0"
			>
				<svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
					<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15" />
				</svg>
				Actualizar Lista
			</button>
		</header>
		<!-- Filtros y Búsqueda -->
		<div class="bg-white border border-slate-200/80 rounded-2xl p-4 sm:p-6 shadow-sm mb-8 flex flex-col lg:flex-row gap-4 items-stretch lg:items-center justify-between">
			<!-- Filtro por Estado -->
			<div class="flex flex-wrap items-center gap-2">
				<span class="text-xs font-bold uppercase tracking-wider text-slate-400 mr-2">Estado:</span>
				<button
					onclick={() => (statusFilter = 'ALL')}
					class={`px-3.5 py-1.5 rounded-xl text-xs sm:text-sm font-medium transition-all ${statusFilter === 'ALL' ? 'bg-indigo-600 text-white shadow-sm' : 'bg-slate-100 text-slate-600 hover:bg-slate-200'}`}
				>
					Todos
				</button>
				<button
					onclick={() => (statusFilter = 'ACTIVE')}
					class={`px-3.5 py-1.5 rounded-xl text-xs sm:text-sm font-medium transition-all ${statusFilter === 'ACTIVE' ? 'bg-green-600 text-white shadow-sm' : 'bg-slate-100 text-slate-600 hover:bg-slate-200'}`}
				>
					Activos
				</button>
				<button
					onclick={() => (statusFilter = 'PENDING')}
					class={`px-3.5 py-1.5 rounded-xl text-xs sm:text-sm font-medium transition-all ${statusFilter === 'PENDING' ? 'bg-amber-600 text-white shadow-sm' : 'bg-slate-100 text-slate-600 hover:bg-slate-200'}`}
				>
					Pendientes
				</button>
				<button
					onclick={() => (statusFilter = 'BLOCKED')}
					class={`px-3.5 py-1.5 rounded-xl text-xs sm:text-sm font-medium transition-all ${statusFilter === 'BLOCKED' ? 'bg-red-600 text-white shadow-sm' : 'bg-slate-100 text-slate-600 hover:bg-slate-200'}`}
				>
					Bloqueados
				</button>
			</div>

			<!-- Búsqueda por Email -->
			<div class="relative w-full lg:w-80">
				<div class="absolute inset-y-0 left-0 pl-3.5 flex items-center pointer-events-none">
					<svg class="w-4 h-4 text-slate-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
					</svg>
				</div>
				<input
					type="text"
					bind:value={searchEmail}
					placeholder="Buscar por correo electrónico..."
					class="w-full pl-10 pr-4 py-2 bg-slate-50 border border-slate-200 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:bg-white transition-all"
				/>
				{#if searchEmail}
					<button
						onclick={() => (searchEmail = '')}
						class="absolute inset-y-0 right-0 pr-3 flex items-center text-slate-400 hover:text-slate-600 text-xs font-bold"
					>
						✕
					</button>
				{/if}
			</div>
		</div>




		<!-- Contenido Principal / Estados -->
		{#if loading}
			<div class="flex flex-col items-center justify-center py-24 bg-white border border-slate-200 rounded-2xl shadow-sm">
				<div class="animate-spin rounded-full h-12 w-12 border-b-2 border-indigo-600 mb-4"></div>
				<p class="text-slate-600 font-medium">Cargando clientes desde la API...</p>
			</div>
		{:else if error}
			<div class="bg-red-50 border border-red-200 text-red-800 p-6 sm:p-8 rounded-2xl shadow-sm flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4">
				<div>
					<h3 class="font-bold text-lg">Error de conexión</h3>
					<p class="text-sm mt-1">{error}</p>
					<p class="text-xs text-red-600 mt-2">Asegúrate de que el backend FastAPI esté encendido en <code>http://127.0.0.1:8000</code> y tenga CORS habilitado.</p>
				</div>
				<button
					onclick={fetchCustomers}
					class="bg-red-600 hover:bg-red-700 text-white text-sm font-medium px-5 py-2.5 rounded-xl transition-colors shrink-0 shadow-sm"
				>
					Reintentar
				</button>
			</div>
		{:else if filteredCustomers.length === 0}
			<div class="bg-white border border-slate-200 rounded-2xl p-12 text-center shadow-sm">
				<svg class="w-12 h-12 text-slate-400 mx-auto mb-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
					<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z" />
				</svg>
				<h3 class="text-lg font-medium text-slate-900">No se encontraron clientes</h3>
				<p class="text-slate-500 mt-1">No hay registros que coincidan con los filtros o la búsqueda especificada.</p>
				{#if statusFilter !== 'ALL' || searchEmail !== ''}
					<button
						onclick={() => { statusFilter = 'ALL'; searchEmail = ''; }}
						class="mt-4 inline-flex items-center text-xs font-semibold text-indigo-600 hover:text-indigo-800 bg-indigo-50 px-3 py-1.5 rounded-lg transition-colors"
					>
						Limpiar filtros y búsqueda
					</button>
				{/if}
			</div>
		{:else}
			<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
				{#each filteredCustomers as customer (customer.id)}
					<div class="bg-white border border-slate-200/80 rounded-2xl p-6 shadow-sm hover:shadow-md transition-all duration-200 flex flex-col justify-between group">
						<div>
							<div class="flex justify-between items-start gap-2 mb-3">
								<span class="text-xs font-mono bg-slate-100 text-slate-600 px-2.5 py-1 rounded-md border border-slate-200">
									ID: {customer.id}
								</span>
								<StatusBadge status={customer.status} />
							</div>
							<h3 class="text-lg font-bold text-slate-900 truncate group-hover:text-indigo-600 transition-colors" title={customer.name}>
								{customer.name}
							</h3>
							<p class="text-sm text-slate-500 truncate mt-1" title={customer.email}>
								{customer.email}
							</p>
						</div>

						<div class="mt-6 pt-4 border-t border-slate-100 flex items-center justify-between">
							<span class="text-xs text-slate-400">
								{customer.created_at ? new Date(customer.created_at).toLocaleDateString('es-ES', { year: 'numeric', month: 'short', day: 'numeric' }) : 'N/A'}
							</span>
							<button
								onclick={() => (selectedCustomer = customer)}
								class="inline-flex items-center gap-1.5 bg-slate-900 hover:bg-indigo-600 text-white text-xs font-medium px-3.5 py-2 rounded-xl transition-colors shadow-sm"
							>
								Ver detalle
								<svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
									<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
								</svg>
							</button>
						</div>
					</div>
				{/each}
			</div>
		{/if}
	</main>

	<!-- Footer -->
	<footer class="mt-16 border-t border-slate-200 bg-white py-6 text-center text-xs text-slate-400">
		<p>Customer Dashboard • Svelte 5 + SvelteKit + Tailwind CSS</p>
	</footer>
</div>

<!-- Modal de Detalle -->
<CustomerModal customer={selectedCustomer} onClose={() => (selectedCustomer = null)} />


