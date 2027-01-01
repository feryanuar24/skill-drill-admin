<script lang="ts">
  import { createEventDispatcher } from "svelte";
  import type { User, CreateUserRequest } from "../api/client";

  const dispatch = createEventDispatcher();

  export let user: User | null = null;

  let formData: CreateUserRequest = {
    username: "",
    email: "",
    password: "",
    role: "student",
    is_verified: false,
  };

  let errors: Record<string, string> = {};

  let currentUserId: number | null = null;

  $: if (user) {
    if (user.id !== currentUserId) {
      currentUserId = user.id;
      formData = {
        username: user.username || "",
        email: user.email || "",
        password: "",
        role: user.role ? user.role.toLowerCase() : "student",
        is_verified: user.is_verified ?? false,
      };
    }
  } else if (currentUserId !== null) {
    currentUserId = null;
    formData = {
      username: "",
      email: "",
      password: "",
      role: "student",
      is_verified: false,
    };
  }

  function validateForm(): boolean {
    errors = {};

    if (!formData.username.trim()) {
      errors.username = "Username is required";
    }

    if (!formData.email.trim()) {
      errors.email = "Email is required";
    } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(formData.email)) {
      errors.email = "Invalid email format";
    }

    if (!user && !formData.password) {
      errors.password = "Password is required";
    }

    return Object.keys(errors).length === 0;
  }

  function handleSubmit() {
    if (!validateForm()) {
      return;
    }

    const submitData: any = { ...formData };
    if (user && !submitData.password) {
      delete submitData.password;
    }

    dispatch("submit", submitData);
  }

  function handleClose() {
    dispatch("close");
  }
</script>

<div
  class="fixed inset-0 z-50 bg-ink/40 backdrop-blur-[2px] flex items-center justify-center p-4"
  on:click={handleClose}
  role="presentation"
>
  <div
    class="card rounded-xl w-full max-w-lg overflow-hidden shadow-xl"
    on:click|stopPropagation
    role="presentation"
  >
    <!-- Modal Header -->
    <div class="card-header">
      <h2 class="card-title">
        {user ? "Edit User" : "Tambah User"}
      </h2>
      <button
        type="button"
        class="btn btn-icon btn-secondary rounded-lg text-ink-3 hover:text-ink"
        on:click={handleClose}
        aria-label="Close"
      >
        ✕
      </button>
    </div>

    <!-- Modal Form -->
    <form on:submit|preventDefault={handleSubmit} class="card-body space-y-4">
      <div>
        <label for="username" class="form-label">
          Username <span class="text-danger">*</span>
        </label>
        <input
          id="username"
          type="text"
          bind:value={formData.username}
          placeholder="e.g. john_doe"
          class="form-input {errors.username ? 'border-danger' : ''}"
        />
        {#if errors.username}
          <p class="mt-1.5 text-xs text-danger">{errors.username}</p>
        {/if}
      </div>

      <div>
        <label for="email" class="form-label">
          Email <span class="text-danger">*</span>
        </label>
        <input
          id="email"
          type="email"
          bind:value={formData.email}
          placeholder="e.g. user@example.com"
          class="form-input {errors.email ? 'border-danger' : ''}"
        />
        {#if errors.email}
          <p class="mt-1.5 text-xs text-danger">{errors.email}</p>
        {/if}
      </div>

      <div>
        <label for="password" class="form-label">
          Password {#if user}<span class="text-xs font-normal text-ink-3"
              >(kosongkan jika tidak diubah)</span
            >{:else}<span class="text-danger">*</span>{/if}
        </label>
        <input
          id="password"
          type="password"
          bind:value={formData.password}
          placeholder="••••••••"
          required={!user}
          class="form-input {errors.password ? 'border-danger' : ''}"
        />
        {#if errors.password}
          <p class="mt-1.5 text-xs text-danger">{errors.password}</p>
        {/if}
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
        <div>
          <label for="role" class="form-label">Role</label>
          <select id="role" bind:value={formData.role} class="form-input">
            <option value="student">Student</option>
            <option value="admin">Admin</option>
          </select>
        </div>

        <div>
          <label for="is_verified" class="form-label">Status Verifikasi</label>
          <select
            id="is_verified"
            bind:value={formData.is_verified}
            class="form-input"
          >
            <option value={true}>Verified</option>
            <option value={false}>Unverified</option>
          </select>
        </div>
      </div>

      <!-- Modal Footer -->
      <div
        class="flex items-center justify-end gap-2.5 pt-4 border-t border-line"
      >
        <button type="button" class="btn btn-secondary" on:click={handleClose}>
          Batal
        </button>
        <button type="submit" class="btn btn-primary">Simpan</button>
      </div>
    </form>
  </div>
</div>
