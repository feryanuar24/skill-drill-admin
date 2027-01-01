<script context="module" lang="ts">
  export interface Column {
    key: string;
    label: string;
    width?: string;
    sortable?: boolean;
  }

  export interface PaginationData {
    page: number;
    limit: number;
    total_items: number;
    total_pages: number;
  }
</script>

<script lang="ts">
  export let columns: Column[] = [];
  export let rows: any[] = [];
  export let loading = false;

  export let sortBy = "";
  export let sortOrder: "asc" | "desc" = "desc";
  export let onSort: (colKey: string) => void = () => {};

  export let pagination: PaginationData | null = null;
  export let onPageChange: (page: number) => void = () => {};
  export let onLimitChange: (limit: number) => void = () => {};
  export let limitOptions: number[] = [10, 25, 50, 100];

  export let onEdit: (row: any) => void = () => {};
  export let onDelete: (row: any) => void = () => {};

  function handleHeaderClick(col: Column) {
    if (col.sortable !== false && onSort) {
      onSort(col.key);
    }
  }

  $: totalItems = pagination?.total_items ?? rows.length;
  $: page = pagination?.page ?? 1;
  $: limit = pagination?.limit ?? rows.length;
  $: totalPages =
    pagination?.total_pages ??
    Math.max(1, Math.ceil(totalItems / (limit > 0 ? limit : 1)));

  $: fromItem = totalItems === 0 ? 0 : (page - 1) * limit + 1;
  $: toItem = totalItems === 0 ? 0 : Math.min(page * limit, totalItems);

  function getVisiblePages(current: number, total: number): (number | string)[] {
    if (total <= 7) {
      return Array.from({ length: total }, (_, i) => i + 1);
    }

    if (current <= 4) {
      return [1, 2, 3, 4, 5, "...", total];
    }

    if (current >= total - 3) {
      return [1, "...", total - 4, total - 3, total - 2, total - 1, total];
    }

    return [1, "...", current - 1, current, current + 1, "...", total];
  }

  $: visiblePages = getVisiblePages(page, totalPages);
</script>

