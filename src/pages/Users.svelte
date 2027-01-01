<script lang="ts">
  import { onMount, onDestroy } from "svelte";
  import Layout from "../components/Layout.svelte";
  import Table, { type Column, type PaginationData } from "../components/Table.svelte";
  import apiClient, { type User, type UserQueryParams } from "../api/client";
  import { formatDateTime } from "../utils/helpers";
  import UserForm from "../components/UserForm.svelte";

  let users: User[] = [];
  let pagination: PaginationData | null = null;
  let loading = false;
  let error = "";
  let success = "";
  let showForm = false;
  let editingUser: User | null = null;

  // Filters & Search
  let searchQuery = "";
  let selectedRole = "all";
  let selectedStatus = "all";

  // Sorting
  let sortBy = "created_at";
  let sortOrder: "asc" | "desc" = "desc";

  // Pagination
  let page = 1;
  let limit = 10;

  let searchDebounceTimer: any;

  onMount(async () => {
    await loadUsers();
  });

  onDestroy(() => {
    if (searchDebounceTimer) {
      clearTimeout(searchDebounceTimer);
    }
  });

  async function loadUsers() {
    loading = true;
    error = "";
    try {
      const params: UserQueryParams = {
        page,
        limit,
        sort_by: sortBy,
        order: sortOrder,
      };

      if (searchQuery.trim()) {
        params.search = searchQuery.trim();
      }

      if (selectedRole !== "all") {
        params.role = selectedRole;
      }

      if (selectedStatus === "verified") {
        params.is_verified = true;
      } else if (selectedStatus === "unverified") {
        params.is_verified = false;
      }

      const res = await apiClient.getUsersPaginated(params);
      users = res.users;
      pagination = res.pagination ?? null;
    } catch (err: any) {
      error = err.response?.data?.message || "Failed to load users";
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
      loadUsers();
    }, 350);
  }

  function handleFilterChange() {
    page = 1;
    loadUsers();
  }

  function handleClearFilters() {
    searchQuery = "";
    selectedRole = "all";
    selectedStatus = "all";
    page = 1;
    loadUsers();
  }

  function handleSort(colKey: string) {
    if (sortBy === colKey) {
      sortOrder = sortOrder === "asc" ? "desc" : "asc";
    } else {
      sortBy = colKey;
      sortOrder = "asc";
    }
    page = 1;
    loadUsers();
  }

  function handlePageChange(newPage: number) {
    page = newPage;
    loadUsers();
  }

  function handleLimitChange(newLimit: number) {
    limit = newLimit;
    page = 1;
    loadUsers();
  }

  function handleEdit(row: any) {
    const user = users.find((u) => u.id === row.id) || row;
    editingUser = user;
    showForm = true;
  }

  async function handleDelete(user: User) {
    if (!confirm(`Are you sure you want to delete user "${user.username}"?`)) {
      return;
    }

    error = "";
    success = "";
    try {
      await apiClient.deleteUser(user.id);
      success = `User "${user.username}" deleted successfully!`;
      // If we deleted the only item on the current page and we're past page 1, go back one page
      if (users.length === 1 && page > 1) {
        page -= 1;
      }
      await loadUsers();
    } catch (err: any) {
      error = err.response?.data?.message || "Failed to delete user";
    }
  }

  function handleAddNew() {
    editingUser = null;
    showForm = true;
  }

  function handleFormClose() {
    showForm = false;
    editingUser = null;
  }

  async function handleFormSubmit(e: CustomEvent) {
    const formData = e.detail;
    error = "";
    success = "";

    try {
      if (editingUser) {
        await apiClient.updateUser(editingUser.id, formData);
        success = "User updated successfully!";
      } else {
        await apiClient.createUser(formData);
        success = "User created successfully!";
      }
      handleFormClose();
      await loadUsers();
    } catch (err: any) {
      error = err.response?.data?.message || "Failed to save user";
    }
  }

  const columns: Column[] = [
    { key: "username", label: "Username", sortable: true },
    { key: "email", label: "Email", sortable: true },
    { key: "role", label: "Role", width: "130px", sortable: true },
    { key: "is_verified", label: "Verified", width: "130px", sortable: true },
    { key: "created_at", label: "Created At", width: "190px", sortable: true },
  ];

  $: hasActiveFilters =
    searchQuery.trim() !== "" ||
    selectedRole !== "all" ||
    selectedStatus !== "all";
</script>

<Layout title="Manajemen Pengguna">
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
        <h2 class="card-title">Daftar Pengguna</h2>
        <span class="badge badge-gray">
          {pagination?.total_items ?? users.length}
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
        <span>Tambah User</span>
      </button>
    </div>

    <div
      class="px-6 py-4 flex flex-col md:flex-row items-stretch md:items-center gap-3"
    >
      <!-- Search Input -->
      <div class="relative flex-1 min-w-[200px]">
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
          placeholder="Cari username atau email..."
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
              loadUsers();
            }}
          >
            ✕
          </button>
        {/if}
      </div>

      <!-- Role Filter -->
      <div class="w-full md:w-44">
        <label for="filter-role" class="sr-only">Filter by Role</label>
        <select
          id="filter-role"
          bind:value={selectedRole}
          on:change={handleFilterChange}
          class="form-input"
        >
          <option value="all">Semua Role</option>
          <option value="admin">Admin</option>
          <option value="student">Student</option>
        </select>
      </div>

      <!-- Verification Status Filter -->
      <div class="w-full md:w-48">
        <label for="filter-status" class="sr-only">Filter by Verification</label>
        <select
          id="filter-status"
          bind:value={selectedStatus}
          on:change={handleFilterChange}
          class="form-input"
        >
          <option value="all">Semua Status</option>
          <option value="verified">Terverifikasi</option>
          <option value="unverified">Belum Verifikasi</option>
        </select>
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
    <UserForm
      user={editingUser}
      on:submit={handleFormSubmit}
      on:close={handleFormClose}
    />
  {/if}

  <Table
    {columns}
    rows={users}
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
      {#if col.key === "username"}
        <span class="font-medium text-ink">{row.username || "-"}</span>
      {:else if col.key === "role"}
        {#if row.role?.toLowerCase() === "admin"}
          <span class="badge badge-primary">Admin</span>
        {:else}
          <span class="badge badge-gray">Student</span>
        {/if}
      {:else if col.key === "is_verified"}
        {#if row.is_verified}
          <span class="badge badge-success">Verified</span>
        {:else}
          <span class="badge badge-warning">Unverified</span>
        {/if}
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
