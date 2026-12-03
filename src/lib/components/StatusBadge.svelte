<script lang="ts">
	interface Props {
		status: 'ACTIVE' | 'PENDING' | 'BLOCKED' | string;
	}

	let { status }: Props = $props();

	function getBadgeStyle(s: string): string {
		switch (s) {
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

<span class={`inline-flex items-center text-xs font-semibold px-2.5 py-1 rounded-full border ${getBadgeStyle(status)}`}>
	{status}
</span>
