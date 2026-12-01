<script setup lang="ts">
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'

// Click-driven overview: one codebase, many deployments.
// Usage in slides.md:  <DeploymentsFlow />

type Node = { id: string; x: number; y: number; w: number; h: number; title: string; sub: string; sub2?: string; kind: 'ctrl' | 'comp'; step: number }
type Edge = { id: string; d: string; step: number; dashed?: boolean; label?: { x: number; y: number; text: string; anchor?: string } }

const nodes: Node[] = [
  { id: 'repo', x: 30, y: 195, w: 360, h: 140, title: 'Git-Repository', sub: 'acme/orders-service', sub2: 'eine Codebase', kind: 'comp', step: 0 },
  { id: 'dev', x: 760, y: 20, w: 410, h: 150, title: 'dev', sub: 'Version v1.4.0-rc.2', sub2: 'Config: dev-DB, 1 Replica', kind: 'ctrl', step: 1 },
  { id: 'staging', x: 760, y: 195, w: 410, h: 150, title: 'staging', sub: 'Version v1.4.0-rc.2', sub2: 'Config: staging-DB, 2 Replicas', kind: 'ctrl', step: 2 },
  { id: 'prod', x: 760, y: 370, w: 410, h: 150, title: 'prod', sub: 'Version v1.3.7', sub2: 'Config: prod-DB, 6 Replicas', kind: 'ctrl', step: 3 },
]

const edges: Edge[] = [
  { id: 'e-dev', d: 'M390 265 H575 V95 H758', step: 1, label: { x: 600, y: 80, text: '' } },
  { id: 'e-staging', d: 'M390 265 H758', step: 2, label: { x: 600, y: 250, text: '' } },
  { id: 'e-prod', d: 'M390 265 H575 V445 H758', step: 3, label: { x: 600, y: 430, text: '' } },
]

const captions = [
  'Eine Codebase: ein Repository pro Service, in dem der Code liegt.',
  'Deployment 1: dev läuft mit dem neuesten Stand, mit eigener Config.',
  'Deployment 2: staging bekommt denselben Stand, mit anderer Config.',
  'Deployment 3: prod hinkt bewusst hinterher und läuft mit einer älteren, getesteten Version.',
  'Alle Deployments kommen aus derselben Codebase. Sie unterscheiden sich in Version und Config.',
]
const LAST = captions.length - 1

const { $clicks } = useSlideContext()
const step = computed(() => Math.min(Math.max($clicks.value ?? 0, 0), LAST))

const visible = (s: number) => step.value >= s
const active = (n: Node) => step.value === n.step || (n.id === 'repo' && step.value === LAST)
const activeEdge = (e: Edge) => step.value === e.step
</script>

<template>
  <div class="diagram">
    <div v-click="LAST" class="absolute" />

    <svg viewBox="0 0 1200 540" role="img" aria-label="Eine Codebase, viele Deployments">
      <defs>
        <marker id="df-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="8" markerHeight="8" orient="auto-start-reverse">
          <path d="M0 1 L9 5 L0 9" fill="none" stroke="context-stroke" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" />
        </marker>
      </defs>

      <g v-for="e in edges" :key="e.id" class="edge" :class="{ on: visible(e.step), active: activeEdge(e), dashed: e.dashed }">
        <path :d="e.d" marker-end="url(#df-arrow)" />
        <text v-if="e.label" :x="e.label.x" :y="e.label.y" :text-anchor="e.label.anchor ?? 'start'">{{ e.label.text }}</text>
      </g>

      <g v-for="n in nodes" :key="n.id" class="node" :class="[n.kind, { on: visible(n.step), active: active(n) }]">
        <rect :x="n.x" :y="n.y" :width="n.w" :height="n.h" rx="10" />
        <text class="title" :x="n.x + n.w / 2" :y="n.y + 52" text-anchor="middle">{{ n.title }}</text>
        <text class="sub" :x="n.x + n.w / 2" :y="n.y + 92" text-anchor="middle">{{ n.sub }}</text>
        <text v-if="n.sub2" class="sub" :x="n.x + n.w / 2" :y="n.y + 124" text-anchor="middle">{{ n.sub2 }}</text>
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
  --df-brand: #1efbd0;
  --df-on-brand: #04312a;
  --df-ctrl-fill: #e3fff9;
  --df-ctrl-stroke: #0b9c80;
  --df-ctrl-text: #05473b;
  --df-comp-fill: #f1f4f4;
  --df-comp-stroke: #6b7776;
  --df-comp-text: #2f3a39;
  --df-line: #8a9594;
  --df-active: #0b9c80;
  --df-text: #4a5654;
  width: 85%;
  @apply m-x-auto;
  margin-top: -16px;
}
.dark .diagram {
  --df-ctrl-fill: #0c3b34;
  --df-ctrl-stroke: #1efbd0;
  --df-ctrl-text: #c9fff3;
  --df-comp-fill: #26302f;
  --df-comp-stroke: #9aa8a6;
  --df-comp-text: #e8f0ef;
  --df-line: #9aa8a6;
  --df-active: #1efbd0;
  --df-text: #c4cfcd;
}

svg { width: 100%; height: auto; max-height: 400px; display: block; }
text { font-family: inherit; fill: var(--df-text); font-size: 26px; }

.node, .edge, .group { opacity: 0; transition: opacity 0.4s ease; }
.node.on, .edge.on, .group.on { opacity: 1; }

.group rect { fill: none; stroke: var(--df-line); stroke-width: 1.5; stroke-dasharray: 8 6; opacity: 0.6; }

.node rect { stroke-width: 2.5; transition: stroke 0.3s, stroke-width 0.3s, filter 0.3s; }
.node.ctrl rect { fill: var(--df-ctrl-fill); stroke: var(--df-ctrl-stroke); }
.node.comp rect { fill: var(--df-comp-fill); stroke: var(--df-comp-stroke); }
.node .title { font-size: 30px; font-weight: 600; }
.node .sub { font-size: 24px; }
.node.ctrl text.title, .node.ctrl text.sub { fill: var(--df-ctrl-text); }
.node.comp text.title, .node.comp text.sub { fill: var(--df-comp-text); }
.node.active text { fill: var(--df-on-brand) !important; }
.node.active rect { fill: var(--df-brand); stroke: var(--df-ctrl-stroke); stroke-width: 5; filter: drop-shadow(0 0 14px color-mix(in srgb, var(--df-brand) 70%, transparent)); animation: df-pulse 1.4s ease-in-out infinite; }

.edge path { fill: none; stroke: var(--df-line); stroke-width: 3; transition: stroke 0.3s; }
.edge.dashed path { stroke-dasharray: 9 7; }
.edge.active path { stroke: var(--df-active); stroke-width: 4; }
.edge.active text { fill: var(--df-active); }

.caption { margin: 0.6rem 0 0; min-height: 3.2em; font-size: 1.05rem; line-height: 1.5; text-align: center; }
.caption .num {
  display: inline-block; margin-right: 0.7em; padding: 0 0.5em; border-radius: 999px;
  font-size: 0.8em; font-weight: 600; color: var(--df-on-brand); background: var(--df-brand);
}
.cap-enter-active, .cap-leave-active { transition: opacity 0.2s ease, transform 0.2s ease; }
.cap-enter-from { opacity: 0; transform: translateY(6px); }
.cap-leave-to { opacity: 0; }

@keyframes df-pulse { 50% { stroke-width: 3.5; } }

@media (prefers-reduced-motion: reduce) {
  .node.active rect { animation: none; }
}
</style>
