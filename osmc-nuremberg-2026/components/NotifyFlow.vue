<script setup lang="ts">
// Static figure: Flux notifications, inbound (Receiver) and outbound (Alert + Provider).
// Usage in slides.md:  <NotifyFlow />

type Node = { id: string; x: number; y: number; w: number; h: number; title: string; sub: string; kind: 'ctrl' | 'comp' }
type Edge = { id: string; d: string; label?: { x: number; y: number; text: string; anchor?: string } }

const nodes: Node[] = [
  { id: 'git', x: 40, y: 100, w: 260, h: 110, title: 'Git server', sub: 'push event', kind: 'comp' },
  { id: 'nc', x: 510, y: 100, w: 430, h: 110, title: 'notification-controller', sub: 'Receiver · Alert · Provider', kind: 'ctrl' },
  { id: 'chat', x: 1160, y: 30, w: 260, h: 110, title: 'Chat / webhook', sub: 'Slack, Teams, ...', kind: 'comp' },
  { id: 'mr', x: 1160, y: 170, w: 260, h: 110, title: 'Merge request', sub: 'deployment status', kind: 'comp' },
  { id: 'src', x: 560, y: 320, w: 330, h: 110, title: 'source-controller', sub: 'reconciles now', kind: 'ctrl' },
]

const edges: Edge[] = [
  { id: 'in', d: 'M300 155 H508', label: { x: 330, y: 140, text: 'webhook (in)' } },
  { id: 'trigger', d: 'M725 210 V318', label: { x: 745, y: 272, text: 'triggers reconcile' } },
  { id: 'out1', d: 'M940 140 H1050 V85 H1158', label: { x: 960, y: 70, text: 'events (out)' } },
  { id: 'out2', d: 'M940 170 H1050 V225 H1158' },
]
</script>

<template>
  <div class="reconcile">
    <svg viewBox="0 0 1450 450" role="img" aria-label="Flux notifications: Receiver inbound, Alert and Provider outbound">
      <defs>
        <marker id="no-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="8" markerHeight="8" orient="auto-start-reverse">
          <path d="M0 1 L9 5 L0 9" fill="none" stroke="context-stroke" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" />
        </marker>
      </defs>


      <g v-for="e in edges" :key="e.id" class="edge">
        <path :d="e.d" marker-end="url(#no-arrow)" />
        <text v-if="e.label" :x="e.label.x" :y="e.label.y" :text-anchor="e.label.anchor ?? 'start'">{{ e.label.text }}</text>
      </g>

      <g v-for="n in nodes" :key="n.id" class="node" :class="n.kind">
        <rect :x="n.x" :y="n.y" :width="n.w" :height="n.h" rx="10" />
        <text class="title" :x="n.x + n.w / 2" :y="n.y + n.h / 2 - 2" text-anchor="middle">{{ n.title }}</text>
        <text class="sub" :x="n.x + n.w / 2" :y="n.y + n.h / 2 + 30" text-anchor="middle">{{ n.sub }}</text>
      </g>
    </svg>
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
  width: 80%;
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

svg { width: 100%; height: auto; max-height: 300px; display: block; }
text { font-family: inherit; fill: var(--rc-text); font-size: 26px; }


.group rect { fill: none; stroke: var(--rc-line); stroke-width: 1.5; stroke-dasharray: 8 6; opacity: 0.6; }

.node rect { stroke-width: 2.5; transition: stroke 0.3s, stroke-width 0.3s, filter 0.3s; }
.node.ctrl rect { fill: var(--rc-ctrl-fill); stroke: var(--rc-ctrl-stroke); }
.node.comp rect { fill: var(--rc-comp-fill); stroke: var(--rc-comp-stroke); }
.node .title { font-size: 30px; font-weight: 600; }
.node .sub { font-size: 24px; }
.node.ctrl text.title, .node.ctrl text.sub { fill: var(--rc-ctrl-text); }
.node.comp text.title, .node.comp text.sub { fill: var(--rc-comp-text); }

.edge path { fill: none; stroke: var(--rc-line); stroke-width: 3; transition: stroke 0.3s; }
.edge.dashed path { stroke-dasharray: 9 7; }


</style>
