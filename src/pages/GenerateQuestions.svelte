<script lang="ts">
  import { onMount } from "svelte";
  import Layout from "../components/Layout.svelte";
  import apiClient, { type Topic } from "../api/client";

  let topics: Topic[] = [];
  let selectedTopicId: number | null = null;
  let numQuestions = 5;
  let promptTheme = "";
  let selectedFile: File | null = null;
  let loading = false;
  let error = "";
  let success = "";
  let generatedQuestions: any[] = [];

  onMount(async () => {
    await loadTopics();
  });

  async function loadTopics() {
    try {
      topics = await apiClient.getTopics();
    } catch (err: any) {
      error = err.response?.data?.message || "Failed to load topics";
    }
  }

  function handleFileChange(e: Event) {
    const input = e.target as HTMLInputElement;
    const file = input.files?.[0];
    if (file) {
      if (!file.name.endsWith(".pdf")) {
        error = "Only PDF files are allowed";
        selectedFile = null;
        return;
      }
      if (file.size > 10 * 1024 * 1024) {
        error = "File size must be less than 10MB";
        selectedFile = null;
        return;
      }
      selectedFile = file;
      error = "";
    }
  }

  async function handleGenerate() {
    error = "";
    success = "";
    generatedQuestions = [];

    if (!selectedTopicId) {
      error = "Please select a topic";
      return;
    }

    if (!promptTheme || promptTheme.trim().length < 2) {
      error = "Prompt theme must be at least 2 characters";
      return;
    }

    if (numQuestions < 1 || numQuestions > 50) {
      error = "Number of questions must be between 1 and 50";
      return;
    }

    loading = true;

    try {
      const result = await apiClient.generateQuestions(
        selectedTopicId,
        numQuestions,
        promptTheme,
        selectedFile || undefined,
      );

      if (result?.questions && Array.isArray(result.questions)) {
        generatedQuestions = result.questions;
      } else if (Array.isArray(result)) {
        generatedQuestions = result;
      } else {
        generatedQuestions = [];
      }
      success = `Successfully generated ${generatedQuestions.length} questions!`;
      selectedFile = null;
    } catch (err: any) {
      error = err.response?.data?.message || "Failed to generate questions";
    } finally {
      loading = false;
    }
  }
</script>

