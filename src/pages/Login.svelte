<script lang="ts">
  import apiClient, { type LoginResponse } from "../api/client";
  import { login } from "../stores/auth";
  import { replace, link } from "../stores/routerCompat";
  import AuthLayout from "../components/AuthLayout.svelte";

  let email = "";
  let password = "";
  let error = "";
  let loading = false;

  async function handleLogin() {
    error = "";
    loading = true;

    try {
      const response: LoginResponse = await apiClient.login(email, password);
      apiClient.setToken(response.token);
      login(response.token, response.user);
      replace("/dashboard");
    } catch (err: any) {
      error =
        err.response?.data?.message ||
        "Login failed. Please check your credentials.";
    } finally {
      loading = false;
    }
  }

  function handleKeyPress(e: KeyboardEvent) {
    if (e.key === "Enter") {
      handleLogin();
    }
  }
</script>

<AuthLayout
  title="Masuk ke Portal Admin"
  subtitle="Silakan masuk untuk mengelola platform Skill Drill"
>
  {#if error}
    <div
      class="mb-5 bg-danger-light text-danger rounded-lg p-3 text-sm flex items-start gap-2.5"
    >
      <svg
        xmlns="http://www.w3.org/2000/svg"
        fill="none"
        viewBox="0 0 24 24"
        stroke-width="1.5"
        stroke="currentColor"
        class="w-5 h-5 shrink-0 mt-0.5"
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

  <form on:submit|preventDefault={handleLogin} class="space-y-4">
    <div>
      <label for="email" class="form-label">Email</label>
      <input
        id="email"
        type="email"
        bind:value={email}
        placeholder="admin@example.com"
        required
        on:keypress={handleKeyPress}
        class="form-input"
      />
    </div>

    <div>
      <div class="flex items-center justify-between mb-2">
        <label for="password" class="form-label mb-0">Password</label>
        <a
          href="/forgot-password"
          use:link
          class="text-xs font-medium text-primary hover:underline"
        >
          Lupa password?
        </a>
      </div>
      <input
        id="password"
        type="password"
        bind:value={password}
        placeholder="••••••••"
        required
        on:keypress={handleKeyPress}
        class="form-input"
      />
    </div>

    <button
      type="submit"
      disabled={loading}
      class="btn btn-primary w-full h-11 mt-2"
    >
      {#if loading}
        <svg
          class="animate-spin h-4 w-4 text-white"
          xmlns="http://www.w3.org/2000/svg"
          fill="none"
          viewBox="0 0 24 24"
        >
          <circle
            class="opacity-25"
            cx="12"
            cy="12"
            r="10"
            stroke="currentColor"
            stroke-width="4"
          ></circle>
          <path
            class="opacity-75"
            fill="currentColor"
            d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"
          ></path>
        </svg>
        <span>Memproses...</span>
      {:else}
        <span>Masuk</span>
      {/if}
    </button>

    <div class="pt-4 space-y-2.5 text-center text-sm text-ink-3">
      <p>
        Belum punya akun?
        <a href="/register" use:link class="text-primary font-medium hover:underline">
          Daftar sekarang
        </a>
      </p>
      <p class="text-xs">
        Perlu verifikasi email?
        <a href="/verify-email" use:link class="text-primary font-medium hover:underline">
          Verifikasi Token
        </a>
      </p>
      <div class="pt-2">
        <a
          href="/"
          use:link
          class="inline-flex items-center gap-1.5 text-xs font-medium text-ink-3 hover:text-ink transition"
        >
          <svg
            xmlns="http://www.w3.org/2000/svg"
            fill="none"
            viewBox="0 0 24 24"
            stroke-width="1.5"
            stroke="currentColor"
            class="w-3.5 h-3.5"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              d="M10.5 19.5 3 12m0 0 7.5-7.5M3 12h18"
            />
          </svg>
          <span>Kembali ke Beranda</span>
        </a>
      </div>
    </div>
  </form>
</AuthLayout>
