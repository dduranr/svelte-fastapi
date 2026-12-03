<script lang="ts">
	interface Customer {
		id: number;
		name: string;
		email: string;
		status: 'ACTIVE' | 'PENDING' | 'BLOCKED' | string;
		created_at: string;
	}

	interface Props {
		customer: Customer | null;
		onClose: () => void;
	}

	let { customer, onClose }: Props = $props();

	import StatusBadge from './StatusBadge.svelte';
</script>

{#if customer}
	<div class="fixed inset-0 z-50 flex items-center justify-center bg-slate-900/50 backdrop-blur-sm p-4 overflow-y-auto">
		<div class="bg-white rounded-2xl shadow-xl max-w-lg w-full p-6 sm:p-8 transform transition-all animate-in fade-in zoom-in-95 duration-200">
			<div class="flex justify-between items-start pb-4 border-b border-slate-100">
				<div>
					<span class="text-xs font-mono bg-slate-100 text-slate-600 px-2.5 py-1 rounded-md border border-slate-200">
						ID: {customer.id}
					</span>
					<h2 class="text-2xl font-bold text-slate-900 mt-2">{customer.name}</h2>
				</div>
				<button
					onclick={onClose}
					class="text-slate-400 hover:text-slate-600 p-2 rounded-lg hover:bg-slate-100 transition-colors"
					aria-label="Cerrar modal"
				>
					<svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
					</svg>
				</button>
			</div>

			<div class="py-6 space-y-4">
				<div>
					<span class="text-xs font-medium uppercase tracking-wider text-slate-400 block mb-1">Correo Electrónico</span>
					<p class="text-slate-800 font-medium break-all">{customer.email}</p>
				</div>

				<div class="flex items-center justify-between">
					<div>
						<span class="text-xs font-medium uppercase tracking-wider text-slate-400 block mb-1">Estado</span>
						<StatusBadge status={customer.status} />
					</div>
					<div class="text-right">
						<span class="text-xs font-medium uppercase tracking-wider text-slate-400 block mb-1">Fecha de Creación</span>
						<p class="text-sm font-medium text-slate-700">
							{customer.created_at ? new Date(customer.created_at).toLocaleString('es-ES', { year: 'numeric', month: 'long', day: 'numeric', hour: '2-digit', minute: '2-digit' }) : 'N/A'}
						</p>
					</div>
				</div>
			</div>

			<div class="pt-4 border-t border-slate-100 flex justify-end">
				<button
					onclick={onClose}
					class="bg-slate-900 hover:bg-slate-800 text-white text-sm font-medium px-5 py-2.5 rounded-xl transition-colors shadow-sm"
				>
					Cerrar
				</button>
			</div>
		</div>
	</div>
{/if}
