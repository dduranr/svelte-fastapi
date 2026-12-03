<script lang="ts">
	import { onMount } from 'svelte';

	interface Customer {
		id: number;
		name: string;
		email: string;
		status: 'ACTIVE' | 'PENDING' | 'BLOCKED';
		created_at: string;
	}

	let customers = $state<Customer[]>([]);
	let loading = $state<boolean>(true);
	let error = $state<string | null>(null);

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

	function getStatusBadge(status: string): string {
		switch (status) {
			case 'ACTIVE':
				return 'bg-green-100 text-green-800 border-green-200';
			case 'PENDING':
				return 'bg-amber-100 text-amber-800 border-amber-200';
			case 'BLOCKED':
				return 'bg-red-100 text-red-800 border-red-200';
			default:
				return 'bg-slate-100 text-slate-800 border-slate-200';
		}
	}
</script>

<main class="max-w-6xl mx-auto px-4 py-8">
	<header class="flex flex-col sm:flex-row justify-between items-center mb-8 gap-4 border-b border-slate-200 pb-6">
		<div>
			<h1 class="text-3xl font-extrabold tracking-tight text-slate-900">Directorio de Clientes</h1>
			<p class="text-slate-500 mt-1">Listado de clientes obtenidos desde la API FastAPI (<code class="font-mono text-xs bg-slate-100 px-1.5 py-0.5 rounded border border-slate-200">/customers</code>).</p>
		</div>
		<button
			onclick={fetchCustomers}
			class="inline-flex items-center gap-2 bg-indigo-600 hover:bg-indigo-700 text-white font-medium px-4 py-2.5 rounded-lg shadow-sm transition-colors duration-150 focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:ring-offset-2"
		>
			<svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
				<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15" />
			</svg>
			Actualizar Lista
		</button>
	</header>

	{#if loading}
		<div class="flex flex-col items-center justify-center py-20">
			<div class="animate-spin rounded-full h-12 w-12 border-b-2 border-indigo-600 mb-4"></div>
			<p class="text-slate-600 font-medium">Cargando clientes desde la API...</p>
		</div>
	{:else if error}
		<div class="bg-red-50 border border-red-200 text-red-800 p-6 rounded-xl shadow-sm mb-6 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4">
			<div>
				<h3 class="font-bold text-lg">Error de conexión</h3>
				<p class="text-sm mt-1">{error}</p>
				<p class="text-xs text-red-600 mt-2">Asegúrate de que el backend FastAPI esté encendido en <code>http://127.0.0.1:8000</code> y tenga CORS habilitado.</p>
			</div>
			<button
				onclick={fetchCustomers}
				class="bg-red-600 hover:bg-red-700 text-white text-sm font-medium px-4 py-2 rounded-lg transition-colors"
			>
				Reintentar
			</button>
		</div>
	{:else if customers.length === 0}
		<div class="bg-white border border-slate-200 rounded-xl p-12 text-center shadow-sm">
			<svg class="w-12 h-12 text-slate-400 mx-auto mb-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
				<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z" />
			</svg>
			<h3 class="text-lg font-medium text-slate-900">No hay clientes registrados</h3>
			<p class="text-slate-500 mt-1">La API no ha devuelto ningún registro de cliente.</p>
		</div>
	{:else}
		<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
			{#each customers as customer (customer.id)}
				<div class="bg-white border border-slate-200/80 rounded-xl p-6 shadow-sm hover:shadow-md transition-shadow flex flex-col justify-between">
					<div>
						<div class="flex justify-between items-start gap-2 mb-3">
							<span class="text-xs font-mono bg-slate-100 text-slate-600 px-2.5 py-1 rounded-md border border-slate-200">
								ID: {customer.id}
							</span>
							<span class={`text-xs font-semibold px-2.5 py-1 rounded-full border ${getStatusBadge(customer.status)}`}>
								{customer.status}
							</span>
						</div>
						<h3 class="text-lg font-bold text-slate-900 truncate" title={customer.name}>
							{customer.name}
						</h3>
						<p class="text-sm text-slate-500 truncate mt-1" title={customer.email}>
							{customer.email}
						</p>
					</div>
					<div class="mt-6 pt-4 border-t border-slate-100 flex items-center justify-between text-xs text-slate-400">
						<span>Creado el:</span>
						<span class="font-medium text-slate-600">
							{customer.created_at ? new Date(customer.created_at).toLocaleDateString('es-ES', { year: 'numeric', month: 'short', day: 'numeric', hour: '2-digit', minute: '2-digit' }) : 'N/A'}
						</span>
					</div>
				</div>
			{/each}
		</div>
	{/if}
</main>


