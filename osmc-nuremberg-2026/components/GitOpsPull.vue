<script setup lang="ts">
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'

// Click-driven walkthrough of GitOps pull-based delivery with Flux.
// Usage in slides.md:  <GitOpsPull />

type Node = { id: string; x: number; y: number; w: number; h: number; title: string; sub: string; kind: 'ctrl' | 'comp'; step: number }
type Edge = { id: string; d: string; step: number; dashed?: boolean; label?: { x: number; y: number; text: string; anchor?: string } }

const nodes: Node[] = [
  { id: 'dev', x: 40, y: 40, w: 260, h: 110, title: 'Developer', sub: 'Edits manifests', kind: 'comp', step: 1 },
  { id: 'git', x: 520, y: 40, w: 300, h: 110, title: 'Git server', sub: 'Desired state', kind: 'comp', step: 0 },
  { id: 'source', x: 40, y: 330, w: 320, h: 110, title: 'source-controller', sub: 'Fetches', kind: 'ctrl', step: 2 },
  { id: 'artifact', x: 420, y: 330, w: 240, h: 110, title: 'Artifact', sub: 'Revision as tarball', kind: 'comp', step: 3 },
  { id: 'kust', x: 720, y: 330, w: 380, h: 110, title: 'kustomize-controller', sub: 'Builds & applies', kind: 'ctrl', step: 4 },
  { id: 'api', x: 720, y: 500, w: 380, h: 90, title: 'Kubernetes API', sub: 'Actual state', kind: 'comp', step: 0 },
]

const edges: Edge[] = [
  { id: 'push', d: 'M300 95 H518', step: 1, label: { x: 335, y: 80, text: 'git push' } },
  { id: 'fetch', d: 'M200 330 V230 H600 V154', step: 2, label: { x: 230, y: 215, text: 'pulls, every interval' } },
  { id: 's-a', d: 'M360 385 H418', step: 3 },
  { id: 'a-k', d: 'M660 385 H718', step: 4 },
  { id: 'apply', d: 'M910 440 V498', step: 5, label: { x: 880, y: 478, text: 'server-side apply', anchor: 'end' } },
  { id: 'loop', d: 'M1100 545 H1170 V385 H1102', step: 6, dashed: true, label: { x: 1185, y: 470, text: 'every interval' } },
]

const captions = [
  'Two sides: a Git server holding the desired state, and a cluster holding the actual state.',
  'A developer pushes a commit. That is the only step that touches Git, and nothing is pushed into the cluster.',
  'Inside the cluster, source-controller reaches out to Git and pulls the new revision. No inbound access, no cluster credentials outside.',
  'It packages the revision as an artifact and exposes it in-cluster.',
  'kustomize-controller fetches the artifact and builds the manifests.',
  'It applies the result to the Kubernetes API via server-side apply.',
  'And it keeps doing so every interval: drift, including manual changes, is corrected. Actual state = desired state.',
]
const LAST = captions.length - 1

const { $clicks } = useSlideContext()
const step = computed(() => Math.min(Math.max($clicks.value ?? 0, 0), LAST))

const visible = (s: number) => step.value >= s
const active = (n: Node) => step.value === n.step || (n.id === 'api' && step.value === 5) || (n.id === 'git' && step.value === 2)
const activeEdge = (e: Edge) => step.value === e.step
</script>

<template>
  <div class="reconcile">
    <div v-click="LAST" class="absolute" />

    <svg viewBox="0 0 1450 650" role="img" aria-label="GitOps pull mechanism with Flux">
      <defs>
        <marker id="gp-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="8" markerHeight="8" orient="auto-start-reverse">
          <path d="M0 1 L9 5 L0 9" fill="none" stroke="context-stroke" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" />
        </marker>
      </defs>

      <g class="group on">
        <rect x="20" y="270" width="1410" height="350" rx="14" />
        <text x="1410" y="305" text-anchor="end">Kubernetes cluster</text>
      </g>

      <g v-for="e in edges" :key="e.id" class="edge" :class="{ on: visible(e.step), active: activeEdge(e), dashed: e.dashed }">
        <path :d="e.d" marker-end="url(#gp-arrow)" />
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

svg { width: 100%; height: auto; max-height: 400px; display: block; }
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
