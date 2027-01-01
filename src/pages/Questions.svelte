<script lang="ts">
  import { onMount } from "svelte";
  import Layout from "../components/Layout.svelte";
  import apiClient, { type Question, type Topic } from "../api/client";
  import { formatDateTime } from "../utils/helpers";
  import { link } from "../stores/routerCompat";
  import QuestionForm from "../components/QuestionForm.svelte";

  let questions: Question[] = [];
  let topics: Topic[] = [];
  let loading = false;
  let error = "";
  let success = "";

  let showForm = false;
  let editingQuestion: Question | null = null;

  // Filters
  let selectedTopicId: number | "all" = "all";
  let searchQuery = "";

  onMount(async () => {
    await Promise.all([loadTopics(), loadQuestions()]);
  });

  async function loadTopics() {
    try {
      topics = await apiClient.getTopics();
    } catch (err: any) {
      console.error("Failed to load topics:", err);
    }
  }

  async function loadQuestions() {
    loading = true;
    error = "";
    try {
      const topicId =
        selectedTopicId === "all" ? undefined : Number(selectedTopicId);
      questions = await apiClient.getQuestions(topicId, searchQuery);
    } catch (err: any) {
      error = err.response?.data?.message || "Failed to load questions";
    } finally {
      loading = false;
    }
  }

  function handleFilterChange() {
    loadQuestions();
  }

  function handleClearFilters() {
    selectedTopicId = "all";
    searchQuery = "";
    loadQuestions();
  }

  function handleAddNew() {
    editingQuestion = null;
    showForm = true;
  }

  function handleEdit(q: Question) {
    editingQuestion = q;
    showForm = true;
  }

  function handleFormClose() {
    showForm = false;
    editingQuestion = null;
  }

  async function handleFormSubmit(e: CustomEvent) {
    const formData = e.detail;
    error = "";
    success = "";

    try {
      if (editingQuestion) {
        const updated = await apiClient.updateQuestion(
          editingQuestion.id,
          formData,
        );
        // Retain topic name from topic list if not populated
        if (!updated.topic && topics.length > 0) {
          updated.topic = topics.find((t) => t.id === updated.topic_id);
        }
        questions = questions.map((q) => (q.id === updated.id ? updated : q));
        success = "Question updated successfully!";
      } else {
        const created = await apiClient.createQuestion(formData);
        if (!created.topic && topics.length > 0) {
          created.topic = topics.find((t) => t.id === created.topic_id);
        }
        questions = [created, ...questions];
        success = "Question created successfully!";
      }
      handleFormClose();
    } catch (err: any) {
      error = err.response?.data?.message || "Failed to save question";
    }
  }

  async function handleDelete(q: Question) {
    const snippet =
      q.question_text.length > 40
        ? q.question_text.slice(0, 40) + "..."
        : q.question_text;
    if (!confirm(`Are you sure you want to delete question "${snippet}"?`)) {
      return;
    }

    error = "";
    success = "";
    try {
      await apiClient.deleteQuestion(q.id);
      questions = questions.filter((item) => item.id !== q.id);
      success = "Question deleted successfully!";
    } catch (err: any) {
      error = err.response?.data?.message || "Failed to delete question";
    }
  }

  function getTopicName(topicId: number, topic?: Topic): string {
    if (topic?.name) return topic.name;
    const found = topics.find((t) => t.id === topicId);
    return found ? found.name : `Topic #${topicId}`;
  }
</script>

