<script setup lang="ts">
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'

// Click-driven, field-by-field walkthrough of how an apply is merged.
// Usage in slides.md:  <MergeTable mode="three-way" />  or  <MergeTable mode="ssa" />
// Step 0 shows the inputs; every further click resolves one field.

const props = defineProps<{ mode: 'three-way' | 'ssa' }>()

type Tag = 'manifest' | 'delete' | 'keep' | 'force'
type Row = { field: string; cells: string[]; result: string; tag: Tag; why: string }

const tagLabel: Record<Tag, string> = { manifest: 'from manifest', delete: 'deleted', keep: 'kept', force: 'ownership taken' }

const config = {
  'three-way': {
    heads: ['Field', 'Last applied', 'Intended', 'Live'],
    rows: [
      { field: 'spec.replicas', cells: ['2', '3', '5'], result: '3', tag: 'manifest', why: 'In your manifest: it wins, the live value 5 is overwritten.' },
      { field: 'image', cells: ['podinfo:6.13', 'podinfo:6.14', 'podinfo:6.13'], result: 'podinfo:6.14', tag: 'manifest', why: 'Changed in your manifest: updated.' },
      { field: 'labels.tier', cells: ['–', 'web', '–'], result: 'web', tag: 'manifest', why: 'New in your manifest: added.' },
      { field: 'env.DEBUG', cells: ['true', '–', 'true'], result: '–', tag: 'delete', why: 'In last-applied, gone from your manifest: you removed it, so it is deleted.' },
      { field: 'annotations.injected', cells: ['–', '–', 'true'], result: 'true', tag: 'keep', why: 'Only in the live object (e.g. a webhook): not yours, left alone.' },
    ],
  },
  ssa: {
    heads: ['Field', 'Live (owner)', 'Intended'],
    rows: [
      { field: 'spec.replicas', cells: ['5 (hpa)', '3'], result: '3', tag: 'force', why: 'Conflict with another manager: Flux forces the value and takes ownership.' },
      { field: 'image', cells: ['podinfo:6.13 (flux)', 'podinfo:6.14'], result: 'podinfo:6.14', tag: 'manifest', why: 'Flux owns it and sends a new value: updated.' },
      { field: 'labels.tier', cells: ['–', 'web'], result: 'web', tag: 'manifest', why: 'New field in the intent: added, owned by Flux.' },
      { field: 'env.DEBUG', cells: ['true (flux)', '–'], result: '–', tag: 'delete', why: 'Flux owned it and no longer sends it: deleted. The server knows, no annotation needed.' },
      { field: 'annotations.injected', cells: ['true (webhook)', '–'], result: 'true', tag: 'keep', why: 'Owned by someone else and never part of the intent: left alone.' },
    ],
  },
} as const

const cfg = computed(() => config[props.mode])
const rows = computed(() => cfg.value.rows as unknown as Row[])
const LAST = rows.value.length

const { $clicks } = useSlideContext()
const step = computed(() => Math.min(Math.max($clicks.value ?? 0, 0), LAST))
</script>

<template>
  <div class="merge">
    <div v-click="LAST" class="absolute" />
    <table>
      <thead>
        <tr>
          <th v-for="h in cfg.heads" :key="h">{{ h }}</th>
          <th class="res">Result</th>
          <th class="why">Why</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(r, i) in rows" :key="r.field" :class="{ now: step === i + 1, done: step > i + 1 }">
          <td class="field">{{ r.field }}</td>
          <td v-for="(c, j) in r.cells" :key="j" class="cell">{{ c }}</td>
          <td class="res" :class="{ on: step >= i + 1 }">
            <span class="val">{{ r.result }}</span>
            <span class="tag" :class="r.tag">{{ tagLabel[r.tag] }}</span>
          </td>
          <td class="why" :class="{ on: step >= i + 1 }">{{ r.why }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<style scoped>
.merge {
  --m-brand: #1efbd0;
  --m-on-brand: #04312a;
  --m-line: #c6cfce;
  --m-text: #2f3a39;
  --m-dim: #6b7776;
  --m-now: #e3fff9;
  --m-del: #ffe1e1;
  --m-del-text: #8a1c1c;
  --m-keep: #e8ecec;
  --m-force: #fff0cf;
  --m-force-text: #7a4a00;
  width: 100%;
  margin-top: 0.5rem;
}
.dark .merge {
  --m-line: #3b4746;
  --m-text: #e8f0ef;
  --m-dim: #9aa8a6;
  --m-now: #0c3b34;
  --m-del: #4a1f1f;
  --m-del-text: #ffc9c9;
  --m-keep: #2b3534;
  --m-force: #4a3710;
  --m-force-text: #ffe0a3;
}
table { width: 100%; border-collapse: collapse; font-size: 0.82rem; }
th, td { padding: 0.5rem 0.6rem; border-bottom: 1px solid var(--m-line); text-align: left; color: var(--m-text); }
th { font-weight: 600; font-size: 0.8rem; color: var(--m-dim); }
.field { font-family: monospace; font-weight: 600; white-space: nowrap; }
.cell { font-family: monospace; color: var(--m-dim); }
.res, .why { opacity: 0; transition: opacity 0.35s ease; }
th.res, th.why { opacity: 1; }
.res.on, .why.on { opacity: 1; }
.val { font-family: monospace; font-weight: 700; margin-right: 0.5em; }
.why { font-size: 0.78rem; }
tr { transition: background 0.3s; }
tr.now { background: var(--m-now); }
tr.now .cell, tr.now .field { color: var(--m-text); }
.tag { display: inline-block; padding: 0 0.55em; border-radius: 999px; font-size: 0.72rem; font-weight: 600; white-space: nowrap; }
.tag.manifest { background: var(--m-brand); color: var(--m-on-brand); }
.tag.delete { background: var(--m-del); color: var(--m-del-text); }
.tag.keep { background: var(--m-keep); color: var(--m-text); }
.tag.force { background: var(--m-force); color: var(--m-force-text); }
</style>
