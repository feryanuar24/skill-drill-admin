<script lang="ts">
  import Sidebar from "./Sidebar.svelte";
  import { currentUser } from "../stores/auth";
  export let title = "";
</script>

<div class="min-h-screen bg-page flex font-sans text-ink">
  <!-- Sidebar -->
  <Sidebar />

  <!-- Main Content Area -->
  <div
    class="flex-1 md:ml-[265px] min-h-screen flex flex-col pt-16 md:pt-0 min-w-0"
  >
    <!-- Sticky Top Header -->
    <header
      class="sticky top-0 z-10 h-[70px] bg-white border-b border-line px-6 lg:px-8 flex items-center justify-between gap-4 shrink-0"
    >
      <div class="min-w-0">
        <h1 class="text-lg font-semibold text-ink truncate leading-tight">
          {title || "Dashboard"}
        </h1>
        <p class="text-xs text-ink-4 truncate mt-0.5">
          Home <span class="mx-1">›</span>
          <span class="text-ink-3">{title || "Dashboard"}</span>
        </p>
      </div>

      <div class="flex items-center gap-3 shrink-0">
        <!-- Decorative Search Box (hidden on mobile) -->
        <div class="hidden sm:flex items-center relative w-56 lg:w-64">
          <svg
            xmlns="http://www.w3.org/2000/svg"
            fill="none"
            viewBox="0 0 24 24"
            stroke-width="1.5"
            stroke="currentColor"
            class="w-4 h-4 text-ink-4 absolute left-3 pointer-events-none"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              d="m21 21-5.197-5.197m0 0A7.5 7.5 0 1 0 5.196 5.196a7.5 7.5 0 0 0 10.607 10.607Z"
            />
          </svg>
          <input
            type="text"
            placeholder="Cari..."
            aria-label="Search"
            readonly
            class="w-full h-9 pl-9 pr-3 rounded-lg border border-line-strong bg-page/60 text-xs text-ink-3 placeholder:text-ink-4 focus:outline-none cursor-default"
          />
        </div>

        <!-- Bell Icon -->
        <button
          type="button"
          class="btn btn-icon btn-light rounded-lg"
          aria-label="Notifications"
          title="Notifikasi"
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
              d="M14.857 17.082a23.848 23.848 0 0 0 5.454-1.31A8.967 8.967 0 0 1 18 9.75V9A6 6 0 0 0 6 9v.75a8.967 8.967 0 0 1-2.312 6.022c1.733.64 3.56 1.085 5.455 1.31m5.714 0a24.255 24.255 0 0 1-5.714 0m5.714 0a3 3 0 1 1-5.714 0"
            />
          </svg>
        </button>

        <!-- User Avatar -->
        <div
          class="w-9 h-9 rounded-lg bg-primary-light text-primary font-semibold text-sm flex items-center justify-center uppercase shrink-0"
          title={$currentUser?.username || "Admin"}
        >
          {($currentUser?.username || "A").slice(0, 1)}
        </div>
      </div>
    </header>

    <main class="p-6 lg:p-8 max-w-[1320px] w-full mx-auto flex-1">
      <slot />
    </main>
  </div>
</div>
