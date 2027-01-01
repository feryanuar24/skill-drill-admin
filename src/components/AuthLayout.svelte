<script lang="ts">
  import { link } from "../stores/routerCompat";

  export let title = "";
  export let subtitle = "";
</script>

<div class="min-h-screen flex bg-white font-sans">
  <!-- Left Column: Form -->
  <div
    class="w-full lg:w-1/2 bg-white flex flex-col justify-center px-6 py-10 sm:px-12"
  >
    <div class="w-full max-w-[400px] mx-auto">
      <!-- Brand Logo -->
      <a href="/" use:link class="inline-flex items-center gap-2.5 mb-8">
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
          <span class="block font-semibold text-base text-ink">Skill Drill</span>
          <span class="block text-[11px] font-medium text-ink-3"
            >Admin Console</span
          >
        </div>
      </a>

      {#if title}
        <h1 class="text-2xl font-semibold text-ink tracking-tight">{title}</h1>
      {/if}
      {#if subtitle}
        <p class="text-sm text-ink-3 mt-1.5 mb-6">{subtitle}</p>
      {/if}

      <slot />
    </div>
  </div>

  <!-- Right Column: Visual Blue Panel -->
  <div
    class="hidden lg:flex lg:w-1/2 bg-gradient-to-br from-[#1B84FF] to-[#0A3D91] relative overflow-hidden items-center justify-center p-12 text-white"
  >
    <!-- Decorative translucent circles -->
    <div
      class="w-80 h-80 bg-white/5 rounded-full absolute -top-20 -right-20 pointer-events-none"
    ></div>
    <div
      class="w-96 h-96 bg-white/5 rounded-full absolute -bottom-28 -left-24 pointer-events-none"
    ></div>
    <div
      class="w-40 h-40 bg-white/5 rounded-full absolute top-1/2 right-12 pointer-events-none"
    ></div>

    <div class="relative z-10 max-w-md w-full">
      <div
        class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white/10 backdrop-blur-sm border border-white/15 text-xs font-medium mb-6"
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
            d="M9.813 15.904 9 18.75l-.813-2.846a4.5 4.5 0 0 0-3.09-3.09L2.25 12l2.846-.813a4.5 4.5 0 0 0 3.09-3.09L9 5.25l.813 2.846a4.5 4.5 0 0 0 3.09 3.09L15.75 12l-2.846.813a4.5 4.5 0 0 0-3.09 3.09Z"
          />
        </svg>
        <span>Platform Manajemen Pembelajaran</span>
      </div>

      <h2 class="text-3xl font-semibold leading-snug tracking-tight">
        Kelola bank soal dengan mudah
      </h2>
      <p class="text-white/80 text-sm leading-relaxed mt-3 mb-8">
        Atur pengguna, topik pembelajaran, dan buat soal latihan pilihan ganda
        berbantuan AI dalam satu dasbor admin yang rapi dan cepat.
      </p>

      <!-- Small glassmorphism stat card mockup -->
      <div
        class="bg-white/10 backdrop-blur-md border border-white/15 rounded-2xl p-5 space-y-4"
      >
        <div class="flex items-center justify-between">
          <div>
            <p class="text-xs text-white/70">Ringkasan Konten</p>
            <p class="text-lg font-semibold mt-0.5">Skill Drill Console</p>
          </div>
          <div
            class="w-10 h-10 rounded-xl bg-white/15 flex items-center justify-center"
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
                d="M3.75 3v11.25A2.25 2.25 0 0 0 6 16.5h2.25M3.75 21h16.5M6 9v7.5M10.5 6v10.5M15 12v4.5M19.5 3v13.5"
              />
            </svg>
          </div>
        </div>
        <div class="grid grid-cols-3 gap-3 pt-3 border-t border-white/15">
          <div>
            <p class="text-xs text-white/70">Users</p>
            <p class="text-base font-semibold mt-0.5">Aktif</p>
          </div>
          <div>
            <p class="text-xs text-white/70">Topik</p>
            <p class="text-base font-semibold mt-0.5">Terstruktur</p>
          </div>
          <div>
            <p class="text-xs text-white/70">AI Soal</p>
            <p class="text-base font-semibold mt-0.5">Siap</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>
