<script lang="ts">
  import { formatNumericValue, parseNumericExpression } from '../../stores/numericGrading';
  import type { EditableNumericSpec } from '../../stores/types';

  let {
    spec = $bindable(),
    compact = false
  }: {
    spec: EditableNumericSpec;
    compact?: boolean;
  } = $props();

  let parsedVal = $derived(spec.value.trim() ? parseNumericExpression(spec.value) : null);
  let parsedMin = $derived(spec.min.trim() ? parseNumericExpression(spec.min) : null);
  let parsedMax = $derived(spec.max.trim() ? parseNumericExpression(spec.max) : null);
</script>

<div class="numeric-spec-editor {compact ? 'is-compact' : ''}">
  <div class="mode-row">
    <span class="field-label">Match Mode:</span>
    <div class="mode-toggle">
      <button
        type="button"
        class="mode-btn {spec.mode === 'value' ? 'active' : ''}"
        onclick={() => spec.mode = 'value'}
      >
        Value & Tolerance
      </button>
      <button
        type="button"
        class="mode-btn {spec.mode === 'range' ? 'active' : ''}"
        onclick={() => spec.mode = 'range'}
      >
        Min / Max Range
      </button>
    </div>
  </div>

  {#if spec.mode === 'value'}
    <div class="spec-grid">
      <div class="spec-field">
        <span class="sub-label">Target Value</span>
        <input
          type="text"
          bind:value={spec.value}
          class="input-field mono"
          placeholder="e.g. 9.81 or pi/4"
        />
        {#if parsedVal}
          {#if parsedVal.ok && parsedVal.isExpression}
            <span class="expr-hint">= {formatNumericValue(parsedVal.value)}</span>
          {:else if !parsedVal.ok && !parsedVal.empty}
            <span class="expr-err">{parsedVal.error}</span>
          {/if}
        {/if}
      </div>

      <div class="spec-field">
        <span class="sub-label">Tolerance (Optional)</span>
        <div class="tol-row">
          <input
            type="text"
            bind:value={spec.tolerance}
            class="input-field mono tol-input"
            placeholder="0 (exact)"
          />
          <select bind:value={spec.toleranceType} class="input-field tol-select">
            <option value="absolute">± abs</option>
            <option value="percent">± %</option>
          </select>
        </div>
      </div>
    </div>
  {:else}
    <div class="spec-grid">
      <div class="spec-field">
        <span class="sub-label">Minimum (Inclusive)</span>
        <input
          type="text"
          bind:value={spec.min}
          class="input-field mono"
          placeholder="e.g. 1.95"
        />
        {#if parsedMin && parsedMin.ok && parsedMin.isExpression}
          <span class="expr-hint">= {formatNumericValue(parsedMin.value)}</span>
        {:else if parsedMin && !parsedMin.ok && !parsedMin.empty}
          <span class="expr-err">{parsedMin.error}</span>
        {/if}
      </div>

      <div class="spec-field">
        <span class="sub-label">Maximum (Inclusive)</span>
        <input
          type="text"
          bind:value={spec.max}
          class="input-field mono"
          placeholder="e.g. 2.05"
        />
        {#if parsedMax && parsedMax.ok && parsedMax.isExpression}
          <span class="expr-hint">= {formatNumericValue(parsedMax.value)}</span>
        {:else if parsedMax && !parsedMax.ok && !parsedMax.empty}
          <span class="expr-err">{parsedMax.error}</span>
        {/if}
      </div>
    </div>
  {/if}

  <div class="spec-grid">
    <div class="spec-field">
      <span class="sub-label">Unit Suffix (Optional, KaTeX)</span>
      <input
        type="text"
        bind:value={spec.unit}
        class="input-field"
        placeholder={'e.g. $\\text{m/s}^2$'}
      />
    </div>
    <div class="spec-field">
      <span class="sub-label">Display Answer (Optional, KaTeX)</span>
      <input
        type="text"
        bind:value={spec.displayAnswer}
        class="input-field"
        placeholder={'e.g. $\\frac{\\pi}{4}$'}
      />
    </div>
  </div>
</div>

<style>
  .numeric-spec-editor {
    display: flex;
    flex-direction: column;
    gap: 8px;
    background: var(--bg-card);
    border: 1px solid var(--border-color);
    border-radius: 3px;
    padding: 8px;
  }
  .numeric-spec-editor.is-compact {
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
  .spec-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 6px;
  }
  .spec-field {
    display: flex;
    flex-direction: column;
    gap: 3px;
    min-width: 0;
  }
  .sub-label {
    font-size: 9.5px;
    color: var(--text-dim);
    font-weight: 600;
  }
  .tol-row {
    display: flex;
    gap: 4px;
  }
  .tol-input {
    flex: 1;
    min-width: 0;
  }
  .tol-select {
    width: 62px;
    flex-shrink: 0;
    padding: 4px;
    font-size: 10px;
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
  .expr-hint {
    font-size: 9.5px;
    color: var(--text-muted);
    font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  }
  .expr-err {
    font-size: 9.5px;
    color: #e3b341;
  }
</style>
