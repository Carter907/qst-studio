<script lang="ts">
  import { studio } from '../../state.svelte';
  import { renderMarkdownWithLatex } from '../../markdown';
  import { formatExpectedNumericSpec, parseNumericExpression, type NumericSpecLike } from '../../stores/numericGrading';
  import { stripMathDelimiters } from '../../stores/mathGrading';
  import type { EditableNumericSpec } from '../../stores/types';

  function previewNumericSpec(editable: EditableNumericSpec): NumericSpecLike {
    const spec: NumericSpecLike = {
      unit: editable.unit.trim() || undefined,
      display_answer: editable.displayAnswer.trim() || undefined
    };
    if (editable.mode === 'range') {
      const pMin = parseNumericExpression(editable.min);
      const pMax = parseNumericExpression(editable.max);
      if (pMin.ok) spec.min = pMin.value;
      if (pMax.ok) spec.max = pMax.value;
    } else {
      const pVal = parseNumericExpression(editable.value);
      if (pVal.ok) spec.value = pVal.value;
      const pTol = parseNumericExpression(editable.tolerance);
      if (pTol.ok && pTol.value >= 0) {
        spec.tolerance = pTol.value;
        spec.tolerance_type = editable.toleranceType;
      }
    }
    return spec;
  }
</script>

