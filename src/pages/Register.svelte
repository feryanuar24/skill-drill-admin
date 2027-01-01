<script lang="ts">
  import apiClient, { type RegisterResponse } from "../api/client";
  import { link } from "../stores/routerCompat";
  import AuthLayout from "../components/AuthLayout.svelte";

  let username = "";
  let email = "";
  let password = "";
  let confirmPassword = "";

  let error = "";
  let fieldErrors: Record<string, string[]> = {};
  let loading = false;
  let registeredSuccess = false;
  let registeredEmail = "";

  // Password rules validation
  $: hasMinLength = password.length >= 8;
  $: hasUpper = /[A-Z]/.test(password);
  $: hasLower = /[a-z]/.test(password);
  $: hasNumber = /[0-9]/.test(password);
  $: hasSymbol = /[^A-Za-z0-9]/.test(password);
  $: passwordsMatch = password.length > 0 && password === confirmPassword;
  $: isPasswordValid =
    hasMinLength && hasUpper && hasLower && hasNumber && hasSymbol;

  async function handleRegister() {
    error = "";
    fieldErrors = {};

    // Client-side validations
    if (username.trim().length < 3) {
      error = "Username must be at least 3 characters long.";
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
      const response: RegisterResponse = await apiClient.register({
        username: username.trim(),
        email: email.trim(),
        password,
      });

      registeredEmail = response.user?.email || email;
      registeredSuccess = true;
    } catch (err: any) {
      if (err.response?.data?.errors) {
        fieldErrors = err.response.data.errors;
        error =
          err.response?.data?.message ||
          "Registration failed. Please correct the fields below.";
      } else {
        error =
          err.response?.data?.message ||
          "Registration failed. Please check your information and try again.";
      }
    } finally {
      loading = false;
    }
  }

  function handleKeyPress(e: KeyboardEvent) {
    if (e.key === "Enter") {
      handleRegister();
    }
  }
</script>

<AuthLayout
  title={registeredSuccess ? "Verifikasi Email Anda" : "Buat Akun Baru"}
  subtitle={registeredSuccess
    ? "Pendaftaran berhasil. Silakan verifikasi email Anda untuk mengaktifkan akun."
    : "Daftarkan akun baru untuk mengakses Skill Drill"}
>
  {#if registeredSuccess}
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
        <span>
          Kami telah mengirimkan token verifikasi ke alamat email berikut:
        </span>
      </div>

      <div
        class="bg-page border border-line-strong rounded-lg px-4 py-3 font-mono text-sm text-ink break-all text-center"
      >
        {registeredEmail}
      </div>

      <p class="text-xs text-ink-3 text-center">
        Silakan periksa kotak masuk Anda untuk mendapatkan token verifikasi.
      </p>

      <div class="flex flex-col gap-2.5 pt-2">
        <a href="/verify-email" use:link class="btn btn-primary w-full h-11">
          Masukkan Token Verifikasi
        </a>
        <a href="/login" use:link class="btn btn-secondary w-full h-11">
          Masuk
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

    <form on:submit|preventDefault={handleRegister} class="space-y-4">
      <div>
        <label for="reg-username" class="form-label">Username</label>
        <input
          id="reg-username"
          type="text"
          bind:value={username}
          placeholder="e.g. john_doe"
          required
          minlength="3"
          maxlength="50"
          class="form-input {fieldErrors.username ? 'border-danger' : ''}"
        />
        {#if fieldErrors.username}
          <p class="mt-1.5 text-xs text-danger">{fieldErrors.username[0]}</p>
        {/if}
      </div>

      <div>
        <label for="reg-email" class="form-label">Email</label>
        <input
          id="reg-email"
          type="email"
          bind:value={email}
          placeholder="admin@example.com"
          required
          class="form-input {fieldErrors.email ? 'border-danger' : ''}"
        />
        {#if fieldErrors.email}
          <p class="mt-1.5 text-xs text-danger">{fieldErrors.email[0]}</p>
        {/if}
      </div>

      <div>
        <label for="reg-password" class="form-label">Password</label>
        <input
          id="reg-password"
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
        <label for="reg-confirm-password" class="form-label"
          >Konfirmasi Password</label
        >
        <input
          id="reg-confirm-password"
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
          <span>Mendaftarkan...</span>
        {:else}
          <span>Daftar</span>
        {/if}
      </button>

      <div class="pt-4 space-y-2.5 text-center text-sm text-ink-3">
        <p>
          Sudah punya akun?
          <a href="/login" use:link class="text-primary font-medium hover:underline">
            Masuk
          </a>
        </p>
        <p class="text-xs">
          Sudah punya token verifikasi?
          <a href="/verify-email" use:link class="text-primary font-medium hover:underline">
            Verifikasi Email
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
