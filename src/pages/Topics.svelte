<script lang="ts">
  import { onMount, onDestroy } from "svelte";
  import Layout from "../components/Layout.svelte";
  import Table, { type Column, type PaginationData } from "../components/Table.svelte";
  import apiClient, { type Topic, type TopicQueryParams } from "../api/client";
  import { formatDateTime } from "../utils/helpers";
  import TopicForm from "../components/TopicForm.svelte";

  let topics: Topic[] = [];
  let pagination: PaginationData | null = null;
  let loading = false;
  let error = "";
  let success = "";
  let showForm = false;
  let editingTopic: Topic | null = null;

  // Search & Filter
  let searchQuery = "";

  // Sorting
  let sortBy = "created_at";
  let sortOrder: "asc" | "desc" = "desc";

  // Pagination
  let page = 1;
  let limit = 10;

  let searchDebounceTimer: any;

  onMount(async () => {
    await loadTopics();
  });

  onDestroy(() => {
    if (searchDebounceTimer) {
      clearTimeout(searchDebounceTimer);
    }
  });

  async function loadTopics() {
    loading = true;
    error = "";
    try {
      const params: TopicQueryParams = {
        page,
        limit,
        sort_by: sortBy,
        order: sortOrder,
      };

      if (searchQuery.trim()) {
        params.search = searchQuery.trim();
      }

      const res = await apiClient.getTopicsPaginated(params);
      topics = res.topics;
      pagination = res.pagination ?? null;
    } catch (err: any) {
      error = err.response?.data?.message || "Failed to load topics";
    } finally {
      loading = false;
    }
  }

  function handleSearchInput() {
    if (searchDebounceTimer) {
      clearTimeout(searchDebounceTimer);
    }
    searchDebounceTimer = setTimeout(() => {
      page = 1;
      loadTopics();
    }, 350);
  }

  function handleClearFilters() {
    searchQuery = "";
    page = 1;
    loadTopics();
  }

  function handleSort(colKey: string) {
    if (sortBy === colKey) {
      sortOrder = sortOrder === "asc" ? "desc" : "asc";
    } else {
      sortBy = colKey;
      sortOrder = "asc";
    }
    page = 1;
    loadTopics();
  }

  function handlePageChange(newPage: number) {
    page = newPage;
    loadTopics();
  }

  function handleLimitChange(newLimit: number) {
    limit = newLimit;
    page = 1;
    loadTopics();
  }

  function handleEdit(row: any) {
    const topic = topics.find((t) => t.id === row.id) || row;
    editingTopic = topic;
    showForm = true;
  }

  async function handleDelete(topic: Topic) {
    if (!confirm(`Are you sure you want to delete topic "${topic.name}"?`)) {
      return;
    }

    error = "";
    success = "";
    try {
      await apiClient.deleteTopic(topic.id);
      success = `Topic "${topic.name}" deleted successfully!`;
      // If we deleted the only item on current page and we're past page 1, go back one page
      if (topics.length === 1 && page > 1) {
        page -= 1;
      }
      await loadTopics();
    } catch (err: any) {
      error = err.response?.data?.message || "Failed to delete topic";
    }
  }

  function handleAddNew() {
    editingTopic = null;
    showForm = true;
  }

  function handleFormClose() {
    showForm = false;
    editingTopic = null;
  }

  async function handleFormSubmit(e: CustomEvent) {
    const formData = e.detail;
    error = "";
    success = "";

    try {
      if (editingTopic) {
        await apiClient.updateTopic(editingTopic.id, formData);
        success = "Topic updated successfully!";
      } else {
        await apiClient.createTopic(formData);
        success = "Topic created successfully!";
      }
      handleFormClose();
      await loadTopics();
    } catch (err: any) {
      error = err.response?.data?.message || "Failed to save topic";
    }
  }

  const columns: Column[] = [
    { key: "name", label: "Topic Name", width: "240px", sortable: true },
    { key: "description", label: "Description", sortable: true },
    { key: "created_at", label: "Created At", width: "190px", sortable: true },
  ];

  $: hasActiveFilters = searchQuery.trim() !== "";
</script>

