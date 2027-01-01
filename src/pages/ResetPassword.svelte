<script lang="ts">
  import { onMount } from "svelte";
  import apiClient from "../api/client";
  import { link } from "../stores/routerCompat";
  import AuthLayout from "../components/AuthLayout.svelte";

  let token = "";
  let password = "";
  let confirmPassword = "";

  let loading = false;
  let success = false;
  let error = "";
  let fieldErrors: Record<string, string[]> = {};

  // Password rules validation
  $: hasMinLength = password.length >= 8;
  $: hasUpper = /[A-Z]/.test(password);
  $: hasLower = /[a-z]/.test(password);
  $: hasNumber = /[0-9]/.test(password);
  $: hasSymbol = /[^A-Za-z0-9]/.test(password);
  $: passwordsMatch = password.length > 0 && password === confirmPassword;
  $: isPasswordValid =
    hasMinLength && hasUpper && hasLower && hasNumber && hasSymbol;

  onMount(() => {
    const urlParams = new URLSearchParams(window.location.search);
    const tokenFromUrl = urlParams.get("token");
    if (tokenFromUrl && tokenFromUrl.trim()) {
      token = tokenFromUrl.trim();
    }
  });

  async function handleResetPassword() {
    error = "";
    fieldErrors = {};

    if (!token.trim()) {
      error = "Please provide the reset token.";
      return;
    }

    if (!isPasswordValid) {
      error =
        "Password must be at least 8 characters and contain uppercase, lowercase, numbers, and symbols.";
      return;
    }

    if (password !== confirmPassword) {
      error = "Passwords do not match.";
      return;
    }

    loading = true;

    try {
      await apiClient.resetPassword({
        token: token.trim(),
        password,
      });
      success = true;
    } catch (err: any) {
      if (err.response?.data?.errors) {
        fieldErrors = err.response.data.errors;
        error =
          err.response?.data?.message ||
          "Password reset failed. Please check the requirements.";
      } else {
        error =
          err.response?.data?.message ||
          "Failed to reset password. The token may be invalid or expired.";
      }
    } finally {
      loading = false;
    }
  }

  function handleKeyPress(e: KeyboardEvent) {
    if (e.key === "Enter") {
      handleResetPassword();
    }
  }
</script>

<AuthLayout
  title={success ? "Password Diperbarui" : "Reset Password"}
  subtitle={success
    ? "Password Anda berhasil diubah. Silakan masuk dengan password baru."
    : "Atur password baru yang aman untuk akun Anda"}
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
            d="M9 12.75 11.25 15 15 9.75M21 12a9 9 0 1 1-18 0 9 9 0 0 1 18 0Z"
          />
        </svg>
        <span>Password akun Anda telah berhasil diatur ulang.</span>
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
          {#if Object.keys(fieldErrors).length > 0}
            <ul class="mt-1 list-disc list-inside text-xs space-y-0.5">
              {#each Object.entries(fieldErrors) as [field, messages]}
                {#each messages as msg}
                  <li>{msg}</li>
                {/each}
              {/each}
            </ul>
          {/if}
        </div>
      </div>
    {/if}

    <form on:submit|preventDefault={handleResetPassword} class="space-y-4">
      <div>
        <label for="reset-token" class="form-label">Token Reset</label>
        <input
          id="reset-token"
          type="text"
          bind:value={token}
          placeholder="Tempel token reset Anda"
          required
          class="form-input font-mono"
        />
      </div>

      <div>
        <label for="reset-password" class="form-label">Password Baru</label>
        <input
          id="reset-password"
          type="password"
          bind:value={password}
          placeholder="••••••••"
          required
          class="form-input {fieldErrors.password ? 'border-danger' : ''}"
        />
        {#if fieldErrors.password}
          <p class="mt-1.5 text-xs text-danger">{fieldErrors.password[0]}</p>
        {/if}

        <!-- Password Requirements Checklist -->
        {#if password.length > 0}
          <div
            class="mt-2.5 p-3 bg-page border border-line rounded-lg text-xs space-y-1.5"
          >
            <div class="font-medium text-ink-2">Syarat Password:</div>
            <div class="grid grid-cols-2 gap-x-2 gap-y-1">
              <div
                class="flex items-center gap-1.5 {hasMinLength
                  ? 'text-success'
                  : 'text-ink-4'}"
              >
                <span>{hasMinLength ? "✓" : "○"}</span>
                <span>Min 8 karakter</span>
              </div>
              <div
                class="flex items-center gap-1.5 {hasUpper
                  ? 'text-success'
                  : 'text-ink-4'}"
              >
                <span>{hasUpper ? "✓" : "○"}</span>
                <span>Huruf besar (A-Z)</span>
              </div>
              <div
                class="flex items-center gap-1.5 {hasLower
                  ? 'text-success'
                  : 'text-ink-4'}"
              >
                <span>{hasLower ? "✓" : "○"}</span>
                <span>Huruf kecil (a-z)</span>
              </div>
              <div
                class="flex items-center gap-1.5 {hasNumber
                  ? 'text-success'
                  : 'text-ink-4'}"
              >
                <span>{hasNumber ? "✓" : "○"}</span>
                <span>Angka (0-9)</span>
              </div>
              <div
                class="flex items-center gap-1.5 {hasSymbol
                  ? 'text-success'
                  : 'text-ink-4'} col-span-2"
              >
                <span>{hasSymbol ? "✓" : "○"}</span>
                <span>Karakter spesial (!@#$...)</span>
              </div>
            </div>
          </div>
        {/if}
      </div>

      <div>
        <label for="reset-confirm-password" class="form-label"
          >Konfirmasi Password Baru</label
        >
        <input
          id="reset-confirm-password"
          type="password"
          bind:value={confirmPassword}
          placeholder="••••••••"
          required
          on:keypress={handleKeyPress}
          class="form-input"
        />
        {#if confirmPassword.length > 0 && !passwordsMatch}
          <p class="mt-1.5 text-xs text-danger">Password tidak cocok</p>
        {/if}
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
          <span>Memperbarui...</span>
        {:else}
          <span>Reset Password</span>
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
          Butuh token baru?
          <a href="/forgot-password" use:link class="text-primary font-medium hover:underline">
            Minta Ulang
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
