<script setup lang="ts">
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'

// Click-driven walkthrough of how Flux delivers a Helm chart.
// Usage in slides.md:  <HelmFlow />

type Node = { id: string; x: number; y: number; w: number; h: number; title: string; sub: string; kind: 'ctrl' | 'comp'; step: number }
type Edge = { id: string; d: string; step: number; dashed?: boolean; label?: { x: number; y: number; text: string; anchor?: string } }

const nodes: Node[] = [
  { id: 'repo', x: 40, y: 40, w: 320, h: 110, title: 'Chart repository', sub: 'Helm or OCI', kind: 'comp', step: 0 },
  { id: 'source', x: 40, y: 290, w: 320, h: 110, title: 'source-controller', sub: 'HelmRepository', kind: 'ctrl', step: 1 },
  { id: 'chart', x: 420, y: 290, w: 240, h: 110, title: 'HelmChart', sub: 'packaged chart', kind: 'comp', step: 2 },
  { id: 'hr', x: 720, y: 460, w: 380, h: 90, title: 'HelmRelease', sub: 'chart, version, values', kind: 'comp', step: 3 },
  { id: 'helm', x: 720, y: 290, w: 380, h: 110, title: 'helm-controller', sub: 'install / upgrade', kind: 'ctrl', step: 4 },
  { id: 'rel', x: 1180, y: 290, w: 240, h: 110, title: 'Helm release', sub: 'in the cluster', kind: 'comp', step: 5 },
]

const edges: Edge[] = [
  { id: 'fetch', d: 'M190 290 V154', step: 1, label: { x: 210, y: 230, text: 'pulls chart index' } },
  { id: 's-c', d: 'M360 345 H418', step: 2 },
  { id: 'c-h', d: 'M660 345 H718', step: 4 },
  { id: 'hr-h', d: 'M910 458 V402', step: 4 },
  { id: 'h-r', d: 'M1100 345 H1178', step: 5 },
  { id: 'loop', d: 'M1300 400 V430 H1000 V402', step: 6, dashed: true, label: { x: 1290, y: 422, text: 'drift & remediation', anchor: 'end' } },
]

const captions = [
  'The chart lives outside the cluster, in a Helm or OCI repository.',
  'source-controller, through a HelmRepository, pulls the chart index from it.',
  'For the chart version you asked for, it provides a HelmChart artifact.',
  'You declare a HelmRelease in Git: which chart, which version, which values.',
  'helm-controller combines the chart artifact with your values.',
  'It runs a real helm install or upgrade. The release is ordinary Helm state, so your Helm habits still apply.',
  'And it keeps watching: failed upgrades are retried or rolled back, drift is reported or corrected.',
]
const LAST = captions.length - 1

const { $clicks } = useSlideContext()
const step = computed(() => Math.min(Math.max($clicks.value ?? 0, 0), LAST))

const visible = (s: number) => step.value >= s
const active = (n: Node) => step.value === n.step || (n.id === 'repo' && step.value === 1)
const activeEdge = (e: Edge) => step.value === e.step
</script>

