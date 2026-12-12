<script lang="ts" generics="TData">
	import type { ClassValue } from 'svelte/elements';
	import type { Column, DataTable } from '../../internal/table/index.js';
	import * as Table from '../table/index.js';
	import FlexRender from './flex-render.svelte';
	import SortButton from './data-table-sort-button.svelte';

	let {
		table,
		class: className,
		sortableHeaders = false,
		emptyMessage = 'No results.',
		onRowClick,
	}: {
		table: DataTable<TData>;
		class?: ClassValue;
		sortableHeaders?: boolean;
		emptyMessage?: string;
		onRowClick?: (row: TData) => void;
	} = $props();

	const narrow = $derived(table.visibleColumns.some((column) => column.columnDef.meta?.narrow));
	// The stack sits under the first column that keeps its place and reads data, so never the checkbox.
	const stackHost = $derived(
		table.visibleColumns.some((column) => column.columnDef.meta?.narrow === 'stack')
			? table.visibleColumns.find((column) => !column.columnDef.meta?.narrow && column.accessorFn)
			: undefined,
	);

	const columnClass = (column: Column<TData>) => [
		'has-[[role=checkbox]]:ps-3',
		column.columnDef.meta?.class,
		column.columnDef.meta?.narrow && '@max-2xl:hidden',
		column === stackHost && '@max-2xl:w-full @max-2xl:whitespace-normal',
	];
</script>

<!-- Inline-size containment collapses a shrink-to-fit box, so only a table that asks for the narrow layout is a container. -->
<div class={narrow ? '@container' : undefined}>
	<Table.Root class={className}>
		<Table.Header>
			{#each table.headerGroups as headerGroup (headerGroup.id)}
				<Table.Row>
					{#each headerGroup.headers as header (header.id)}
						<Table.Head colspan={header.colSpan} class={columnClass(header.column)}>
							{#if !header.isPlaceholder}
								{#if sortableHeaders && typeof header.column.columnDef.header === 'string' && header.column.canSort}
									<!-- Pulled back by the button's own inline padding and border, so the label sits over the column's cells. -->
									<SortButton class="-ms-[11px]" label={header.column.columnDef.header} onclick={header.column.sortHandler} />
								{:else}
									<FlexRender content={header.column.columnDef.header} context={header.context} />
								{/if}
							{/if}
						</Table.Head>
					{/each}
				</Table.Row>
			{/each}
		</Table.Header>
		<Table.Body>
			{#each table.rows as row (row.id)}
				<Table.Row
					data-state={row.isSelected && 'selected'}
					class={onRowClick ? 'cursor-pointer hover:bg-muted/50' : ''}
					onclick={(event: MouseEvent) => {
						if ((event.target as HTMLElement).closest('[role="checkbox"], button, a, input, select, textarea, label')) return;
						onRowClick?.(row.original);
					}}>
					{#each row.visibleCells as cell (cell.id)}
						<Table.Cell class={columnClass(cell.column)}>
							<FlexRender content={cell.column.columnDef.cell} context={cell.context} />{#if cell.column === stackHost}
								<div data-slot="table-cell-stack" class="flex flex-wrap gap-x-2 text-muted-foreground @2xl:hidden">
									{#each row.visibleCells as stacked (stacked.id)}
										{#if stacked.column.columnDef.meta?.narrow === 'stack'}
											<span class="has-data-empty:hidden"><FlexRender content={stacked.column.columnDef.cell} context={stacked.context} /></span>
										{/if}
									{/each}
								</div>
							{/if}
						</Table.Cell>
					{/each}
				</Table.Row>
			{:else}
				<Table.Row>
					<Table.Cell colspan={table.visibleColumns.length} class="h-24 text-center">{emptyMessage}</Table.Cell>
				</Table.Row>
			{/each}
		</Table.Body>
	</Table.Root>
</div>