<Layout title="Bank Soal">
  <!-- Alerts -->
  {#if error}
    <div
      class="mb-5 bg-danger-light text-danger rounded-lg p-3.5 text-sm flex items-center gap-2.5"
    >
      <svg
        xmlns="http://www.w3.org/2000/svg"
        fill="none"
        viewBox="0 0 24 24"
        stroke-width="1.5"
        stroke="currentColor"
        class="w-5 h-5 shrink-0"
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

  {#if success}
    <div
      class="mb-5 bg-success-light text-success rounded-lg p-3.5 text-sm flex items-center gap-2.5"
    >
      <svg
        xmlns="http://www.w3.org/2000/svg"
        fill="none"
        viewBox="0 0 24 24"
        stroke-width="1.5"
        stroke="currentColor"
        class="w-5 h-5 shrink-0"
      >
        <path
          stroke-linecap="round"
          stroke-linejoin="round"
          d="M9 12.75 11.25 15 15 9.75M21 12a9 9 0 1 1-18 0 9 9 0 0 1 18 0Z"
        />
      </svg>
      <span>{success}</span>
    </div>
  {/if}

  <!-- Toolbar Card -->
  <div class="card mb-6">
    <div class="card-header flex-wrap gap-3">
      <div class="flex items-center gap-2.5">
        <h2 class="card-title">Daftar Soal</h2>
        <span class="badge badge-gray">{questions.length}</span>
      </div>
      <div class="flex flex-wrap items-center gap-2.5">
        <a href="/generate-questions" use:link class="btn btn-light">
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
          <span>AI Generator</span>
        </a>
        <button type="button" class="btn btn-primary" on:click={handleAddNew}>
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
              d="M12 4.5v15m7.5-7.5h-15"
            />
          </svg>
          <span>Tambah Soal</span>
        </button>
      </div>
    </div>

    <div
      class="px-6 py-4 flex flex-col sm:flex-row items-stretch sm:items-center gap-3"
    >
      <!-- Topic Filter -->
      <div class="sm:w-60">
        <label for="filter-topic" class="sr-only">Filter by Topic</label>
        <select
          id="filter-topic"
          bind:value={selectedTopicId}
          on:change={handleFilterChange}
          class="form-input"
        >
          <option value="all">Semua Topik ({topics.length})</option>
          {#each topics as topic}
            <option value={topic.id}>{topic.name}</option>
          {/each}
        </select>
      </div>

      <!-- Search Box -->
      <div class="relative flex-1">
        <svg
          xmlns="http://www.w3.org/2000/svg"
          fill="none"
          viewBox="0 0 24 24"
          stroke-width="1.5"
          stroke="currentColor"
          class="w-4 h-4 text-ink-4 absolute left-3 top-1/2 -translate-y-1/2 pointer-events-none"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            d="m21 21-5.197-5.197m0 0A7.5 7.5 0 1 0 5.196 5.196a7.5 7.5 0 0 0 10.607 10.607Z"
          />
        </svg>
        <input
          type="text"
          bind:value={searchQuery}
          on:input={handleFilterChange}
          placeholder="Cari pertanyaan atau penjelasan..."
          class="form-input pl-10"
        />
      </div>

      {#if selectedTopicId !== "all" || searchQuery}
        <button
          type="button"
          class="btn btn-light-danger shrink-0"
          on:click={handleClearFilters}
        >
          Reset
        </button>
      {/if}
    </div>
  </div>

  <!-- Form Modal -->
  {#if showForm}
    <QuestionForm
      question={editingQuestion}
      {topics}
      on:submit={handleFormSubmit}
      on:close={handleFormClose}
    />
  {/if}

  <!-- Questions Display List -->
  {#if loading}
    <div
      class="card py-16 flex flex-col items-center justify-center text-ink-3 gap-3"
    >
      <div
        class="w-8 h-8 rounded-full border-2 border-primary border-t-transparent animate-spin"
      ></div>
      <span class="text-sm font-medium">Memuat daftar soal...</span>
    </div>
  {:else if questions.length === 0}
    <div
      class="card py-16 px-6 flex flex-col items-center justify-center text-center gap-2"
    >
      <div
        class="w-12 h-12 rounded-xl bg-primary-light text-primary flex items-center justify-center mb-1"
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
      <h3 class="text-sm font-semibold text-ink">
        {selectedTopicId !== "all" || searchQuery
          ? "Tidak ada soal yang cocok"
          : "Belum ada soal di bank soal"}
      </h3>
      <p class="text-xs text-ink-3 max-w-md">
        {selectedTopicId !== "all" || searchQuery
          ? "Coba ubah kata kunci pencarian atau filter topik Anda."
          : "Mulai bangun bank soal dengan menambahkan soal secara manual atau menggunakan AI Generator."}
      </p>
      <div class="flex flex-wrap items-center justify-center gap-2.5 pt-3">
        {#if selectedTopicId !== "all" || searchQuery}
          <button
            type="button"
            class="btn btn-secondary btn-sm"
            on:click={handleClearFilters}
          >
            Reset Filter
          </button>
        {:else}
          <button
            type="button"
            class="btn btn-primary btn-sm"
            on:click={handleAddNew}
          >
            + Tambah Soal Pertama
          </button>
          <a href="/generate-questions" use:link class="btn btn-light btn-sm">
            AI Generator
          </a>
        {/if}
      </div>
    </div>
  {:else}
    <div class="space-y-4">
      {#each questions as q (q.id)}
        <div class="card p-6 space-y-4">
          <!-- Card Header -->
          <div
            class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 pb-3 border-b border-dashed border-line"
          >
            <div class="flex flex-wrap items-center gap-2">
              <span class="badge badge-gray">#{q.id}</span>
              <span class="badge badge-primary">
                {getTopicName(q.topic_id, q.topic)}
              </span>
              <span class="badge badge-info">
                Kunci: {q.correct_answer?.toUpperCase() || "-"}
              </span>
              <span class="text-xs text-ink-4 ml-1">
                {formatDateTime(q.created_at)}
              </span>
            </div>

            <!-- Actions -->
            <div class="flex items-center gap-1.5 shrink-0">
              <button
                type="button"
                class="btn btn-icon btn-light rounded-lg"
                on:click={() => handleEdit(q)}
                title="Edit"
                aria-label="Edit Question"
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
                    d="m16.862 4.487 1.687-1.688a1.875 1.875 0 1 1 2.652 2.652L6.832 19.82a4.5 4.5 0 0 1-1.897 1.13l-2.685.8.8-2.685a4.5 4.5 0 0 1 1.13-1.897L16.863 4.487Zm0 0L19.5 7.125"
                  />
                </svg>
              </button>

              <button
                type="button"
                class="btn btn-icon btn-light-danger rounded-lg"
                on:click={() => handleDelete(q)}
                title="Hapus"
                aria-label="Delete Question"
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
                    d="m14.74 9-.346 9m-4.788 0L9.26 9m9.968-3.21c.342.052.682.107 1.022.166m-1.022-.165L18.16 19.673a2.25 2.25 0 0 1-2.244 2.077H8.084a2.25 2.25 0 0 1-2.244-2.077L4.772 5.79m14.456 0a48.108 48.108 0 0 0-3.478-.397m-12 .562c.34-.059.68-.114 1.022-.165m0 0a48.11 48.11 0 0 1 3.478-.397m7.5 0v-.916c0-1.18-.91-2.164-2.09-2.201a51.964 51.964 0 0 0-3.32 0c-1.18.037-2.09 1.022-2.09 2.201v.916m7.5 0a48.667 48.667 0 0 0-7.5 0"
                  />
                </svg>
              </button>
            </div>
          </div>

          <!-- Question Text -->
          <p class="text-sm sm:text-base font-medium text-ink leading-relaxed">
            {q.question_text}
          </p>

          <!-- Options Grid -->
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
            {#each [{ label: "A", text: q.option_a }, { label: "B", text: q.option_b }, { label: "C", text: q.option_c }, { label: "D", text: q.option_d }] as opt}
              {@const isCorrect = q.correct_answer?.toUpperCase() === opt.label}
              <div
                class="flex items-start gap-2.5 p-3 rounded-lg border text-sm transition {isCorrect
                  ? 'border-success/30 bg-success-light text-ink'
                  : 'border-line bg-page/50 text-ink-2'}"
              >
                <span
                  class="w-6 h-6 rounded-md text-xs font-semibold flex items-center justify-center shrink-0 {isCorrect
                    ? 'bg-success text-white'
                    : 'bg-white border border-line-strong text-ink-2'}"
                >
                  {opt.label}
                </span>
                <span class="flex-1 break-words leading-snug pt-0.5"
                  >{opt.text}</span
                >
                {#if isCorrect}
                  <svg
                    xmlns="http://www.w3.org/2000/svg"
                    fill="none"
                    viewBox="0 0 24 24"
                    stroke-width="2"
                    stroke="currentColor"
                    class="w-4 h-4 text-success shrink-0 mt-1"
                  >
                    <path
                      stroke-linecap="round"
                      stroke-linejoin="round"
                      d="m4.5 12.75 6 6 9-13.5"
                    />
                  </svg>
                {/if}
              </div>
            {/each}
          </div>

          <!-- Explanation section if present -->
          {#if q.explanation}
            <div class="p-3.5 bg-primary-light/60 rounded-lg text-sm space-y-1">
              <p class="text-xs font-semibold text-primary">Penjelasan</p>
              <p class="text-ink-2 leading-relaxed text-xs sm:text-sm">
                {q.explanation}
              </p>
            </div>
          {/if}
        </div>
      {/each}
    </div>
  {/if}
</Layout>
