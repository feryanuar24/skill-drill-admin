<script lang="ts">
  import { isLoggedIn } from "../stores/auth";
  import { link } from "../stores/routerCompat";
</script>

<div class="min-h-screen bg-page flex flex-col font-sans text-ink">
  <!-- Clean White Navbar -->
  <header class="bg-white border-b border-line sticky top-0 z-20">
    <div
      class="max-w-[1200px] mx-auto px-6 h-[72px] flex items-center justify-between gap-4"
    >
      <a href="/" use:link class="flex items-center gap-2.5">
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

      <div class="flex items-center gap-2.5">
        {#if $isLoggedIn}
          <a href="/dashboard" use:link class="btn btn-primary">
            Buka Dashboard
          </a>
        {:else}
          <a href="/login" use:link class="btn btn-secondary">Masuk</a>
          <a href="/register" use:link class="btn btn-primary">Daftar</a>
        {/if}
      </div>
    </div>
  </header>

  <!-- Hero Section -->
  <main class="flex-1">
    <section class="max-w-[1200px] mx-auto px-6 py-16 lg:py-24">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
        <!-- Left Copy -->
        <div class="lg:col-span-6 space-y-6">
          <span class="badge badge-primary px-3 py-1">
            Platform E-Learning Berbasis AI
          </span>

          <h1
            class="text-4xl sm:text-5xl font-bold text-ink tracking-tight leading-[1.15]"
          >
            Kelola Bank Soal &
            <span class="text-primary">Pembelajaran</span>
            Lebih Efisien
          </h1>

          <p class="text-base text-ink-2 leading-relaxed max-w-lg">
            Pusat kendali admin Skill Drill untuk mengelola akun pengguna,
            menyusun topik pembelajaran, dan membuat soal pilihan ganda secara
            otomatis dengan integrasi AI.
          </p>

          <div class="flex flex-wrap items-center gap-3 pt-2">
            {#if $isLoggedIn}
              <a href="/dashboard" use:link class="btn btn-primary h-11 px-6">
                <span>Buka Dashboard</span>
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
                    d="M13.5 4.5 21 12m0 0-7.5 7.5M21 12H3"
                  />
                </svg>
              </a>
            {:else}
              <a href="/login" use:link class="btn btn-primary h-11 px-6">
                <span>Masuk ke Portal</span>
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
                    d="M13.5 4.5 21 12m0 0-7.5 7.5M21 12H3"
                  />
                </svg>
              </a>
              <a href="/register" use:link class="btn btn-secondary h-11 px-6">
                Daftar Akun
              </a>
            {/if}
          </div>
        </div>

        <!-- Right Dashboard Card Mockup -->
        <div class="lg:col-span-6">
          <div class="card p-6 sm:p-7 space-y-5">
            <div
              class="flex items-center justify-between pb-4 border-b border-line"
            >
              <div class="flex items-center gap-2">
                <span class="w-2.5 h-2.5 rounded-full bg-danger/70"></span>
                <span class="w-2.5 h-2.5 rounded-full bg-warning/70"></span>
                <span class="w-2.5 h-2.5 rounded-full bg-success/70"></span>
              </div>
              <span class="text-xs font-medium text-ink-3"
                >Skill Drill Dashboard</span
              >
            </div>

            <div class="grid grid-cols-3 gap-3">
              <div class="p-3.5 rounded-lg bg-primary-light">
                <p class="text-[11px] font-medium text-ink-2">Users</p>
                <p class="text-xl font-bold text-primary mt-1">1,240</p>
              </div>
              <div class="p-3.5 rounded-lg bg-success-light">
                <p class="text-[11px] font-medium text-ink-2">Topik</p>
                <p class="text-xl font-bold text-success mt-1">28</p>
              </div>
              <div class="p-3.5 rounded-lg bg-info-light">
                <p class="text-[11px] font-medium text-ink-2">Soal</p>
                <p class="text-xl font-bold text-info mt-1">860</p>
              </div>
            </div>

            <div class="space-y-2.5">
              <div
                class="flex items-center justify-between p-3 rounded-lg bg-page/70 border border-line"
              >
                <div class="flex items-center gap-3">
                  <div class="w-2 h-2 rounded-full bg-primary"></div>
                  <span class="text-xs font-medium text-ink"
                    >Go Concurrency & Channels</span
                  >
                </div>
                <span class="badge badge-primary">AI Generated</span>
              </div>
              <div
                class="flex items-center justify-between p-3 rounded-lg bg-page/70 border border-line"
              >
                <div class="flex items-center gap-3">
                  <div class="w-2 h-2 rounded-full bg-success"></div>
                  <span class="text-xs font-medium text-ink"
                    >Data Structures & Algorithms</span
                  >
                </div>
                <span class="badge badge-success">Aktif</span>
              </div>
              <div
                class="flex items-center justify-between p-3 rounded-lg bg-page/70 border border-line"
              >
                <div class="flex items-center gap-3">
                  <div class="w-2 h-2 rounded-full bg-info"></div>
                  <span class="text-xs font-medium text-ink"
                    >Database Indexing & SQL</span
                  >
                </div>
                <span class="badge badge-info">24 Soal</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 3-Column Feature Grid -->
    <section class="bg-white border-t border-line py-16">
      <div class="max-w-[1200px] mx-auto px-6">
        <div class="text-center max-w-xl mx-auto mb-12">
          <h2 class="text-2xl font-semibold text-ink">Fitur Utama Portal</h2>
          <p class="text-sm text-ink-3 mt-2">
            Semua alat yang dibutuhkan tim pengajar dan admin untuk mengelola
            materi latihan secara terstruktur.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
          <div class="card p-6 space-y-3">
            <div
              class="w-12 h-12 rounded-lg bg-primary-light text-primary flex items-center justify-center"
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
                  d="M9.813 15.904 9 18.75l-.813-2.846a4.5 4.5 0 0 0-3.09-3.09L2.25 12l2.846-.813a4.5 4.5 0 0 0 3.09-3.09L9 5.25l.813 2.846a4.5 4.5 0 0 0 3.09 3.09L15.75 12l-2.846.813a4.5 4.5 0 0 0-3.09 3.09Z"
                />
              </svg>
            </div>
            <h3 class="text-base font-semibold text-ink">AI Question Generator</h3>
            <p class="text-sm text-ink-3 leading-relaxed">
              Buat soal pilihan ganda lengkap dengan kunci jawaban dan
              penjelasan dari tema atau dokumen PDF.
            </p>
          </div>

          <div class="card p-6 space-y-3">
            <div
              class="w-12 h-12 rounded-lg bg-primary-light text-primary flex items-center justify-center"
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
                  d="M12 6.042A8.967 8.967 0 0 0 6 3.75c-1.052 0-2.062.18-3 .512v14.25A8.987 8.987 0 0 1 6 18c2.305 0 4.408.867 6 2.292m0-14.25a8.966 8.966 0 0 1 6-2.292c1.052 0 2.062.18 3 .512v14.25A8.987 8.987 0 0 0 18 18a8.967 8.967 0 0 0-6 2.292m0-14.25v14.25"
                />
              </svg>
            </div>
            <h3 class="text-base font-semibold text-ink">Manajemen Topik</h3>
            <p class="text-sm text-ink-3 leading-relaxed">
              Kelompokkan soal ke dalam topik dan kategori agar kurikulum mudah
              dicari dan diperbarui.
            </p>
          </div>

          <div class="card p-6 space-y-3">
            <div
              class="w-12 h-12 rounded-lg bg-primary-light text-primary flex items-center justify-center"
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
                  d="M15 19.128a9.38 9.38 0 0 0 2.625.372 9.337 9.337 0 0 0 4.121-.952 4.125 4.125 0 0 0-7.533-2.493M15 19.128v-.003c0-1.113-.285-2.16-.786-3.07M15 19.128v.106A12.318 12.318 0 0 1 8.624 21c-2.331 0-4.512-.645-6.374-1.766l-.001-.109a6.375 6.375 0 0 1 11.964-3.07M12 6.375a3.375 3.375 0 1 1-6.75 0 3.375 3.375 0 0 1 6.75 0Zm8.25 2.25a2.625 2.625 0 1 1-5.25 0 2.625 2.625 0 0 1 5.25 0Z"
                />
              </svg>
            </div>
            <h3 class="text-base font-semibold text-ink">Kontrol Pengguna</h3>
            <p class="text-sm text-ink-3 leading-relaxed">
              Pantau status verifikasi, kelola peran siswa maupun admin, dan
              amankan akses portal.
            </p>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- Clean Footer -->
  <footer class="bg-white border-t border-line py-6">
    <div
      class="max-w-[1200px] mx-auto px-6 flex flex-col sm:flex-row items-center justify-between text-xs text-ink-3 gap-2"
    >
      <p>© {new Date().getFullYear()} Skill Drill Platform. All rights reserved.</p>
      <div class="flex items-center gap-3">
        <span>Admin Console</span>
        <span>•</span>
        <span>AI Integrated</span>
      </div>
    </div>
  </footer>
</div>
