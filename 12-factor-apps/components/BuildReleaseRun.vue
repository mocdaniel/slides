<script setup lang="ts">
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'

// Click-driven walkthrough: build -> release -> run, with gates and rollback.
// Usage in slides.md:  <BuildReleaseRun />

type Node = { id: string; x: number; y: number; w: number; h: number; title: string; sub?: string; kind: 'ctrl' | 'comp' | 'gate'; step: number; small?: boolean }
type Edge = { id: string; d: string; step: number; dashed?: boolean; label?: { x: number; y: number; text: string; anchor?: string } }

const nodes: Node[] = [
  { id: 'code', x: 30, y: 20, w: 260, h: 90, title: 'Code', sub: 'Git-Commit', kind: 'comp', step: 0 },
  { id: 'build', x: 30, y: 200, w: 260, h: 130, title: 'Build', sub: 'CI-Pipeline', kind: 'ctrl', step: 0 },
  { id: 'artifact', x: 30, y: 410, w: 260, h: 110, title: 'Artefakt', sub: 'Image + Digest', kind: 'comp', step: 1 },
  { id: 'gate1', x: 335, y: 233, w: 160, h: 64, title: 'Gate', sub: 'Tests + Scans', kind: 'gate', step: 1, small: true },
  { id: 'config', x: 540, y: 20, w: 260, h: 90, title: 'Config', sub: 'pro Umgebung', kind: 'comp', step: 2 },
  { id: 'release', x: 540, y: 200, w: 260, h: 130, title: 'Release', sub: 'CD-Pipeline', kind: 'ctrl', step: 2 },
  { id: 'rel-out', x: 540, y: 410, w: 260, h: 110, title: 'Release v42', sub: 'unveränderlich', kind: 'comp', step: 2 },
  { id: 'gate2', x: 845, y: 233, w: 160, h: 64, title: 'Gate', sub: 'Freigabe', kind: 'gate', step: 3, small: true },
  { id: 'run', x: 1050, y: 200, w: 260, h: 130, title: 'Run', sub: 'Plattform', kind: 'ctrl', step: 3 },
  { id: 'run-out', x: 1050, y: 410, w: 260, h: 110, title: 'Prozesse', sub: 'web ×3, worker ×10', kind: 'comp', step: 3 },
]

const edges: Edge[] = [
  { id: 'code-build', d: 'M160 110 V198', step: 0 },
  { id: 'build-art', d: 'M160 330 V408', step: 1 },
  { id: 'build-gate', d: 'M290 265 H333', step: 1 },
  { id: 'gate-rel', d: 'M497 265 H538', step: 2 },
  { id: 'cfg-rel', d: 'M670 110 V198', step: 2 },
  { id: 'rel-out', d: 'M670 330 V408', step: 2 },
  { id: 'rel-gate', d: 'M800 265 H843', step: 3 },
  { id: 'gate-run', d: 'M1007 265 H1048', step: 3 },
  { id: 'run-out', d: 'M1180 330 V408', step: 3 },
  { id: 'rollback', d: 'M1050 465 H802', step: 4, dashed: true, label: { x: 926, y: 445, text: 'Rollback', anchor: 'middle' } },
]

const captions = [
  'Build: Aus einem Commit wird ein Artefakt, in der Regel ein Container-Image. Das passiert genau einmal.',
  'Das Artefakt ist versioniert und wird durch ein Gate geprüft: Tests, Vulnerability-Scan, Signatur.',
  'Release: Artefakt + Config der Zielumgebung. Das Release bekommt eine ID und ist danach unveränderlich.',
  'Run: Nach der Freigabe startet die Plattform die Prozesse des Releases. Zur Laufzeit wird nichts mehr verändert.',
  'Rollback heißt: ein früheres Release erneut starten. Es wird nichts neu gebaut.',
]
const LAST = captions.length - 1

const { $clicks } = useSlideContext()
const step = computed(() => Math.min(Math.max($clicks.value ?? 0, 0), LAST))

const visible = (s: number) => step.value >= s
const active = (n: Node) => step.value === n.step || (n.id === 'rel-out' && step.value === LAST)
const activeEdge = (e: Edge) => step.value === e.step
</script>