<Layout title="Manajemen Topik">
  <!-- Alerts -->
  {#if error}
    <div
      class="mb-5 bg-danger-light text-danger rounded-lg p-3.5 text-sm flex items-center gap-2.5"
    >
      <svg
        xmlns="http://www.w3.org/2000/svg"
        fill="none"
        viewBox="0 0 24 24"
        stroke-width="1.5"
        stroke="currentColor"
        class="w-5 h-5 shrink-0"
      >
        <path
          stroke-linecap="round"
          stroke-linejoin="round"
          d="M12 9v3.75m-9.303 3.376c-.866 1.5.217 3.374 1.948 3.374h14.71c1.73 0 2.813-1.874 1.948-3.374L13.949 3.378c-.866-1.5-3.032-1.5-3.898 0L2.697 16.126ZM12 15.75h.007v.008H12v-.008Z"
        />
      </svg>
      <span>{error}</span>
    </div>
  {/if}

  {#if success}
    <div
      class="mb-5 bg-success-light text-success rounded-lg p-3.5 text-sm flex items-center gap-2.5"
    >
      <svg
        xmlns="http://www.w3.org/2000/svg"
        fill="none"
        viewBox="0 0 24 24"
        stroke-width="1.5"
        stroke="currentColor"
        class="w-5 h-5 shrink-0"
      >
        <path
          stroke-linecap="round"
          stroke-linejoin="round"
          d="M9 12.75 11.25 15 15 9.75M21 12a9 9 0 1 1-18 0 9 9 0 0 1 18 0Z"
        />
      </svg>
      <span>{success}</span>
    </div>
  {/if}

  <!-- Toolbar Card -->
  <div class="card mb-6">
    <div class="card-header flex-wrap gap-3">
      <div class="flex items-center gap-2.5">
        <h2 class="card-title">Daftar Topik</h2>
        <span class="badge badge-gray">
          {pagination?.total_items ?? topics.length}
        </span>
      </div>
      <button type="button" class="btn btn-primary" on:click={handleAddNew}>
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
            d="M12 4.5v15m7.5-7.5h-15"
          />
        </svg>
        <span>Tambah Topik</span>
      </button>
    </div>

    <div class="px-6 py-4 flex flex-col sm:flex-row items-stretch sm:items-center gap-3">
      <div class="relative flex-1 max-w-md">
        <svg
          xmlns="http://www.w3.org/2000/svg"
          fill="none"
          viewBox="0 0 24 24"
          stroke-width="1.5"
          stroke="currentColor"
          class="w-4 h-4 text-ink-4 absolute left-3 top-1/2 -translate-y-1/2 pointer-events-none"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            d="m21 21-5.197-5.197m0 0A7.5 7.5 0 1 0 5.196 5.196a7.5 7.5 0 0 0 10.607 10.607Z"
          />
        </svg>
        <input
          type="text"
          bind:value={searchQuery}
          on:input={handleSearchInput}
          placeholder="Cari nama atau deskripsi topik..."
          class="form-input pl-10 pr-8"
        />
        {#if searchQuery}
          <button
            type="button"
            aria-label="Clear search"
            class="absolute right-2.5 top-1/2 -translate-y-1/2 text-ink-4 hover:text-ink cursor-pointer p-0.5 text-xs"
            on:click={() => {
              searchQuery = "";
              page = 1;
              loadTopics();
            }}
          >
            ✕
          </button>
        {/if}
      </div>

      {#if hasActiveFilters}
        <button
          type="button"
          class="btn btn-light-danger shrink-0"
          on:click={handleClearFilters}
        >
          Reset
        </button>
      {/if}
    </div>
  </div>

  {#if showForm}
    <TopicForm
      topic={editingTopic}
      on:submit={handleFormSubmit}
      on:close={handleFormClose}
    />
  {/if}

  <Table
    {columns}
    rows={topics}
    {loading}
    {sortBy}
    {sortOrder}
    {pagination}
    onSort={handleSort}
    onPageChange={handlePageChange}
    onLimitChange={handleLimitChange}
    onEdit={handleEdit}
    onDelete={handleDelete}
  >
    <!-- Custom Cell Rendering -->
    <svelte:fragment slot="cell" let:row let:col>
      {#if col.key === "name"}
        <span class="font-medium text-ink">{row.name || "-"}</span>
      {:else if col.key === "created_at"}
        <span class="text-xs text-ink-3">
          {formatDateTime(row.created_at)}
        </span>
      {:else}
        <span>
          {row[col.key] !== undefined && row[col.key] !== null
            ? row[col.key]
            : "-"}
        </span>
      {/if}
    </svelte:fragment>
  </Table>
</Layout>