<template>
  <div class="reconcile">
    <div v-click="LAST" class="absolute" />

    <svg viewBox="0 0 1450 600" role="img" aria-label="How Flux delivers a Helm chart">
      <defs>
        <marker id="hf-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="8" markerHeight="8" orient="auto-start-reverse">
          <path d="M0 1 L9 5 L0 9" fill="none" stroke="context-stroke" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" />
        </marker>
      </defs>

      <g class="group on">
        <rect x="20" y="230" width="1410" height="350" rx="14" />
        <text x="1410" y="265" text-anchor="end">Kubernetes cluster</text>
      </g>

      <g v-for="e in edges" :key="e.id" class="edge" :class="{ on: visible(e.step), active: activeEdge(e), dashed: e.dashed }">
        <path :d="e.d" marker-end="url(#hf-arrow)" />
        <text v-if="e.label" :x="e.label.x" :y="e.label.y" :text-anchor="e.label.anchor ?? 'start'">{{ e.label.text }}</text>
      </g>

      <g v-for="n in nodes" :key="n.id" class="node" :class="[n.kind, { on: visible(n.step), active: active(n) }]">
        <rect :x="n.x" :y="n.y" :width="n.w" :height="n.h" rx="10" />
        <text class="title" :x="n.x + n.w / 2" :y="n.y + n.h / 2 - 2" text-anchor="middle">{{ n.title }}</text>
        <text class="sub" :x="n.x + n.w / 2" :y="n.y + n.h / 2 + 30" text-anchor="middle">{{ n.sub }}</text>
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
.reconcile {
  --rc-brand: #1efbd0;
  --rc-on-brand: #04312a;
  --rc-ctrl-fill: #e3fff9;
  --rc-ctrl-stroke: #0b9c80;
  --rc-ctrl-text: #05473b;
  --rc-comp-fill: #f1f4f4;
  --rc-comp-stroke: #6b7776;
  --rc-comp-text: #2f3a39;
  --rc-line: #8a9594;
  --rc-active: #0b9c80;
  --rc-text: #4a5654;
  width: 85%;
  @apply m-x-auto;
  margin-top: -16px;
}
.dark .reconcile {
  --rc-ctrl-fill: #0c3b34;
  --rc-ctrl-stroke: #1efbd0;
  --rc-ctrl-text: #c9fff3;
  --rc-comp-fill: #26302f;
  --rc-comp-stroke: #9aa8a6;
  --rc-comp-text: #e8f0ef;
  --rc-line: #9aa8a6;
  --rc-active: #1efbd0;
  --rc-text: #c4cfcd;
}

svg { width: 100%; height: auto; max-height: 360px; display: block; }
text { font-family: inherit; fill: var(--rc-text); font-size: 26px; }

.node, .edge, .group { opacity: 0; transition: opacity 0.4s ease; }
.node.on, .edge.on, .group.on { opacity: 1; }

.group rect { fill: none; stroke: var(--rc-line); stroke-width: 1.5; stroke-dasharray: 8 6; opacity: 0.6; }

.node rect { stroke-width: 2.5; transition: stroke 0.3s, stroke-width 0.3s, filter 0.3s; }
.node.ctrl rect { fill: var(--rc-ctrl-fill); stroke: var(--rc-ctrl-stroke); }
.node.comp rect { fill: var(--rc-comp-fill); stroke: var(--rc-comp-stroke); }
.node .title { font-size: 30px; font-weight: 600; }
.node .sub { font-size: 24px; }
.node.ctrl text.title, .node.ctrl text.sub { fill: var(--rc-ctrl-text); }
.node.comp text.title, .node.comp text.sub { fill: var(--rc-comp-text); }
.node.active text { fill: var(--rc-on-brand) !important; }
.node.active rect { fill: var(--rc-brand); stroke: var(--rc-ctrl-stroke); stroke-width: 5; filter: drop-shadow(0 0 14px color-mix(in srgb, var(--rc-brand) 70%, transparent)); animation: rc-pulse 1.4s ease-in-out infinite; }

.edge path { fill: none; stroke: var(--rc-line); stroke-width: 3; transition: stroke 0.3s; }
.edge.dashed path { stroke-dasharray: 9 7; }
.edge.active path { stroke: var(--rc-active); stroke-width: 4; stroke-dasharray: 14 10; animation: rc-flow 0.8s linear infinite; }
.edge.active text { fill: var(--rc-active); }

.caption { margin: 0.6rem 0 0; min-height: 3.2em; font-size: 1.05rem; line-height: 1.5; text-align: center; }
.caption .num {
  display: inline-block; margin-right: 0.7em; padding: 0 0.5em; border-radius: 999px;
  font-size: 0.8em; font-weight: 600; color: var(--rc-on-brand); background: var(--rc-brand);
}
.cap-enter-active, .cap-leave-active { transition: opacity 0.2s ease, transform 0.2s ease; }
.cap-enter-from { opacity: 0; transform: translateY(6px); }
.cap-leave-to { opacity: 0; }

@keyframes rc-flow { to { stroke-dashoffset: -24; } }
@keyframes rc-pulse { 50% { stroke-width: 3.5; } }

@media (prefers-reduced-motion: reduce) {
  .edge.active path, .node.active rect { animation: none; }
}
</style>
