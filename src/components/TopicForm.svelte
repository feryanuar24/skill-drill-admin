<script lang="ts">
  import { createEventDispatcher } from "svelte";
  import type { Topic, CreateTopicRequest } from "../api/client";

  const dispatch = createEventDispatcher();

  export let topic: Topic | null = null;

  let formData: CreateTopicRequest = {
    name: "",
    description: "",
  };

  let errors: Record<string, string> = {};

  let currentTopicId: number | null = null;

  $: if (topic) {
    if (topic.id !== currentTopicId) {
      currentTopicId = topic.id;
      formData = {
        name: topic.name || "",
        description: topic.description || "",
      };
    }
  } else if (currentTopicId !== null) {
    currentTopicId = null;
    formData = {
      name: "",
      description: "",
    };
  }

  function validateForm(): boolean {
    errors = {};

    if (!formData.name.trim()) {
      errors.name = "Topic name is required";
    }

    if (!formData.description.trim()) {
      errors.description = "Description is required";
    }

    return Object.keys(errors).length === 0;
  }

  function handleSubmit() {
    if (!validateForm()) {
      return;
    }

    dispatch("submit", formData);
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
        {topic ? "Edit Topik" : "Tambah Topik"}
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
        <label for="name" class="form-label">
          Nama Topik <span class="text-danger">*</span>
        </label>
        <input
          id="name"
          type="text"
          bind:value={formData.name}
          placeholder="e.g. Data Structures & Algorithms"
          class="form-input {errors.name ? 'border-danger' : ''}"
        />
        {#if errors.name}
          <p class="mt-1.5 text-xs text-danger">{errors.name}</p>
        {/if}
      </div>

      <div>
        <label for="description" class="form-label">
          Deskripsi <span class="text-danger">*</span>
        </label>
        <textarea
          id="description"
          bind:value={formData.description}
          placeholder="Enter a brief overview of this learning topic..."
          rows="4"
          class="form-input {errors.description ? 'border-danger' : ''}"
        />
        {#if errors.description}
          <p class="mt-1.5 text-xs text-danger">{errors.description}</p>
        {/if}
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
