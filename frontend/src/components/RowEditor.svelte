<script lang="ts">
  import type { TreeNode } from "../lib/hierarchy";
  import {
    parseTarget,
    validateName,
    validateSecurity,
    validateSymbol,
    validateTarget,
  } from "../lib/categoryValidation";
  import { evenSplit, securitiesOf, withShare } from "../lib/categories";
  import { useManager, type Patch } from "./managerContext";

  let { node }: { node: TreeNode } = $props();

  const manager = useManager();
  const uid = $props.id();

  // Drafts start from the node as it was when editing began; the editor is remounted per edit.
  // svelte-ignore state_referenced_locally
  const original = node;
  let name = $state(original.name);
  let symbol = $state(original.buySymbol ?? "");
  let target = $state<number | null>(original.target);

  // Securities are edited on leaves only. Each draft row remembers the symbol's other categories
  // (to preview them) and its stored weight (so an untouched share is sent back exactly).
  interface SecurityRow {
    symbol: string;
    others: Record<string, number>;
    share: number | null;
    stored: number | null;
    excluded: boolean;
    /** A hand-edited mapping of an excluded symbol: it has no effect but holds the category. */
    ignored: boolean;
  }
  const isLeaf = original.children.length === 0;
  const round2 = (n: number) => +n.toFixed(2);
  const ignoredHere = securitiesOf(manager.config, original.name, "ignored_assignments");
  // Ignored mappings are sent back unchanged (which keeps them) unless the user removes them.
  const originalSecurities = { ...securitiesOf(manager.config, original.name), ...ignoredHere };
  const othersOf = (symbol: string, ignored = false) =>
    Object.fromEntries(
      Object.entries(
        (ignored ? manager.config.ignored_assignments : manager.config.assignments)[symbol] ?? {},
      ).filter(([category]) => category !== original.name),
    );
  function storedRow(symbol: string): SecurityRow {
    const ignored = Object.hasOwn(ignoredHere, symbol);
    const weight = originalSecurities[symbol];
    const others = othersOf(symbol, ignored);
    const full = Object.keys(others).length === 0;
    return {
      symbol,
      others,
      share: full ? 100 : round2(weight * 100),
      stored: weight,
      excluded: false,
      ignored,
    };
  }
  let rows = $state<SecurityRow[]>(Object.keys(originalSecurities).sort().map(storedRow));
  let newSymbol = $state("");
  let addError = $state<string | null>(null);
  const known = $derived(
    [...Object.keys(manager.config.assignments), ...manager.config.exclusions]
      .filter((s) => !rows.some((r) => r.symbol === s))
      .sort(),
  );

  const percent = (weight: number) => `${round2(weight * 100)}%`;

  function preview(row: SecurityRow): string {
    const share = row.share;
    if (share === null || !Number.isFinite(share) || share <= 0 || share > 100) return "";
    const rest = Object.entries(withShare(row.others, original.name, share / 100)).filter(
      ([category]) => category !== original.name,
    );
    if (rest.length === 0) return `Removes from ${Object.keys(row.others).join(", ")}`;
    return `Rest: ${rest.map(([category, w]) => `${category} ${percent(w)}`).join(" · ")}`;
  }

  function addSecurity() {
    const symbol = newSymbol.trim().toUpperCase();
    const invalid =
      validateSecurity(symbol) ??
      (rows.some((r) => r.symbol === symbol) ? `${symbol} is already in this category.` : null);
    if (invalid) {
      addError = invalid;
      return;
    }
    const others = othersOf(symbol);
    const share = evenSplit([...Object.keys(others), original.name])[original.name];
    // Re-adding a removed ignored mapping restores it as it was (still excluded).
    const row = Object.hasOwn(ignoredHere, symbol)
      ? storedRow(symbol)
      : {
          symbol,
          others,
          share,
          stored: null,
          excluded: manager.config.exclusions.includes(symbol),
          ignored: false,
        };
    rows = [...rows, row].sort((a, b) => a.symbol.localeCompare(b.symbol));
    newSymbol = "";
    addError = null;
  }

  function removeSecurity(symbol: string) {
    rows = rows.filter((r) => r.symbol !== symbol);
  }

  function onAddKey(event: KeyboardEvent) {
    if (event.key !== "Enter") return;
    event.preventDefault();
    addSecurity();
  }

  /** The securities patch, or an error message for the first bad share. */
  function draftSecurities(): { securities: Record<string, number> } | { error: string } {
    const securities: Record<string, number> = {};
    for (const row of rows) {
      if (row.ignored) {
        securities[row.symbol] = row.stored!;
        continue;
      }
      const hasOthers = Object.keys(row.others).length > 0;
      const share = hasOthers ? row.share : 100;
      if (share === null || !Number.isFinite(share) || share <= 0 || share > 100) {
        return { error: `Share of ${row.symbol} must be greater than 0 and at most 100.` };
      }
      const unchanged = row.stored !== null && round2(row.stored * 100) === share;
      securities[row.symbol] = unchanged ? row.stored! : share / 100;
    }
    return { securities };
  }

  function securitiesChanged(next: Record<string, number>): boolean {
    const keys = Object.keys(next);
    return (
      keys.length !== Object.keys(originalSecurities).length ||
      keys.some(
        (k) =>
          !Object.hasOwn(originalSecurities, k) || Math.abs(next[k] - originalSecurities[k]) > 1e-9,
      )
    );
  }

  function submit(event: SubmitEvent) {
    event.preventDefault();
    const next = {
      name: name.trim(),
      buy_symbol: symbol.trim().toUpperCase(),
      target: parseTarget(target),
    };
    const invalid =
      validateName(next.name) ?? validateSymbol(next.buy_symbol) ?? validateTarget(next.target);
    if (invalid) return manager.fail(original.name, invalid);

    let securities: Record<string, number> | null = null;
    if (isLeaf) {
      const draft = draftSecurities();
      if ("error" in draft) return manager.fail(original.name, draft.error);
      if (securitiesChanged(draft.securities)) securities = draft.securities;
    }

    const patch: Patch = {};
    if (next.name !== original.name) patch.name = next.name;
    if (next.buy_symbol !== (original.buySymbol ?? "")) patch.buy_symbol = next.buy_symbol || null;
    if (next.target !== original.target) patch.target = next.target;
    if (securities) patch.securities = securities;
    if (Object.keys(patch).length === 0) return manager.cancelEdit();
    return manager.save(original.name, patch);
  }
