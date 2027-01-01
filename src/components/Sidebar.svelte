<script lang="ts">
  import { currentUser, logout } from "../stores/auth";
  import { location, link, replace } from "../stores/routerCompat";

  let showMobileMenu = false;

  function handleLogout() {
    logout();
    replace("/login");
  }

  const navItems = [
    {
      path: "/dashboard",
      label: "Dashboard",
      iconType: "dashboard",
    },
    {
      path: "/users",
      label: "Users",
      iconType: "users",
    },
    {
      path: "/topics",
      label: "Topics",
      iconType: "topics",
    },
    {
      path: "/questions",
      label: "Questions",
      iconType: "questions",
    },
    {
      path: "/generate-questions",
      label: "AI Generator",
      iconType: "ai",
    },
  ];
</script>

<aside
  class="fixed top-0 left-0 z-40 w-[265px] h-screen bg-sidebar text-ink-4 flex flex-col transition-transform duration-200 ease-in-out md:translate-x-0 {!showMobileMenu
    ? '-translate-x-full md:translate-x-0'
    : 'translate-x-0'}"
>
  <!-- Brand Logo -->
  <div
    class="h-[70px] flex items-center justify-between px-6 border-b border-white/5 shrink-0"
  >
    <a href="/" use:link class="flex items-center gap-3">
      <div
        class="w-9 h-9 bg-primary rounded-lg flex items-center justify-center shrink-0"
      >
        <svg
          xmlns="http://www.w3.org/2000/svg"
          fill="none"
          viewBox="0 0 24 24"
          stroke-width="1.5"
          stroke="currentColor"
          class="w-5 h-5 text-white"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            d="m3.75 13.5 10.5-11.25L12 10.5h8.25L9.75 21.75 12 13.5H3.75Z"
          />
        </svg>
      </div>
      <div class="leading-tight">
        <span class="block font-semibold text-base tracking-tight text-white">
          Skill Drill
        </span>
        <span class="block text-[11px] font-medium text-ink-3">
          Admin Console
        </span>
      </div>
    </a>
    <button
      type="button"
      class="md:hidden w-8 h-8 rounded-lg flex items-center justify-center text-ink-4 hover:text-white hover:bg-sidebar-hover transition cursor-pointer"
      on:click={() => (showMobileMenu = false)}
      aria-label="Close Sidebar"
    >
      <svg
        xmlns="http://www.w3.org/2000/svg"
        fill="none"
        viewBox="0 0 24 24"
        stroke-width="1.5"
        stroke="currentColor"
        class="w-5 h-5"
      >
        <path
          stroke-linecap="round"
          stroke-linejoin="round"
          d="M6 18 18 6M6 6l12 12"
        />
      </svg>
    </button>
  </div>

  <!-- Navigation Menu -->
  <nav class="flex-1 py-5 overflow-y-auto">
    <div
      class="text-[11px] font-semibold uppercase tracking-wider text-ink-3 px-6 mb-2"
    >
      MENU
    </div>
    <div class="space-y-1">
      {#each navItems as item}
        {@const isActive = $location === item.path}
        <a
          href={item.path}
          use:link
          on:click={() => (showMobileMenu = false)}
          class="flex items-center h-11 rounded-lg mx-3 px-3 gap-3 text-sm font-medium transition-colors {isActive
            ? 'bg-sidebar-hover text-white'
            : 'text-[#9A9CAE] hover:bg-sidebar-hover hover:text-white'}"
        >
          <span class="shrink-0 {isActive ? 'text-primary' : ''}">
            {#if item.iconType === "dashboard"}
              <svg
                xmlns="http://www.w3.org/2000/svg"
                fill="none"
                viewBox="0 0 24 24"
                stroke-width="1.5"
                stroke="currentColor"
                class="w-5 h-5"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  d="M3.75 3v11.25A2.25 2.25 0 0 0 6 16.5h2.25M3.75 21h16.5M6 9v7.5M10.5 6v10.5M15 12v4.5M19.5 3v13.5"
                />
              </svg>
            {:else if item.iconType === "users"}
              <svg
                xmlns="http://www.w3.org/2000/svg"
                fill="none"
                viewBox="0 0 24 24"
                stroke-width="1.5"
                stroke="currentColor"
                class="w-5 h-5"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  d="M15 19.128a9.38 9.38 0 0 0 2.625.372 9.337 9.337 0 0 0 4.121-.952 4.125 4.125 0 0 0-7.533-2.493M15 19.128v-.003c0-1.113-.285-2.16-.786-3.07M15 19.128v.106A12.318 12.318 0 0 1 8.624 21c-2.331 0-4.512-.645-6.374-1.766l-.001-.109a6.375 6.375 0 0 1 11.964-3.07M12 6.375a3.375 3.375 0 1 1-6.75 0 3.375 3.375 0 0 1 6.75 0Zm8.25 2.25a2.625 2.625 0 1 1-5.25 0 2.625 2.625 0 0 1 5.25 0Z"
                />
              </svg>
            {:else if item.iconType === "topics"}
              <svg
                xmlns="http://www.w3.org/2000/svg"
                fill="none"
                viewBox="0 0 24 24"
                stroke-width="1.5"
                stroke="currentColor"
                class="w-5 h-5"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  d="M12 6.042A8.967 8.967 0 0 0 6 3.75c-1.052 0-2.062.18-3 .512v14.25A8.987 8.987 0 0 1 6 18c2.305 0 4.408.867 6 2.292m0-14.25a8.966 8.966 0 0 1 6-2.292c1.052 0 2.062.18 3 .512v14.25A8.987 8.987 0 0 0 18 18a8.967 8.967 0 0 0-6 2.292m0-14.25v14.25"
                />
              </svg>
            {:else if item.iconType === "questions"}
              <svg
                xmlns="http://www.w3.org/2000/svg"
                fill="none"
                viewBox="0 0 24 24"
                stroke-width="1.5"
                stroke="currentColor"
                class="w-5 h-5"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  d="M9.879 7.519c1.171-1.025 3.071-1.025 4.242 0 1.172 1.025 1.172 2.687 0 3.712-.203.179-.43.326-.67.442-.745.361-1.45.999-1.45 1.827v.75M21 12a9 9 0 1 1-18 0 9 9 0 0 1 18 0Zm-9 5.25h.008v.008H12v-.008Z"
                />
              </svg>
            {:else if item.iconType === "ai"}
              <svg
                xmlns="http://www.w3.org/2000/svg"
                fill="none"
                viewBox="0 0 24 24"
                stroke-width="1.5"
                stroke="currentColor"
                class="w-5 h-5"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  d="M9.813 15.904 9 18.75l-.813-2.846a4.5 4.5 0 0 0-3.09-3.09L2.25 12l2.846-.813a4.5 4.5 0 0 0 3.09-3.09L9 5.25l.813 2.846a4.5 4.5 0 0 0 3.09 3.09L15.75 12l-2.846.813a4.5 4.5 0 0 0-3.09 3.09ZM18.259 8.715 18 9.75l-.259-1.035a3.375 3.375 0 0 0-2.455-2.456L14.25 6l1.036-.259a3.375 3.375 0 0 0 2.455-2.456L18 2.25l.259 1.035a3.375 3.375 0 0 0 2.456 2.456L21.75 6l-1.035.259a3.375 3.375 0 0 0-2.456 2.456ZM16.894 20.567 16.5 21.75l-.394-1.183a2.25 2.25 0 0 0-1.423-1.423L13.5 18.75l1.183-.394a2.25 2.25 0 0 0 1.423-1.423l.394-1.183.394 1.183a2.25 2.25 0 0 0 1.423 1.423l1.183.394-1.183.394a2.25 2.25 0 0 0-1.423 1.423Z"
                />
              </svg>
            {/if}
          </span>
          <span>{item.label}</span>
        </a>
      {/each}
    </div>
  </nav>

  <!-- User & Logout Section -->
  <div class="p-4 border-t border-white/5 shrink-0">
    <div
      class="flex items-center justify-between gap-3 p-2.5 rounded-lg bg-sidebar-hover/60"
    >
      <div class="flex items-center gap-3 min-w-0">
        <div
          class="w-9 h-9 rounded-lg bg-primary-light text-primary font-semibold text-sm flex items-center justify-center shrink-0 uppercase"
        >
          {($currentUser?.username || "A").slice(0, 1)}
        </div>
        <div class="min-w-0 leading-tight">
          <p class="text-sm font-medium text-white truncate">
            {$currentUser?.username || "Admin"}
          </p>
          <p class="text-xs text-ink-3 truncate">
            {$currentUser?.email || $currentUser?.role || "Administrator"}
          </p>
        </div>
      </div>
      <button
        type="button"
        on:click={handleLogout}
        title="Logout"
        aria-label="Logout"
        class="btn btn-icon rounded-lg text-ink-4 hover:text-white hover:bg-white/10 shrink-0"
      >
        <svg
          xmlns="http://www.w3.org/2000/svg"
          fill="none"
          viewBox="0 0 24 24"
          stroke-width="1.5"
          stroke="currentColor"
          class="w-5 h-5"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            d="M15.75 9V5.25A2.25 2.25 0 0 0 13.5 3h-6a2.25 2.25 0 0 0-2.25 2.25v13.5A2.25 2.25 0 0 0 7.5 21h6a2.25 2.25 0 0 0 2.25-2.25V15m3 0 3-3m0 0-3-3m3 3H9"
          />
        </svg>
      </button>
    </div>
  </div>
</aside>

<!-- Mobile Overlay Backdrop -->
{#if showMobileMenu}
  <div
    class="fixed inset-0 z-30 bg-black/40 md:hidden"
    on:click={() => (showMobileMenu = false)}
    role="presentation"
  ></div>
{/if}

<!-- Mobile Topbar Header -->
<div
  class="md:hidden fixed top-0 left-0 right-0 z-20 h-16 bg-white border-b border-line text-ink flex items-center justify-between px-4"
>
  <button
    type="button"
    on:click={() => (showMobileMenu = true)}
    class="btn btn-icon btn-secondary rounded-lg"
    aria-label="Open Sidebar"
  >
    <svg
      class="w-5 h-5 text-ink-2"
      fill="none"
      stroke="currentColor"
      stroke-width="1.5"
      viewBox="0 0 24 24"
    >
      <path
        stroke-linecap="round"
        stroke-linejoin="round"
        d="M4 6h16M4 12h16M4 18h16"
      />
    </svg>
  </button>
  <div class="flex items-center gap-2">
    <div
      class="w-8 h-8 bg-primary rounded-lg flex items-center justify-center"
    >
      <svg
        xmlns="http://www.w3.org/2000/svg"
        fill="none"
        viewBox="0 0 24 24"
        stroke-width="1.5"
        stroke="currentColor"
        class="w-4 h-4 text-white"
      >
        <path
          stroke-linecap="round"
          stroke-linejoin="round"
          d="m3.75 13.5 10.5-11.25L12 10.5h8.25L9.75 21.75 12 13.5H3.75Z"
        />
      </svg>
    </div>
    <span class="font-semibold text-sm text-ink">Skill Drill</span>
  </div>
  <button
    type="button"
    on:click={handleLogout}
    class="btn btn-icon btn-light-danger rounded-lg"
    aria-label="Logout"
    title="Logout"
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
        d="M15.75 9V5.25A2.25 2.25 0 0 0 13.5 3h-6a2.25 2.25 0 0 0-2.25 2.25v13.5A2.25 2.25 0 0 0 7.5 21h6a2.25 2.25 0 0 0 2.25-2.25V15m3 0 3-3m0 0-3-3m3 3H9"
      />
    </svg>
  </button>
</div>
