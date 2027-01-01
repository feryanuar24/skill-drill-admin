<script lang="ts">
  import { onMount } from "svelte";
  import Layout from "../components/Layout.svelte";
  import apiClient from "../api/client";
  import { currentUser } from "../stores/auth";
  import { link } from "../stores/routerCompat";

  let userCount = 0;
  let topicCount = 0;
  let questionCount = 0;
  let loading = true;

  onMount(async () => {
    try {
      const [usersResult, topicsResult, questionsResult] =
        await Promise.allSettled([
          apiClient.getUsers(),
          apiClient.getTopics(),
          apiClient.getQuestions(),
        ]);
      if (usersResult.status === "fulfilled") {
        userCount = usersResult.value.length;
      }
      if (topicsResult.status === "fulfilled") {
        topicCount = topicsResult.value.length;
      }
      if (questionsResult.status === "fulfilled") {
        questionCount = questionsResult.value.length;
      }
    } catch (e) {
      console.error(e);
    } finally {
      loading = false;
    }
  });
</script>

<Layout title="Dashboard">
  <!-- Welcome Banner -->
  <div
    class="mb-6 p-6 sm:p-8 bg-gradient-to-r from-[#1B84FF] to-[#0B5ED7] rounded-xl text-white relative overflow-hidden"
  >
    <div
      class="w-64 h-64 rounded-full bg-white/5 absolute -top-20 -right-16 pointer-events-none"
    ></div>
    <div
      class="w-40 h-40 rounded-full bg-white/5 absolute -bottom-16 right-40 pointer-events-none"
    ></div>

    <div
      class="flex flex-col md:flex-row md:items-center md:justify-between gap-5 relative z-10"
    >
      <div>
        <h2 class="text-2xl sm:text-3xl font-semibold tracking-tight">
          Selamat datang kembali, {$currentUser?.username || "Admin"}!
        </h2>
        <p class="text-white/80 mt-1.5 text-sm sm:text-base max-w-xl">
          Ringkasan data pengguna, topik pembelajaran, dan bank soal Skill Drill
          Anda saat ini.
        </p>
      </div>
      <div class="shrink-0">
        <a
          href="/generate-questions"
          use:link
          class="btn bg-white text-primary hover:bg-white/95 font-medium px-5 h-11"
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
              d="M9.813 15.904 9 18.75l-.813-2.846a4.5 4.5 0 0 0-3.09-3.09L2.25 12l2.846-.813a4.5 4.5 0 0 0 3.09-3.09L9 5.25l.813 2.846a4.5 4.5 0 0 0 3.09 3.09L15.75 12l-2.846.813a4.5 4.5 0 0 0-3.09 3.09Z"
            />
          </svg>
          <span>Generate Soal AI</span>
        </a>
      </div>
    </div>
  </div>

  <!-- 3-Column Stat Grid -->
  <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-6">
    <!-- Users Card -->
    <a
      href="/users"
      use:link
      class="card p-6 flex items-center justify-between hover:border-primary/40 transition group"
    >
      <div>
        <p class="text-sm text-ink-3 font-medium">Total Users</p>
        {#if loading}
          <div class="h-9 w-20 rounded-md animate-pulse bg-page mt-2"></div>
        {:else}
          <p class="text-3xl font-bold text-ink mt-1.5">{userCount}</p>
        {/if}
        <p class="text-xs text-primary font-medium mt-2 group-hover:underline">
          Kelola pengguna →
        </p>
      </div>
      <div
        class="w-12 h-12 rounded-lg bg-primary-light text-primary flex items-center justify-center shrink-0"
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
    </a>

    <!-- Topics Card -->
    <a
      href="/topics"
      use:link
      class="card p-6 flex items-center justify-between hover:border-success/40 transition group"
    >
      <div>
        <p class="text-sm text-ink-3 font-medium">Total Topik</p>
        {#if loading}
          <div class="h-9 w-20 rounded-md animate-pulse bg-page mt-2"></div>
        {:else}
          <p class="text-3xl font-bold text-ink mt-1.5">{topicCount}</p>
        {/if}
        <p class="text-xs text-success font-medium mt-2 group-hover:underline">
          Kelola topik →
        </p>
      </div>
      <div
        class="w-12 h-12 rounded-lg bg-success-light text-success flex items-center justify-center shrink-0"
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
    </a>

    <!-- Questions Card -->
    <a
      href="/questions"
      use:link
      class="card p-6 flex items-center justify-between hover:border-info/40 transition group"
    >
      <div>
        <p class="text-sm text-ink-3 font-medium">Total Soal</p>
        {#if loading}
          <div class="h-9 w-20 rounded-md animate-pulse bg-page mt-2"></div>
        {:else}
          <p class="text-3xl font-bold text-ink mt-1.5">{questionCount}</p>
        {/if}
        <p class="text-xs text-info font-medium mt-2 group-hover:underline">
          Kelola bank soal →
        </p>
      </div>
      <div
        class="w-12 h-12 rounded-lg bg-info-light text-info flex items-center justify-center shrink-0"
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
            d="M9.879 7.519c1.171-1.025 3.071-1.025 4.242 0 1.172 1.025 1.172 2.687 0 3.712-.203.179-.43.326-.67.442-.745.361-1.45.999-1.45 1.827v.75M21 12a9 9 0 1 1-18 0 9 9 0 0 1 18 0Zm-9 5.25h.008v.008H12v-.008Z"
          />
        </svg>
      </div>
    </a>
  </div>

  <!-- Quick Actions Card -->
  <div class="card">
    <div class="card-header">
      <h3 class="card-title">Aksi Cepat</h3>
      <span class="badge badge-primary">Admin Controls</span>
    </div>

    <div class="divide-y divide-dashed divide-line">
      <a
        href="/users"
        use:link
        class="flex items-center justify-between gap-4 px-6 py-4 hover:bg-page/60 transition group"
      >
        <div class="flex items-center gap-4 min-w-0">
          <div
            class="w-10 h-10 rounded-lg bg-primary-light text-primary flex items-center justify-center shrink-0"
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
                d="M15 19.128a9.38 9.38 0 0 0 2.625.372 9.337 9.337 0 0 0 4.121-.952 4.125 4.125 0 0 0-7.533-2.493M15 19.128v-.003c0-1.113-.285-2.16-.786-3.07M15 19.128v.106A12.318 12.318 0 0 1 8.624 21c-2.331 0-4.512-.645-6.374-1.766l-.001-.109a6.375 6.375 0 0 1 11.964-3.07M12 6.375a3.375 3.375 0 1 1-6.75 0 3.375 3.375 0 0 1 6.75 0Zm8.25 2.25a2.625 2.625 0 1 1-5.25 0 2.625 2.625 0 0 1 5.25 0Z"
              />
            </svg>
          </div>
          <div class="min-w-0">
            <h4 class="text-sm font-semibold text-ink">Manajemen Pengguna</h4>
            <p class="text-xs text-ink-3 truncate mt-0.5">
              Tambah, ubah, atau hapus akun siswa dan administrator.
            </p>
          </div>
        </div>
        <svg
          xmlns="http://www.w3.org/2000/svg"
          fill="none"
          viewBox="0 0 24 24"
          stroke-width="1.5"
          stroke="currentColor"
          class="w-4 h-4 text-ink-4 group-hover:text-primary group-hover:translate-x-0.5 transition shrink-0"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            d="m8.25 4.5 7.5 7.5-7.5 7.5"
          />
        </svg>
      </a>

      <a
        href="/topics"
        use:link
        class="flex items-center justify-between gap-4 px-6 py-4 hover:bg-page/60 transition group"
      >
        <div class="flex items-center gap-4 min-w-0">
          <div
            class="w-10 h-10 rounded-lg bg-success-light text-success flex items-center justify-center shrink-0"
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
                d="M12 6.042A8.967 8.967 0 0 0 6 3.75c-1.052 0-2.062.18-3 .512v14.25A8.987 8.987 0 0 1 6 18c2.305 0 4.408.867 6 2.292m0-14.25a8.966 8.966 0 0 1 6-2.292c1.052 0 2.062.18 3 .512v14.25A8.987 8.987 0 0 0 18 18a8.967 8.967 0 0 0-6 2.292m0-14.25v14.25"
              />
            </svg>
          </div>
          <div class="min-w-0">
            <h4 class="text-sm font-semibold text-ink">Manajemen Topik</h4>
            <p class="text-xs text-ink-3 truncate mt-0.5">
              Atur kategori, subjek, dan topik materi pembelajaran.
            </p>
          </div>
        </div>
        <svg
          xmlns="http://www.w3.org/2000/svg"
          fill="none"
          viewBox="0 0 24 24"
          stroke-width="1.5"
          stroke="currentColor"
          class="w-4 h-4 text-ink-4 group-hover:text-primary group-hover:translate-x-0.5 transition shrink-0"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            d="m8.25 4.5 7.5 7.5-7.5 7.5"
          />
        </svg>
      </a>

      <a
        href="/questions"
        use:link
        class="flex items-center justify-between gap-4 px-6 py-4 hover:bg-page/60 transition group"
      >
        <div class="flex items-center gap-4 min-w-0">
          <div
            class="w-10 h-10 rounded-lg bg-info-light text-info flex items-center justify-center shrink-0"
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
                d="M9.879 7.519c1.171-1.025 3.071-1.025 4.242 0 1.172 1.025 1.172 2.687 0 3.712-.203.179-.43.326-.67.442-.745.361-1.45.999-1.45 1.827v.75M21 12a9 9 0 1 1-18 0 9 9 0 0 1 18 0Zm-9 5.25h.008v.008H12v-.008Z"
              />
            </svg>
          </div>
          <div class="min-w-0">
            <h4 class="text-sm font-semibold text-ink">Bank Soal</h4>
            <p class="text-xs text-ink-3 truncate mt-0.5">
              Telusuri, buat, edit, dan kelola soal pilihan ganda.
            </p>
          </div>
        </div>
        <svg
          xmlns="http://www.w3.org/2000/svg"
          fill="none"
          viewBox="0 0 24 24"
          stroke-width="1.5"
          stroke="currentColor"
          class="w-4 h-4 text-ink-4 group-hover:text-primary group-hover:translate-x-0.5 transition shrink-0"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            d="m8.25 4.5 7.5 7.5-7.5 7.5"
          />
        </svg>
      </a>

      <a
        href="/generate-questions"
        use:link
        class="flex items-center justify-between gap-4 px-6 py-4 hover:bg-page/60 transition group"
      >
        <div class="flex items-center gap-4 min-w-0">
          <div
            class="w-10 h-10 rounded-lg bg-warning-light text-warning flex items-center justify-center shrink-0"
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
                d="M9.813 15.904 9 18.75l-.813-2.846a4.5 4.5 0 0 0-3.09-3.09L2.25 12l2.846-.813a4.5 4.5 0 0 0 3.09-3.09L9 5.25l.813 2.846a4.5 4.5 0 0 0 3.09 3.09L15.75 12l-2.846.813a4.5 4.5 0 0 0-3.09 3.09Z"
              />
            </svg>
          </div>
          <div class="min-w-0">
            <h4 class="text-sm font-semibold text-ink">AI Question Generator</h4>
            <p class="text-xs text-ink-3 truncate mt-0.5">
              Buat soal latihan secara otomatis dari topik atau file PDF.
            </p>
          </div>
        </div>
        <svg
          xmlns="http://www.w3.org/2000/svg"
          fill="none"
          viewBox="0 0 24 24"
          stroke-width="1.5"
          stroke="currentColor"
          class="w-4 h-4 text-ink-4 group-hover:text-primary group-hover:translate-x-0.5 transition shrink-0"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            d="m8.25 4.5 7.5 7.5-7.5 7.5"
          />
        </svg>
      </a>
    </div>
  </div>
</Layout>