</script>

<!-- novalidate: the validators give one consistent inline message instead of native bubbles. -->
<form class="edit" novalidate onsubmit={submit}>
  <span class="field wide">
    <span class="caption" aria-hidden="true">Name</span>
    <input aria-label="Name for {original.name}" bind:value={name} disabled={manager.busy} />
  </span>
  <span class="field">
    <span class="caption" aria-hidden="true">Buy symbol</span>
    <input
      aria-label="Buy symbol for {original.name}"
      aria-describedby="{uid}-symbol-hint"
      placeholder="Optional"
      bind:value={symbol}
      disabled={manager.busy}
    />
  </span>
  <span class="field">
    <span class="caption" aria-hidden="true">Default % of parent</span>
    <input
      aria-label="Default target for {original.name}"
      type="number"
      min="0"
      max="100"
      step="any"
      bind:value={target}
      disabled={manager.busy}
    />
  </span>
  <span class="buttons">
    <button type="submit" class="btn-primary" disabled={manager.busy}>Save</button>
    <button
      type="button"
      class="btn-secondary"
      disabled={manager.busy}
      onclick={manager.cancelEdit}
    >
      Cancel
    </button>
  </span>
  <span id="{uid}-symbol-hint" class="symbol-hint">Used when this category holds securities.</span>
  {#if isLeaf}
    <div class="securities" role="group" aria-label="Securities in {original.name}">
      <span class="caption">Securities</span>
      {#if rows.length === 0}
        <p class="empty">No securities assigned.</p>
      {:else}
        <ul class="sec-list">
          {#each rows as row (row.symbol)}
            <li class="sec-row">
              <span class="sym">{row.symbol}</span>
              {#if row.ignored}
                <span class="share">{percent(row.stored ?? 1)}</span>
                <span class="rest">Excluded</span>
              {:else if Object.keys(row.others).length > 0}
                <span class="share">
                  <input
                    class="share-input"
                    type="number"
                    min="0"
                    max="100"
                    step="0.01"
                    aria-label="Share of {row.symbol} in {original.name}"
                    bind:value={row.share}
                    disabled={manager.busy}
                  />
                  <span aria-hidden="true">%</span>
                </span>
                <span class="rest" aria-live="polite">{preview(row)}</span>
              {:else}
                <span class="share">100%</span>
                <span class="rest"></span>
              {/if}
              <button
                type="button"
                class="btn-ghost"
                aria-label="Remove {row.symbol} from {original.name}"
                disabled={manager.busy}
                onclick={() => removeSecurity(row.symbol)}
              >
                Remove
              </button>
              {#if row.excluded}
                <span class="note">Currently excluded; saving includes it.</span>
              {:else if row.ignored}
                <span class="note">
                  Excluded from allocation, so this mapping has no effect. Remove it to empty the
                  category.
                </span>
              {/if}
            </li>
          {/each}
        </ul>
      {/if}
      <div class="add">
        <input
          aria-label="New security for {original.name}"
          aria-describedby={addError ? `${uid}-add-error` : undefined}
          aria-invalid={addError ? "true" : undefined}
          placeholder="Symbol, e.g. VTI"
          list="{uid}-known"
          autocomplete="off"
          bind:value={newSymbol}
          onkeydown={onAddKey}
          disabled={manager.busy}
        />
        <datalist id="{uid}-known">
          {#each known as s (s)}
            <option value={s}></option>
          {/each}
        </datalist>
        <button
          type="button"
          class="btn-secondary"
          aria-label="Add security to {original.name}"
          disabled={manager.busy}
          onclick={addSecurity}
        >
          Add
        </button>
      </div>
      {#if addError}
        <p id="{uid}-add-error" class="error-msg" role="alert">{addError}</p>
      {/if}
    </div>
  {/if}
</form>

<style>
  .edit {
    display: grid;
    grid-template-columns: minmax(10rem, 2fr) minmax(6rem, 1fr) minmax(7rem, 1fr) auto;
    gap: 0.4rem 0.75rem;
    align-items: end;
    margin: 0.25rem 0 0.6rem;
    padding: 0.85rem 1rem;
    border: 1px solid var(--border);
    border-radius: 12px;
    background: var(--surface-muted);
  }
  .field {
    display: flex;
    flex-direction: column;
    gap: 0.3rem;
    min-width: 0;
  }
  .caption {
    font-size: 0.75rem;
    font-weight: 600;
    color: var(--text-2);
  }
  input {
    width: 100%;
  }
  .buttons {
    display: flex;
    gap: 0.5rem;
  }
  .symbol-hint {
    grid-column: 1 / -1;
    font-size: 0.75rem;
    color: var(--text-3);
  }
  .securities {
    grid-column: 1 / -1;
    display: flex;
    flex-direction: column;
    gap: 0.4rem;
    align-items: stretch;
  }
  .sec-list {
    list-style: none;
    margin: 0;
    padding: 0;
    display: flex;
    flex-direction: column;
    gap: 0.35rem;
  }
  .sec-row {
    display: grid;
    grid-template-columns: 6rem 7rem minmax(0, 1fr) auto;
    gap: 0.25rem 0.75rem;
    align-items: center;
  }
  .sym {
    font-weight: 600;
  }
  .share {
    display: flex;
    align-items: center;
    gap: 0.3rem;
  }
  .share-input {
    width: 5.5rem;
  }
  .rest,
  .note,
  .empty {
    font-size: 0.8rem;
    color: var(--text-2);
    margin: 0;
  }
  .note {
    grid-column: 1 / -1;
    color: var(--text-3);
  }
  .add {
    display: flex;
    gap: 0.5rem;
    max-width: 24rem;
  }
  .error-msg {
    margin: 0;
  }
  @media (max-width: 640px) {
    .edit {
      grid-template-columns: minmax(0, 1fr);
    }
    .sec-row {
      grid-template-columns: minmax(0, 1fr) auto;
    }
    .rest {
      grid-column: 1 / -1;
      order: 1;
    }
  }
</style>
