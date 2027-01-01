<script lang="ts">
  import apiClient from "../api/client";
  import { link } from "../stores/routerCompat";
  import AuthLayout from "../components/AuthLayout.svelte";

  let email = "";
  let loading = false;
  let success = false;
  let error = "";
  let sentEmail = "";

  async function handleForgotPassword() {
    if (!email.trim()) {
      error = "Please enter your email address.";
      return;
    }

    error = "";
    loading = true;

    try {
      await apiClient.forgotPassword(email.trim());
      sentEmail = email.trim();
      success = true;
    } catch (err: any) {
      error =
        err.response?.data?.message ||
        "Failed to send password reset request. Please try again.";
    } finally {
      loading = false;
    }
  }

  function handleKeyPress(e: KeyboardEvent) {
    if (e.key === "Enter") {
      handleForgotPassword();
    }
  }
</script>

<AuthLayout
  title={success ? "Periksa Email Anda" : "Lupa Password"}
  subtitle={success
    ? "Jika akun terdaftar, kami telah mengirimkan token reset password."
    : "Masukkan email akun Anda untuk menerima token reset password"}
>
  {#if success}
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
            d="M21.75 6.75v10.5a2.25 2.25 0 0 1-2.25 2.25h-15a2.25 2.25 0 0 1-2.25-2.25V6.75m19.5 0A2.25 2.25 0 0 0 19.5 4.5h-15a2.25 2.25 0 0 0-2.25 2.25m19.5 0v.243a2.25 2.25 0 0 1-1.07 1.916l-7.5 4.615a2.25 2.25 0 0 1-2.36 0L3.32 8.91a2.25 2.25 0 0 1-1.07-1.916V6.75"
          />
        </svg>
        <span>Permintaan reset password telah dikirim ke:</span>
      </div>

      <div
        class="bg-page border border-line-strong rounded-lg px-4 py-3 font-mono text-sm text-ink break-all text-center"
      >
        {sentEmail}
      </div>

      <p class="text-xs text-ink-3 text-center">
        Ikuti instruksi di dalam email untuk mengatur ulang password Anda.
      </p>

      <div class="flex flex-col gap-2.5 pt-2">
        <a href="/reset-password" use:link class="btn btn-primary w-full h-11">
          Masukkan Token Reset
        </a>
        <a href="/login" use:link class="btn btn-secondary w-full h-11">
          Kembali ke Masuk
        </a>
      </div>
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
        <span>{error}</span>
      </div>
    {/if}

    <form on:submit|preventDefault={handleForgotPassword} class="space-y-4">
      <div>
        <label for="forgot-email" class="form-label">Email</label>
        <input
          id="forgot-email"
          type="email"
          bind:value={email}
          placeholder="admin@example.com"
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
          <span>Mengirim...</span>
        {:else}
          <span>Kirim Token Reset</span>
        {/if}
      </button>

      <div class="pt-4 space-y-2.5 text-center text-sm text-ink-3">
        <p>
          Ingat password Anda?
          <a href="/login" use:link class="text-primary font-medium hover:underline">
            Masuk
          </a>
        </p>
        <p class="text-xs">
          Sudah punya token reset?
          <a href="/reset-password" use:link class="text-primary font-medium hover:underline">
            Reset Password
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