<div class="builder-preview-card">
  <div class="preview-header-row">
    <span class="preview-type-badge">{studio.itemType.replace(/_/g, ' ')}</span>
    {#if studio.itemTitle}
      <div class="turn-title">{studio.itemTitle}</div>
    {/if}
  </div>

  <div class="item-prompt qst-prose">
    {@html renderMarkdownWithLatex(studio.itemPrompt || '(No prompt entered yet)')}
  </div>

  {#if studio.itemType === 'multiple_choice' || studio.itemType === 'true_false' || studio.itemType === 'multiple_answers'}
    <div class="preview-options">
      {#each studio.itemChoices as ch (ch.id)}
        <div class="preview-choice-card {ch.correct ? 'is-correct' : ''}">
          <div class="preview-choice-row">
            <span class="option-mark">{ch.correct ? 'CORRECT' : 'OPTION'}</span>
            <div class="option-text qst-inline-md">
              {@html renderMarkdownWithLatex(ch.text || '(Empty option)', true)}
            </div>
          </div>
          {#if ch.feedback}
            <div class="preview-feedback qst-prose">
              {@html renderMarkdownWithLatex(ch.feedback, true)}
            </div>
          {/if}
        </div>
      {/each}
    </div>
  {:else if studio.itemType === 'fill_in_the_blank'}
    <div class="preview-blanks-summary">
      <span class="field-label">Declared Blanks</span>
      {#each studio.itemBlanks as b}
        <div class="blank-preview-item">
          <span class="blank-token-pill">[{b.token}]</span>
          {#if b.type === 'dropdown'}
            <span class="blank-preview-detail qst-inline-md">
              Dropdown: <strong>{@html renderMarkdownWithLatex(b.correct || '(none)', true)}</strong>
              {#if b.options.some(o => o.trim())}
                (Options: {@html b.options.filter(o => o.trim()).map(o => renderMarkdownWithLatex(o, true)).join(', ')})
              {/if}
            </span>
          {:else if b.type === 'numeric'}
            {@const numExp = formatExpectedNumericSpec(previewNumericSpec(b.numeric))}
            <span class="blank-preview-detail qst-inline-md">
              Numeric:
              {#if numExp.primaryIsMarkdown}
                {@html renderMarkdownWithLatex(numExp.primary, true)}
              {:else}
                <strong>{numExp.primary}</strong>
              {/if}
              {#if numExp.unit}
                {@html renderMarkdownWithLatex(numExp.unit, true)}
              {/if}
              {#if numExp.toleranceNote}
                ({numExp.toleranceNote})
              {/if}
            </span>
          {:else if b.type === 'math'}
            {@const mathAnswers = b.math.answers.map(a => stripMathDelimiters(a)).filter(Boolean)}
            <span class="blank-preview-detail qst-inline-md">
              Math ({b.math.gradingMode}):
              {#if mathAnswers.length > 0}
                {@html mathAnswers.map(a => renderMarkdownWithLatex(`$${a}$`, true)).join(' or ')}
              {:else}
                <strong>(unset)</strong>
              {/if}
            </span>
          {:else}
            <span class="blank-preview-detail">Text Answers: <strong>{b.answers.filter(a => a.trim()).join(' | ')}</strong></span>
          {/if}
        </div>
      {/each}
    </div>
  {:else if studio.itemType === 'numerical'}
    {@const numExp = formatExpectedNumericSpec(previewNumericSpec(studio.itemNumeric))}
    <div class="preview-blanks-summary">
      <span class="field-label">Expected Numerical Answer</span>
      <div class="blank-preview-item qst-inline-md">
        {#if numExp.primaryIsMarkdown}
          {@html renderMarkdownWithLatex(numExp.primary, true)}
        {:else}
          <strong>{numExp.primary}</strong>
        {/if}
        {#if numExp.unit}
          <span>{@html renderMarkdownWithLatex(numExp.unit, true)}</span>
        {/if}
        {#if numExp.toleranceNote}
          <span>({numExp.toleranceNote})</span>
        {/if}
      </div>
    </div>
    {#if studio.itemSolution}
      <div class="preview-rubric-card">
        <span class="field-label">Worked Solution:</span>
        <div class="qst-prose">
          {@html renderMarkdownWithLatex(studio.itemSolution)}
        </div>
      </div>
    {/if}
  {:else if studio.itemType === 'math_expression'}
    {@const mathAnswers = studio.itemMath.answers.map(a => stripMathDelimiters(a)).filter(Boolean)}
    <div class="preview-blanks-summary">
      <span class="field-label">Expected Math Expression ({studio.itemMath.gradingMode === 'exact' ? 'Exact Form' : 'Equivalent'})</span>
      <div class="blank-preview-item qst-inline-md">
        {#if mathAnswers.length > 0}
          {@html mathAnswers.map(a => renderMarkdownWithLatex(`$${a}$`, true)).join(' &nbsp;or&nbsp; ')}
        {:else}
          <strong>(unset)</strong>
        {/if}
      </div>
    </div>
    {#if studio.itemSolution}
      <div class="preview-rubric-card">
        <span class="field-label">Worked Solution:</span>
        <div class="qst-prose">
          {@html renderMarkdownWithLatex(studio.itemSolution)}
        </div>
      </div>
    {/if}
  {:else if studio.itemType === 'matching'}
    <div class="preview-matching-table">
      <span class="field-label">Matching Pairs</span>
      {#each studio.itemPairs as p}
        <div class="matching-pair-preview">
          <span class="match-left qst-inline-md">{@html renderMarkdownWithLatex(p.prompt || '(prompt)', true)}</span>
          <span class="match-arrow">→</span>
          <span class="match-right qst-inline-md">{@html renderMarkdownWithLatex(p.target || '(target)', true)}</span>
        </div>
      {/each}
      {#if studio.itemDistractors.length > 0}
        <div class="distractors-preview">
          <span class="field-label">Distractors:</span>
          <span class="distractors-list qst-inline-md">{@html studio.itemDistractors.filter(d => d.trim()).map(d => renderMarkdownWithLatex(d, true)).join(', ')}</span>
        </div>
      {/if}
    </div>
  {:else if studio.itemType === 'ordering'}
    <div class="preview-ordering-card">
      {#if studio.itemTopLabel}
        <div class="ordering-label-bar">Top: {studio.itemTopLabel}</div>
      {/if}
      <div class="ordering-items-preview">
        {#each studio.itemOrderItems as it, idx}
          <div class="order-item-row">
            <span class="order-num">{idx + 1}.</span>
            <span class="qst-inline-md">{@html renderMarkdownWithLatex(it || '(empty item)', true)}</span>
          </div>
        {/each}
      </div>
      {#if studio.itemBottomLabel}
        <div class="ordering-label-bar">Bottom: {studio.itemBottomLabel}</div>
      {/if}
    </div>
  {:else if studio.itemType === 'essay'}
    {#if studio.itemSolution}
      <div class="preview-rubric-card">
        <span class="field-label">Reference Solution / Rubric:</span>
        <div class="qst-prose">
          {@html renderMarkdownWithLatex(studio.itemSolution)}
        </div>
      </div>
    {/if}
  {/if}
</div>

<style>
  .builder-preview-card {
    background: var(--bg-card);
    border: 1px solid var(--border-color);
    border-radius: 4px;
    padding: 10px;
    display: flex;
    flex-direction: column;
    gap: 8px;
  }
  .preview-header-row {
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .preview-type-badge {
    font-size: 9px;
    font-weight: 700;
    text-transform: uppercase;
    background: var(--bg-surface);
    border: 1px solid var(--border-color);
    border-radius: 2px;
    padding: 1px 5px;
    color: var(--text-muted);
  }
  .turn-title {
    font-size: 12px;
    font-weight: 600;
    color: var(--text-main);
  }
  .preview-options {
    display: flex;
    flex-direction: column;
    gap: 5px;
  }
  .preview-choice-card {
    background: var(--bg-surface);
    border: 1px solid var(--border-color);
    border-radius: 3px;
    padding: 6px 8px;
  }
  .preview-choice-card.is-correct {
    border-color: var(--accent-white);
  }
  .preview-choice-row {
    display: flex;
    align-items: center;
    gap: 6px;
  }
  .option-mark {
    font-size: 8px;
    font-weight: 700;
    letter-spacing: 0.5px;
    padding: 1px 4px;
    border-radius: 2px;
    background: var(--bg-card);
    color: var(--text-dim);
  }
  .preview-choice-card.is-correct .option-mark {
    background: var(--accent-white);
    color: var(--text-dark);
  }
  .preview-feedback {
    margin-top: 3px;
    font-size: 10px;
    color: var(--text-dim);
    padding-left: 14px;
  }
  .preview-blanks-summary, .preview-matching-table, .preview-ordering-card {
    background: var(--bg-surface);
    border: 1px solid var(--border-color);
    border-radius: 3px;
    padding: 8px;
    display: flex;
    flex-direction: column;
    gap: 5px;
  }
  .blank-preview-item {
    display: flex;
    align-items: center;
    gap: 6px;
    font-size: 11px;
  }
  .blank-token-pill {
    font-family: monospace;
    font-weight: 700;
    color: var(--text-main);
  }
  .matching-pair-preview {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 11px;
  }
  .match-left {
    font-weight: 600;
    color: var(--text-main);
  }
  .match-right {
    color: var(--text-muted);
  }
  .match-arrow {
    color: var(--text-dim);
    font-weight: 700;
  }
  .distractors-preview {
    margin-top: 4px;
    font-size: 10px;
    color: var(--text-dim);
  }
  .ordering-label-bar {
    font-size: 9px;
    font-weight: 700;
    text-transform: uppercase;
    color: var(--text-dim);
    padding: 2px 4px;
    background: var(--bg-card);
    border-radius: 2px;
  }
  .ordering-items-preview {
    display: flex;
    flex-direction: column;
    gap: 3px;
    padding: 2px 4px;
  }
  .order-item-row {
    display: flex;
    align-items: center;
    gap: 6px;
    font-size: 11px;
  }
  .order-num {
    font-size: 11px;
    color: var(--text-dim);
    font-weight: 600;
    width: 16px;
  }
  .preview-rubric-card {
    background: var(--bg-surface);
    border: 1px solid var(--border-color);
    border-radius: 3px;
    padding: 8px;
    font-size: 11px;
  }
</style>