<Layout title="AI Question Generator">
  <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
    <!-- Generator Form Card -->
    <div class="card h-fit">
      <div class="card-header">
        <h2 class="card-title">Parameter Soal</h2>
        <span class="badge badge-primary">AI</span>
      </div>

      <div class="card-body">
        {#if error}
          <div
            class="mb-4 bg-danger-light text-danger rounded-lg p-3 text-sm flex items-start gap-2"
          >
            <svg
              xmlns="http://www.w3.org/2000/svg"
              fill="none"
              viewBox="0 0 24 24"
              stroke-width="1.5"
              stroke="currentColor"
              class="w-4 h-4 shrink-0 mt-0.5"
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
            class="mb-4 bg-success-light text-success rounded-lg p-3 text-sm flex items-start gap-2"
          >
            <svg
              xmlns="http://www.w3.org/2000/svg"
              fill="none"
              viewBox="0 0 24 24"
              stroke-width="1.5"
              stroke="currentColor"
              class="w-4 h-4 shrink-0 mt-0.5"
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

        <form on:submit|preventDefault={handleGenerate} class="space-y-4">
          <div>
            <label for="topic" class="form-label">
              Pilih Topik <span class="text-danger">*</span>
            </label>
            <select
              id="topic"
              bind:value={selectedTopicId}
              required
              class="form-input"
            >
              <option value={null}>-- Pilih topik --</option>
              {#each topics as topic}
                <option value={topic.id}>{topic.name}</option>
              {/each}
            </select>
          </div>

          <div>
            <label for="prompt-theme" class="form-label">
              Tema Prompt <span class="text-danger">*</span>
            </label>
            <input
              id="prompt-theme"
              type="text"
              bind:value={promptTheme}
              placeholder="e.g. Go concurrency, AWS networking..."
              required
              class="form-input"
            />
            <span class="text-xs text-ink-4 mt-1 block">
              Fokus materi untuk pembuatan soal
            </span>
          </div>

          <div>
            <label for="num-questions" class="form-label">
              Jumlah Soal <span class="text-danger">*</span>
            </label>
            <input
              id="num-questions"
              type="number"
              bind:value={numQuestions}
              min="1"
              max="50"
              required
              class="form-input"
            />
            <span class="text-xs text-ink-4 mt-1 block">
              Antara 1 hingga 50 soal
            </span>
          </div>

          <div>
            <label for="file" class="form-label">
              Upload PDF <span class="text-xs font-normal text-ink-3"
                >(Opsional)</span
              >
            </label>
            <input
              id="file"
              type="file"
              accept=".pdf"
              on:change={handleFileChange}
              disabled={loading}
              class="block w-full text-xs text-ink-2 border border-line-strong rounded-lg p-1.5 bg-page/40 file:mr-3 file:py-1.5 file:px-3 file:rounded-md file:border-0 file:text-xs file:font-medium file:bg-primary-light file:text-primary hover:file:bg-primary hover:file:text-white file:transition file:cursor-pointer cursor-pointer"
            />
            <span class="text-xs text-ink-4 mt-1 block">
              Maksimal 10MB (khusus file PDF)
            </span>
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
              <span>Menghasilkan Soal...</span>
            {:else}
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
              <span>Generate Soal AI</span>
            {/if}
          </button>
        </form>
      </div>
    </div>

    <!-- Results Column -->
    <div class="lg:col-span-2">
      {#if generatedQuestions.length > 0}
        <div class="card">
          <div class="card-header">
            <h2 class="card-title">
              Hasil Generate ({generatedQuestions.length})
            </h2>
            <span class="badge badge-success">Siap</span>
          </div>

          <div class="card-body space-y-4">
            {#each generatedQuestions as question, idx}
              {@const optionsList = [
                { label: "A", text: question.option_a },
                { label: "B", text: question.option_b },
                { label: "C", text: question.option_c },
                { label: "D", text: question.option_d },
              ].filter(
                (opt) =>
                  opt.text !== undefined &&
                  opt.text !== null &&
                  opt.text !== "",
              )}

              <div class="p-5 rounded-xl border border-line bg-page/40 space-y-3">
                <div class="flex items-start gap-3">
                  <span
                    class="w-7 h-7 rounded-lg bg-primary-light text-primary text-xs font-semibold flex items-center justify-center shrink-0 mt-0.5"
                  >
                    {idx + 1}
                  </span>
                  <p class="text-sm font-medium text-ink leading-relaxed">
                    {question.question_text || question.text}
                  </p>
                </div>

                {#if optionsList.length > 0}
                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 pl-10">
                    {#each optionsList as option}
                      {@const isCorrect =
                        (question.correct_answer || question.answer) ===
                        option.label}
                      <div
                        class="flex items-start gap-2 p-2.5 rounded-lg border text-xs {isCorrect
                          ? 'bg-success-light text-success border-success/30 font-medium'
                          : 'bg-white text-ink-2 border-line'}"
                      >
                        <span
                          class="w-5 h-5 rounded text-[11px] font-semibold flex items-center justify-center shrink-0 {isCorrect
                            ? 'bg-success text-white'
                            : 'bg-page text-ink-3'}"
                        >
                          {option.label}
                        </span>
                        <span class="break-words pt-0.5">{option.text}</span>
                      </div>
                    {/each}
                  </div>
                {:else if question.options && Array.isArray(question.options)}
                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 pl-10">
                    {#each question.options as option, optIdx}
                      <div
                        class="flex items-start gap-2 p-2.5 bg-white border border-line rounded-lg text-xs text-ink-2"
                      >
                        <span
                          class="w-5 h-5 rounded bg-page text-ink-3 text-[11px] font-semibold flex items-center justify-center shrink-0"
                        >
                          {String.fromCharCode(65 + optIdx)}
                        </span>
                        <span class="break-words pt-0.5">{option}</span>
                      </div>
                    {/each}
                  </div>
                {/if}

                {#if question.correct_answer || question.answer}
                  <div class="pl-10">
                    <span class="badge badge-success">
                      Jawaban Benar: {question.correct_answer ||
                        question.answer}
                    </span>
                  </div>
                {/if}

                {#if question.explanation}
                  <div class="pl-10">
                    <div
                      class="p-3 bg-primary-light/60 rounded-lg text-xs space-y-1"
                    >
                      <p class="font-semibold text-primary">Penjelasan</p>
                      <p class="text-ink-2 leading-relaxed">
                        {question.explanation}
                      </p>
                    </div>
                  </div>
                {/if}
              </div>
            {/each}
          </div>
        </div>
      {:else}
        <div
          class="card p-10 sm:p-14 text-center flex flex-col items-center justify-center h-full min-h-[360px]"
        >
          <!-- Clean blue inline SVG illustration -->
          <svg
            viewBox="0 0 120 96"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            class="w-28 h-24 mb-5"
            aria-hidden="true"
          >
            <rect
              x="16"
              y="14"
              width="76"
              height="68"
              rx="10"
              fill="#E9F3FF"
              stroke="#1B84FF"
              stroke-width="1.5"
            />
            <rect x="28" y="28" width="40" height="6" rx="3" fill="#1B84FF" />
            <rect
              x="28"
              y="42"
              width="52"
              height="5"
              rx="2.5"
              fill="#1B84FF"
              fill-opacity="0.35"
            />
            <rect
              x="28"
              y="54"
              width="46"
              height="5"
              rx="2.5"
              fill="#1B84FF"
              fill-opacity="0.35"
            />
            <rect
              x="28"
              y="66"
              width="32"
              height="5"
              rx="2.5"
              fill="#1B84FF"
              fill-opacity="0.25"
            />
            <circle cx="92" cy="24" r="14" fill="#1B84FF" />
            <path
              d="M92 17.5L93.8 22.2L98.5 24L93.8 25.8L92 30.5L90.2 25.8L85.5 24L90.2 22.2L92 17.5Z"
              fill="white"
            />
          </svg>
          <h3 class="text-base font-semibold text-ink mb-1">
            Belum Ada Soal yang Dihasilkan
          </h3>
          <p class="text-sm text-ink-3 max-w-sm">
            Pilih topik dan tema prompt di panel sebelah kiri, lalu klik
            "Generate Soal AI" untuk membuat soal otomatis.
          </p>
        </div>
      {/if}
    </div>
  </div>
</Layout>
