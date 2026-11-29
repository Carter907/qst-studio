<script lang="ts">
  import type { EditableMathSpec } from '../../stores/types';
  import MathFieldInput from '../practice/MathFieldInput.svelte';

  let {
    spec = $bindable(),
    compact = false
  }: {
    spec: EditableMathSpec;
    compact?: boolean;
  } = $props();

  let rawLatexMode = $state(false);

  function addAnswerVariant() {
    spec.answers = [...spec.answers, ''];
  }

  function removeAnswerVariant(idx: number) {
    if (spec.answers.length > 1) {
      spec.answers = spec.answers.filter((_, i) => i !== idx);
    }
  }
</script>

<div class="math-spec-editor {compact ? 'is-compact' : ''}">
  <div class="mode-row">
    <span class="field-label">Grading Mode:</span>
    <div class="mode-toggle">
      <button
        type="button"
        class="mode-btn {spec.gradingMode === 'equivalent' ? 'active' : ''}"
        onclick={() => spec.gradingMode = 'equivalent'}
        title="Accept any algebraically equivalent form (e.g. 2x + 1 and 1 + 2x)"
      >
        Equivalent
      </button>
      <button
        type="button"
        class="mode-btn {spec.gradingMode === 'exact' ? 'active' : ''}"
        onclick={() => spec.gradingMode = 'exact'}
        title="Require exact algebraic form (e.g. factored (x-3)(x+3) rather than x^2-9)"
      >
        Exact Form
      </button>
    </div>
  </div>

  <div class="answers-section">
    <div class="answers-header">
      <span class="sub-label">Expected Expression{spec.answers.length > 1 ? 's (any accepted)' : ''}</span>
      <div class="answers-actions">
        <button
          type="button"
          class="mini-btn {rawLatexMode ? 'is-active' : ''}"
          onclick={() => rawLatexMode = !rawLatexMode}
          title={rawLatexMode ? 'Use visual MathLive input' : 'Edit raw LaTeX'}
        >
          {rawLatexMode ? 'Visual' : 'TeX'}
        </button>
        <button
          type="button"
          class="mini-btn"
          onclick={addAnswerVariant}
        >
          + Variant
        </button>
      </div>
    </div>

    {#each spec.answers as _, idx}
      <div class="answer-row">
        {#if rawLatexMode}
          <input
            type="text"
            bind:value={spec.answers[idx]}
            class="input-field mono"
            placeholder={'e.g. 3x^2 + 2 or (x-3)(x+3)'}
          />
        {:else}
          <MathFieldInput
            bind:value={spec.answers[idx]}
            placeholder="Type math..."
            compact={true}
          />
        {/if}
        {#if spec.answers.length > 1}
          <button
            type="button"
            class="btn-delete"
            onclick={() => removeAnswerVariant(idx)}
          >
            Remove
          </button>
        {/if}
      </div>
    {/each}
  </div>

  <div class="spec-field">
    <span class="sub-label">Variables (Optional, comma-separated, e.g. x, y, C)</span>
    <input
      type="text"
      bind:value={spec.variables}
      class="input-field mono"
      placeholder="Auto-detected if omitted"
    />
  </div>
</div>

<style>
  .math-spec-editor {
    display: flex;
    flex-direction: column;
    gap: 8px;
    background: var(--bg-card);
    border: 1px solid var(--border-color);
    border-radius: 3px;
    padding: 8px;
  }
  .math-spec-editor.is-compact {
    background: transparent;
    border: none;
    border-top: 1px dashed var(--border-color);
    border-radius: 0;
    padding: 6px 0 0 0;
    gap: 6px;
  }
  .mode-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 6px;
  }
  .mode-toggle {
    display: inline-flex;
    border: 1px solid var(--border-color);
    border-radius: 3px;
    overflow: hidden;
  }
  .mode-btn {
    background: var(--bg-surface);
    border: none;
    color: var(--text-dim);
    font-size: 10px;
    padding: 3px 7px;
    cursor: pointer;
  }
  .mode-btn.active {
    background: var(--accent-white);
    color: var(--text-dark);
    font-weight: 600;
  }
  .answers-section {
    display: flex;
    flex-direction: column;
    gap: 5px;
  }
  .answers-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 6px;
  }
  .answers-actions {
    display: flex;
    align-items: center;
    gap: 4px;
  }
  .mini-btn {
    background: var(--bg-surface);
    border: 1px solid var(--border-color);
    border-radius: 3px;
    padding: 2px 6px;
    font-size: 9.5px;
    font-weight: 600;
    color: var(--text-muted);
    cursor: pointer;
  }
  .mini-btn:hover {
    border-color: var(--border-focus);
    color: var(--text-main);
  }
  .mini-btn.is-active {
    background: var(--selection-bg);
    border-color: var(--accent-white);
    color: var(--text-main);
  }
  .answer-row {
    display: flex;
    align-items: center;
    gap: 6px;
  }
  .spec-field {
    display: flex;
    flex-direction: column;
    gap: 3px;
  }
  .sub-label {
    font-size: 9.5px;
    color: var(--text-dim);
    font-weight: 600;
  }
  .input-field {
    background: var(--bg-surface);
    border: 1px solid var(--border-color);
    border-radius: 3px;
    padding: 5px 6px;
    font-size: 11px;
    color: var(--text-main);
    width: 100%;
    box-sizing: border-box;
  }
  .input-field:focus {
    outline: none;
    border-color: var(--border-focus);
  }
  .mono {
    font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  }
  .btn-delete {
    background: none;
    border: none;
    color: var(--text-dim);
    cursor: pointer;
    font-size: 10px;
    padding: 1px 3px;
    flex-shrink: 0;
  }
  .btn-delete:hover {
    color: #f85149;
  }
</style>