<div class="card overflow-hidden flex flex-col">
  {#if loading}
    <div
      class="py-16 flex flex-col items-center justify-center text-ink-3 gap-3"
    >
      <div
        class="w-8 h-8 rounded-full border-2 border-primary border-t-transparent animate-spin"
      ></div>
      <span class="text-sm font-medium">Memuat data...</span>
    </div>
  {:else if rows.length === 0}
    <div
      class="py-16 px-4 flex flex-col items-center justify-center text-center gap-2"
    >
      <div
        class="w-12 h-12 rounded-xl bg-page text-ink-4 flex items-center justify-center mb-1"
      >
        <svg
          xmlns="http://www.w3.org/2000/svg"
          fill="none"
          viewBox="0 0 24 24"
          stroke-width="1.5"
          stroke="currentColor"
          class="w-6 h-6"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            d="M2.25 13.5h3.86a2.25 2.25 0 0 1 2.012 1.244l.256.512a2.25 2.25 0 0 0 2.013 1.244h3.218a2.25 2.25 0 0 0 2.013-1.244l.256-.512a2.25 2.25 0 0 1 2.013-1.244h3.859m-19.5.338V18a2.25 2.25 0 0 0 2.25 2.25h15A2.25 2.25 0 0 0 21.75 18v-4.162c0-.224-.034-.447-.1-.661L19.24 5.338a2.25 2.25 0 0 0-2.15-1.588H6.911a2.25 2.25 0 0 0-2.15 1.588L2.35 13.177a2.25 2.25 0 0 0-.1.661Z"
          />
        </svg>
      </div>
      <p class="text-sm font-semibold text-ink">Tidak ada data</p>
      <p class="text-xs text-ink-3 max-w-sm">
        Tidak ada data yang sesuai dengan filter atau pencarian Anda.
      </p>
    </div>
  {:else}
    <div class="overflow-x-auto flex-1">
      <table class="table-clean">
        <thead>
          <tr class="select-none">
            {#each columns as col}
              {@const isSortable = col.sortable !== false}
              {@const isSorted = sortBy === col.key}
              <th
                class="whitespace-nowrap transition-colors {isSortable
                  ? 'cursor-pointer hover:text-ink'
                  : ''}"
                style:width={col.width || "auto"}
                on:click={() => handleHeaderClick(col)}
              >
                <div class="inline-flex items-center gap-1.5">
                  <span>{col.label}</span>
                  {#if isSortable}
                    <span class="inline-flex shrink-0">
                      {#if isSorted}
                        {#if sortOrder === "asc"}
                          <svg
                            xmlns="http://www.w3.org/2000/svg"
                            fill="none"
                            viewBox="0 0 24 24"
                            stroke-width="1.5"
                            stroke="currentColor"
                            class="w-3.5 h-3.5 text-primary"
                          >
                            <path
                              stroke-linecap="round"
                              stroke-linejoin="round"
                              d="M4.5 10.5 12 3m0 0 7.5 7.5M12 3v18"
                            />
                          </svg>
                        {:else}
                          <svg
                            xmlns="http://www.w3.org/2000/svg"
                            fill="none"
                            viewBox="0 0 24 24"
                            stroke-width="1.5"
                            stroke="currentColor"
                            class="w-3.5 h-3.5 text-primary"
                          >
                            <path
                              stroke-linecap="round"
                              stroke-linejoin="round"
                              d="M19.5 13.5 12 21m0 0-7.5-7.5M12 21V3"
                            />
                          </svg>
                        {/if}
                      {:else}
                        <svg
                          xmlns="http://www.w3.org/2000/svg"
                          fill="none"
                          viewBox="0 0 24 24"
                          stroke-width="1.5"
                          stroke="currentColor"
                          class="w-3.5 h-3.5 text-ink-4"
                        >
                          <path
                            stroke-linecap="round"
                            stroke-linejoin="round"
                            d="M8.25 15 12 18.75 15.75 15m-7.5-6L12 5.25 15.75 9"
                          />
                        </svg>
                      {/if}
                    </span>
                  {/if}
                </div>
              </th>
            {/each}
            <th class="text-right w-28 whitespace-nowrap">Aksi</th>
          </tr>
        </thead>
        <tbody>
          {#each rows as row (row.id || JSON.stringify(row))}
            <tr>
              {#each columns as col}
                <td>
                  <slot name="cell" {row} {col}>
                    {row[col.key] !== undefined && row[col.key] !== null
                      ? row[col.key]
                      : "-"}
                  </slot>
                </td>
              {/each}
              <td class="text-right">
                <div class="flex items-center justify-end gap-1.5">
                  <button
                    type="button"
                    class="btn btn-icon btn-light rounded-lg"
                    on:click={() => onEdit(row)}
                    title="Edit"
                    aria-label="Edit"
                  >
                    <svg
                      xmlns="http://www.w3.org/2000/svg"
                      fill="none"
                      viewBox="0 0 24 24"
                      stroke-width="1.5"
                      stroke="currentColor"
                      class="w-4 h-4"
                    >
                      <path
                        stroke-linecap="round"
                        stroke-linejoin="round"
                        d="m16.862 4.487 1.687-1.688a1.875 1.875 0 1 1 2.652 2.652L6.832 19.82a4.5 4.5 0 0 1-1.897 1.13l-2.685.8.8-2.685a4.5 4.5 0 0 1 1.13-1.897L16.863 4.487Zm0 0L19.5 7.125"
                      />
                    </svg>
                  </button>
                  <button
                    type="button"
                    class="btn btn-icon btn-light-danger rounded-lg"
                    on:click={() => onDelete(row)}
                    title="Hapus"
                    aria-label="Hapus"
                  >
                    <svg
                      xmlns="http://www.w3.org/2000/svg"
                      fill="none"
                      viewBox="0 0 24 24"
                      stroke-width="1.5"
                      stroke="currentColor"
                      class="w-4 h-4"
                    >
                      <path
                        stroke-linecap="round"
                        stroke-linejoin="round"
                        d="m14.74 9-.346 9m-4.788 0L9.26 9m9.968-3.21c.342.052.682.107 1.022.166m-1.022-.165L18.16 19.673a2.25 2.25 0 0 1-2.244 2.077H8.084a2.25 2.25 0 0 1-2.244-2.077L4.772 5.79m14.456 0a48.108 48.108 0 0 0-3.478-.397m-12 .562c.34-.059.68-.114 1.022-.165m0 0a48.11 48.11 0 0 1 3.478-.397m7.5 0v-.916c0-1.18-.91-2.164-2.09-2.201a51.964 51.964 0 0 0-3.32 0c-1.18.037-2.09 1.022-2.09 2.201v.916m7.5 0a48.667 48.667 0 0 0-7.5 0"
                      />
                    </svg>
                  </button>
                </div>
              </td>
            </tr>
          {/each}
        </tbody>
      </table>
    </div>
  {/if}

  <!-- Metronic Pagination Footer -->
  {#if pagination && totalItems > 0}
    <div
      class="border-t border-line px-6 py-4 flex flex-col md:flex-row items-center justify-between gap-4"
    >
      <!-- Entries Info & Limit Selector -->
      <div class="flex flex-wrap items-center gap-4">
        <span class="text-sm text-ink-3">
          Menampilkan <span class="font-medium text-ink">{fromItem}–{toItem}</span>
          dari <span class="font-medium text-ink">{totalItems}</span>
        </span>

        <div class="flex items-center gap-2">
          <label for="table-limit-select" class="text-xs text-ink-3"
            >Per halaman:</label
          >
          <select
            id="table-limit-select"
            value={limit}
            on:change={(e) => onLimitChange(Number(e.currentTarget.value))}
            class="h-8 px-2.5 bg-white border border-line-strong rounded-md text-xs font-medium text-ink focus:outline-none focus:border-primary focus:ring-2 focus:ring-primary/10 cursor-pointer"
          >
            {#each limitOptions as opt}
              <option value={opt}>{opt}</option>
            {/each}
          </select>
        </div>
      </div>

      <!-- Navigation buttons -->
      <div class="flex items-center gap-1 flex-wrap justify-center">
        <!-- First Page -->
        <button
          type="button"
          class="w-8 h-8 rounded-md text-sm text-ink-2 hover:bg-page disabled:opacity-40 disabled:pointer-events-none flex items-center justify-center transition cursor-pointer"
          disabled={page <= 1}
          on:click={() => onPageChange(1)}
          title="Halaman Pertama"
          aria-label="First Page"
        >
          «
        </button>

        <!-- Previous Page -->
        <button
          type="button"
          class="w-8 h-8 rounded-md text-sm text-ink-2 hover:bg-page disabled:opacity-40 disabled:pointer-events-none flex items-center justify-center transition cursor-pointer"
          disabled={page <= 1}
          on:click={() => onPageChange(page - 1)}
          title="Sebelumnya"
          aria-label="Previous Page"
        >
          ‹
        </button>

        <!-- Page Numbers -->
        {#each visiblePages as p}
          {#if p === "..."}
            <span
              class="w-8 h-8 text-sm text-ink-4 flex items-center justify-center select-none"
            >
              ...
            </span>
          {:else}
            <button
              type="button"
              class="min-w-8 h-8 px-2 rounded-md text-sm font-medium transition cursor-pointer flex items-center justify-center {p ===
              page
                ? 'bg-primary text-white'
                : 'text-ink-2 hover:bg-page'}"
              on:click={() => onPageChange(Number(p))}
            >
              {p}
            </button>
          {/if}
        {/each}

        <!-- Next Page -->
        <button
          type="button"
          class="w-8 h-8 rounded-md text-sm text-ink-2 hover:bg-page disabled:opacity-40 disabled:pointer-events-none flex items-center justify-center transition cursor-pointer"
          disabled={page >= totalPages}
          on:click={() => onPageChange(page + 1)}
          title="Berikutnya"
          aria-label="Next Page"
        >
          ›
        </button>

        <!-- Last Page -->
        <button
          type="button"
          class="w-8 h-8 rounded-md text-sm text-ink-2 hover:bg-page disabled:opacity-40 disabled:pointer-events-none flex items-center justify-center transition cursor-pointer"
          disabled={page >= totalPages}
          on:click={() => onPageChange(totalPages)}
          title="Halaman Terakhir"
          aria-label="Last Page"
        >
          »
        </button>
      </div>
    </div>
  {/if}
</div>