<template>
  <div class="diagram">
    <div v-click="LAST" class="absolute" />

    <svg viewBox="0 0 1340 540" role="img" aria-label="Build, Release, Run mit Gates und Rollback">
      <defs>
        <marker id="brr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="8" markerHeight="8" orient="auto-start-reverse">
          <path d="M0 1 L9 5 L0 9" fill="none" stroke="context-stroke" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" />
        </marker>
      </defs>

      <g v-for="e in edges" :key="e.id" class="edge" :class="{ on: visible(e.step), active: activeEdge(e), dashed: e.dashed }">
        <path :d="e.d" marker-end="url(#brr-arrow)" />
        <text v-if="e.label" :x="e.label.x" :y="e.label.y" :text-anchor="e.label.anchor ?? 'start'">{{ e.label.text }}</text>
      </g>

      <g v-for="n in nodes" :key="n.id" class="node" :class="[n.kind, { small: n.small, on: visible(n.step), active: active(n) }]">
        <rect :x="n.x" :y="n.y" :width="n.w" :height="n.h" rx="10" />
        <text class="title" :x="n.x + n.w / 2" :y="n.y + n.h / 2 - (n.small ? 4 : 2)" text-anchor="middle">{{ n.title }}</text>
        <text v-if="n.sub" class="sub" :x="n.x + n.w / 2" :y="n.y + n.h / 2 + (n.small ? 22 : 30)" text-anchor="middle">{{ n.sub }}</text>
      </g>
    </svg>

    <Transition name="cap" mode="out-in">
      <p :key="step" class="caption">
        <span class="num">{{ step + 1 }}/{{ captions.length }}</span>{{ captions[step] }}
      </p>
    </Transition>
  </div>
</template>

<style scoped>
.diagram {
  --brr-brand: #1efbd0;
  --brr-on-brand: #04312a;
  --brr-ctrl-fill: #e3fff9;
  --brr-ctrl-stroke: #0b9c80;
  --brr-ctrl-text: #05473b;
  --brr-comp-fill: #f1f4f4;
  --brr-comp-stroke: #6b7776;
  --brr-comp-text: #2f3a39;
  --brr-line: #8a9594;
  --brr-active: #0b9c80;
  --brr-text: #4a5654;
  width: 85%;
  @apply m-x-auto;
  margin-top: -16px;
}
.dark .diagram {
  --brr-ctrl-fill: #0c3b34;
  --brr-ctrl-stroke: #1efbd0;
  --brr-ctrl-text: #c9fff3;
  --brr-comp-fill: #26302f;
  --brr-comp-stroke: #9aa8a6;
  --brr-comp-text: #e8f0ef;
  --brr-line: #9aa8a6;
  --brr-active: #1efbd0;
  --brr-text: #c4cfcd;
}

svg { width: 100%; height: auto; max-height: 400px; display: block; }
text { font-family: inherit; fill: var(--brr-text); font-size: 26px; }

.node, .edge, .group { opacity: 0; transition: opacity 0.4s ease; }
.node.on, .edge.on, .group.on { opacity: 1; }

.group rect { fill: none; stroke: var(--brr-line); stroke-width: 1.5; stroke-dasharray: 8 6; opacity: 0.6; }

.node rect { stroke-width: 2.5; transition: stroke 0.3s, stroke-width 0.3s, filter 0.3s; }
.node.ctrl rect { fill: var(--brr-ctrl-fill); stroke: var(--brr-ctrl-stroke); }
.node.gate rect { fill: transparent; stroke: var(--brr-line); stroke-dasharray: 8 6; }
.node.gate text.title, .node.gate text.sub { fill: var(--brr-text); }
.node.small .title { font-size: 24px; }
.node.small .sub { font-size: 20px; }
.node.comp rect { fill: var(--brr-comp-fill); stroke: var(--brr-comp-stroke); }
.node .title { font-size: 30px; font-weight: 600; }
.node .sub { font-size: 24px; }
.node.ctrl text.title, .node.ctrl text.sub { fill: var(--brr-ctrl-text); }
.node.comp text.title, .node.comp text.sub { fill: var(--brr-comp-text); }
.node.active text { fill: var(--brr-on-brand) !important; }
.node.active rect { fill: var(--brr-brand); stroke: var(--brr-ctrl-stroke); stroke-width: 5; filter: drop-shadow(0 0 14px color-mix(in srgb, var(--brr-brand) 70%, transparent)); animation: brr-pulse 1.4s ease-in-out infinite; }

.edge path { fill: none; stroke: var(--brr-line); stroke-width: 3; transition: stroke 0.3s; }
.edge.dashed path { stroke-dasharray: 9 7; }
.edge.active path { stroke: var(--brr-active); stroke-width: 4; }
.edge.active text { fill: var(--brr-active); }

.caption { margin: 0.6rem 0 0; min-height: 3.2em; font-size: 1.05rem; line-height: 1.5; text-align: center; }
.caption .num {
  display: inline-block; margin-right: 0.7em; padding: 0 0.5em; border-radius: 999px;
  font-size: 0.8em; font-weight: 600; color: var(--brr-on-brand); background: var(--brr-brand);
}
.cap-enter-active, .cap-leave-active { transition: opacity 0.2s ease, transform 0.2s ease; }
.cap-enter-from { opacity: 0; transform: translateY(6px); }
.cap-leave-to { opacity: 0; }

@keyframes brr-pulse { 50% { stroke-width: 3.5; } }

@media (prefers-reduced-motion: reduce) {
  .node.active rect { animation: none; }
}
</style>
