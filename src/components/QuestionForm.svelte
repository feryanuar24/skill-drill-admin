<script lang="ts">
  import { createEventDispatcher } from "svelte";
  import type { Question, Topic, CreateQuestionRequest } from "../api/client";

  const dispatch = createEventDispatcher();

  export let question: Question | null = null;
  export let topics: Topic[] = [];

  let formData: CreateQuestionRequest = {
    topic_id: topics.length > 0 ? topics[0].id : 0,
    question_text: "",
    option_a: "",
    option_b: "",
    option_c: "",
    option_d: "",
    correct_answer: "A",
    explanation: "",
  };

  let errors: Record<string, string> = {};
  let currentQuestionId: number | null = null;

  $: if (question) {
    if (question.id !== currentQuestionId) {
      currentQuestionId = question.id;
      formData = {
        topic_id: question.topic_id,
        question_text: question.question_text || "",
        option_a: question.option_a || "",
        option_b: question.option_b || "",
        option_c: question.option_c || "",
        option_d: question.option_d || "",
        correct_answer: question.correct_answer?.toUpperCase() || "A",
        explanation: question.explanation || "",
      };
    }
  } else if (currentQuestionId !== null) {
    currentQuestionId = null;
    formData = {
      topic_id: topics.length > 0 ? topics[0].id : 0,
      question_text: "",
      option_a: "",
      option_b: "",
      option_c: "",
      option_d: "",
      correct_answer: "A",
      explanation: "",
    };
  }

  function validateForm(): boolean {
    errors = {};

    if (!formData.topic_id || formData.topic_id === 0) {
      errors.topic_id = "Please select a topic";
    }

    if (!formData.question_text.trim()) {
      errors.question_text = "Question text is required";
    } else if (formData.question_text.trim().length < 5) {
      errors.question_text = "Question text must be at least 5 characters";
    }

    if (!formData.option_a.trim()) {
      errors.option_a = "Option A is required";
    }

    if (!formData.option_b.trim()) {
      errors.option_b = "Option B is required";
    }

    if (!formData.option_c.trim()) {
      errors.option_c = "Option C is required";
    }

    if (!formData.option_d.trim()) {
      errors.option_d = "Option D is required";
    }

    if (!formData.correct_answer) {
      errors.correct_answer = "Please select the correct answer";
    }

    return Object.keys(errors).length === 0;
  }

  function handleSubmit() {
    if (!validateForm()) {
      return;
    }

    dispatch("submit", {
      ...formData,
      topic_id: Number(formData.topic_id),
      correct_answer: formData.correct_answer.toUpperCase(),
    });
  }

  function handleClose() {
    dispatch("close");
  }
</script>

<div
  class="fixed inset-0 z-50 bg-ink/40 backdrop-blur-[2px] flex items-center justify-center p-4 overflow-y-auto"
  on:click={handleClose}
  role="presentation"
