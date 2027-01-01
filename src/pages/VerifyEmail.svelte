<script lang="ts">
  import { onMount } from "svelte";
  import apiClient from "../api/client";
  import { link } from "../stores/routerCompat";
  import AuthLayout from "../components/AuthLayout.svelte";

  let token = "";
  let loading = false;
  let success = false;
  let error = "";
  let attemptedAutoVerify = false;

  onMount(() => {
    // Check if token is present in URL search parameters
    const urlParams = new URLSearchParams(window.location.search);
    const tokenFromUrl = urlParams.get("token");

    if (tokenFromUrl && tokenFromUrl.trim()) {
      token = tokenFromUrl.trim();
      attemptedAutoVerify = true;
      handleVerify(token);
    }
  });

  async function handleVerify(tokenToVerify?: string) {
    const targetToken = (tokenToVerify || token).trim();
    if (!targetToken) {
      error = "Please enter a valid verification token.";
      return;
    }

    error = "";
    loading = true;

    try {
      await apiClient.verifyEmail(targetToken);
      success = true;
    } catch (err: any) {
      success = false;
      error =
        err.response?.data?.message ||
        "Failed to verify email. The token might be invalid, expired, or already used.";
    } finally {
      loading = false;
    }
  }

  function handleKeyPress(e: KeyboardEvent) {
    if (e.key === "Enter") {
      handleVerify();
    }
  }
</script>

<AuthLayout
  title={loading
    ? "Memverifikasi Token..."
    : success
      ? "Akun Diaktifkan"
      : "Verifikasi Email"}
  subtitle={loading
    ? "Mohon tunggu sementara kami memverifikasi email Anda."
    : success
      ? "Email Anda berhasil diverifikasi. Anda sekarang dapat masuk."
      : "Masukkan token verifikasi yang dikirim ke email Anda"}
>
  {#if loading}
    <div class="py-8 flex flex-col items-center justify-center gap-3">
      <div
        class="w-10 h-10 rounded-full border-2 border-primary border-t-transparent animate-spin"
      ></div>
      <p class="text-sm text-ink-3">Memproses verifikasi...</p>
    </div>
  {:else if success}
    <div class="space-y-4">
      <div
        class="bg-success-light text-success rounded-lg p-3 text-sm flex items-start gap-2.5"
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
            d="M9 12.75 11.25 15 15 9.75M21 12a9 9 0 1 1-18 0 9 9 0 0 1 18 0Z"
          />
        </svg>
        <span>Email Anda telah berhasil diverifikasi.</span>
      </div>

      <a href="/login" use:link class="btn btn-primary w-full h-11">
        Lanjut ke Masuk
      </a>
    </div>
  {:else}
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
        <div class="flex-1">
          <p>{error}</p>
          {#if attemptedAutoVerify}
            <p class="text-xs mt-1 opacity-90">
              Anda dapat menempelkan token lain di bawah ini dan mencoba lagi.
            </p>
          {/if}
        </div>
      </div>
    {/if}

    <form on:submit|preventDefault={() => handleVerify()} class="space-y-4">
      <div>
        <label for="verify-token" class="form-label">Token Verifikasi</label>
        <input
          id="verify-token"
          type="text"
          bind:value={token}
          placeholder="Tempel token verifikasi 64 karakter"
          required
          on:keypress={handleKeyPress}
          class="form-input font-mono"
        />
      </div>

      <button
        type="submit"
        disabled={loading || !token.trim()}
        class="btn btn-primary w-full h-11 mt-2"
      >
        Verifikasi Token
      </button>

      <div class="pt-4 space-y-2.5 text-center text-sm text-ink-3">
        <p>
          Kembali ke
          <a href="/login" use:link class="text-primary font-medium hover:underline">
            Masuk
          </a>
          atau
          <a href="/register" use:link class="text-primary font-medium hover:underline">
            Daftar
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
  {/if}
</AuthLayout>
