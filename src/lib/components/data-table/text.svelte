<script lang="ts" module>
	export { text };
</script>

{#snippet text({ value, class: className = '', empty }: { value: string; class?: string; empty?: boolean })}
	<span class={className} data-empty={empty || undefined}>{value}</span>
{/snippet}