>
  <div
    class="card rounded-xl w-full max-w-2xl my-8 overflow-hidden shadow-xl"
    on:click|stopPropagation
    role="presentation"
  >
    <!-- Modal Header -->
    <div class="card-header">
      <h2 class="card-title">
        {question ? "Edit Soal" : "Tambah Soal"}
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
    <form
      on:submit|preventDefault={handleSubmit}
      class="card-body space-y-4 max-h-[80vh] overflow-y-auto"
    >
      <!-- Topic Selector -->
      <div>
        <label for="topic_id" class="form-label">
          Topik <span class="text-danger">*</span>
        </label>
        <select
          id="topic_id"
          bind:value={formData.topic_id}
          class="form-input {errors.topic_id ? 'border-danger' : ''}"
        >
          <option value={0} disabled>-- Pilih Topik --</option>
          {#each topics as topic}
            <option value={topic.id}>{topic.name}</option>
          {/each}
        </select>
        {#if errors.topic_id}
          <p class="mt-1.5 text-xs text-danger">{errors.topic_id}</p>
        {/if}
      </div>

      <!-- Question Text -->
      <div>
        <label for="question_text" class="form-label">
          Pertanyaan <span class="text-danger">*</span>
        </label>
        <textarea
          id="question_text"
          bind:value={formData.question_text}
          placeholder="Enter the question or problem prompt..."
          rows="3"
          class="form-input {errors.question_text ? 'border-danger' : ''}"
        />
        {#if errors.question_text}
          <p class="mt-1.5 text-xs text-danger">{errors.question_text}</p>
        {/if}
      </div>

      <!-- Multiple Choice Options -->
      <div class="space-y-3">
        <span class="form-label mb-1">
          Pilihan Jawaban <span class="text-danger">*</span>
        </span>

        <!-- Option A -->
        <div>
          <div class="flex items-center gap-2.5">
            <label
              for="option_a"
              class="w-9 h-9 rounded-lg bg-page border border-line-strong text-ink-2 flex items-center justify-center text-xs font-semibold shrink-0 cursor-pointer"
            >
              A
            </label>
            <input
              id="option_a"
              type="text"
              bind:value={formData.option_a}
              placeholder="Option A text"
              class="form-input {errors.option_a ? 'border-danger' : ''}"
            />
          </div>
          {#if errors.option_a}
            <p class="mt-1 ml-11 text-xs text-danger">{errors.option_a}</p>
          {/if}
        </div>

        <!-- Option B -->
        <div>
          <div class="flex items-center gap-2.5">
            <label
              for="option_b"
              class="w-9 h-9 rounded-lg bg-page border border-line-strong text-ink-2 flex items-center justify-center text-xs font-semibold shrink-0 cursor-pointer"
            >
              B
            </label>
            <input
              id="option_b"
              type="text"
              bind:value={formData.option_b}
              placeholder="Option B text"
              class="form-input {errors.option_b ? 'border-danger' : ''}"
            />
          </div>
          {#if errors.option_b}
            <p class="mt-1 ml-11 text-xs text-danger">{errors.option_b}</p>
          {/if}
        </div>

        <!-- Option C -->
        <div>
          <div class="flex items-center gap-2.5">
            <label
              for="option_c"
              class="w-9 h-9 rounded-lg bg-page border border-line-strong text-ink-2 flex items-center justify-center text-xs font-semibold shrink-0 cursor-pointer"
            >
              C
            </label>
            <input
              id="option_c"
              type="text"
              bind:value={formData.option_c}
              placeholder="Option C text"
              class="form-input {errors.option_c ? 'border-danger' : ''}"
            />
          </div>
          {#if errors.option_c}
            <p class="mt-1 ml-11 text-xs text-danger">{errors.option_c}</p>
          {/if}
        </div>

        <!-- Option D -->
        <div>
          <div class="flex items-center gap-2.5">
            <label
              for="option_d"
              class="w-9 h-9 rounded-lg bg-page border border-line-strong text-ink-2 flex items-center justify-center text-xs font-semibold shrink-0 cursor-pointer"
            >
              D
            </label>
            <input
              id="option_d"
              type="text"
              bind:value={formData.option_d}
              placeholder="Option D text"
              class="form-input {errors.option_d ? 'border-danger' : ''}"
            />
          </div>
          {#if errors.option_d}
            <p class="mt-1 ml-11 text-xs text-danger">{errors.option_d}</p>
          {/if}
        </div>
      </div>

      <!-- Correct Answer Selection -->
      <div>
        <span class="form-label">
          Jawaban Benar <span class="text-danger">*</span>
        </span>
        <div class="grid grid-cols-4 gap-2.5">
          {#each ["A", "B", "C", "D"] as opt}
            <button
              type="button"
              class="h-10 px-3 rounded-lg border text-sm font-medium transition cursor-pointer flex items-center justify-center gap-1.5 {formData.correct_answer ===
              opt
                ? 'border-primary bg-primary-light text-primary'
                : 'border-line-strong bg-white text-ink-2 hover:bg-page'}"
              on:click={() => (formData.correct_answer = opt)}
            >
              {#if formData.correct_answer === opt}
                <svg
                  xmlns="http://www.w3.org/2000/svg"
                  fill="none"
                  viewBox="0 0 24 24"
                  stroke-width="2"
                  stroke="currentColor"
                  class="w-3.5 h-3.5"
                >
                  <path
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    d="m4.5 12.75 6 6 9-13.5"
                  />
                </svg>
              {/if}
              <span>{opt}</span>
            </button>
          {/each}
        </div>
        {#if errors.correct_answer}
          <p class="mt-1.5 text-xs text-danger">{errors.correct_answer}</p>
        {/if}
      </div>

      <!-- Explanation -->
      <div>
        <label for="explanation" class="form-label">
          Penjelasan <span class="text-xs font-normal text-ink-3"
            >(Opsional)</span
          >
        </label>
        <textarea
          id="explanation"
          bind:value={formData.explanation}
          placeholder="Explain why the correct answer is right..."
          rows="3"
          class="form-input"
        />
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
