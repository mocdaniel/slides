<script setup lang="ts">
// Overview of the four sections and the factors they contain (mirrors the section slides).
// Usage in slides.md:  <FactorOverview />

type Section = { title: string; factors: { n: number; name: string }[] }

const sections: Section[] = [
  {
    title: 'Code & Abhängigkeiten',
    factors: [
      { n: 1, name: 'Codebase' },
      { n: 2, name: 'Dependencies' },
    ],
  },
  {
    title: 'Konfiguration & Ressourcen',
    factors: [
      { n: 3, name: 'Config' },
      { n: 4, name: 'Backing Services' },
    ],
  },
  {
    title: 'Build, Run & Prozesse',
    factors: [
      { n: 5, name: 'Build, Release, Run' },
      { n: 6, name: 'Processes' },
      { n: 7, name: 'Port Binding' },
      { n: 8, name: 'Concurrency' },
    ],
  },
  {
    title: 'Betrieb',
    factors: [
      { n: 9, name: 'Disposability' },
      { n: 10, name: 'Dev/Prod Parity' },
      { n: 11, name: 'Logs' },
      { n: 12, name: 'Admin Processes' },
    ],
  },
]
</script>

<template>
  <div class="overview">
    <section v-for="s in sections" :key="s.title" class="block">
      <header>
        <h3>{{ s.title }}</h3>
      </header>
      <ol>
        <li v-for="f in s.factors" :key="f.n">
          <Link :to="`factor-${f.n}`" class="factor">
            <span class="num">{{ String(f.n).padStart(2, '0') }}</span>
            <span class="name">{{ f.name }}</span>
          </Link>
        </li>
      </ol>
    </section>
  </div>
</template>

<style scoped>
.overview {
  --fo-brand: #1efbd0;
  --fo-accent: #0b9c80;
  --fo-text: #2f3a39;
  --fo-hairline: #dfe5e4;
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 2rem;
  margin-top: 2rem;
}
.dark .overview {
  --fo-accent: #1efbd0;
  --fo-text: #e8f0ef;
  --fo-hairline: #3a4544;
}

.block {
  border-top: 3px solid var(--fo-brand);
  padding-top: 0.9rem;
}

header {
  min-height: 3.2rem;
}
header h3 {
  margin: 0;
  font-size: 1.05rem;
  font-weight: 600;
  line-height: 1.3;
  color: var(--fo-text);
}

ol {
  list-style: none;
  margin: 0;
  padding: 0;
}
li {
  margin: 0;
  padding: 0;
  border-top: 1px solid var(--fo-hairline);
}
li::before { content: none; }

.factor {
  display: flex;
  align-items: baseline;
  gap: 0.75rem;
  padding: 0.5rem 0;
  color: var(--fo-text);
  text-decoration: none;
  border-bottom: none;
}
.factor .num {
  flex: none;
  font-size: 0.85rem;
  font-weight: 600;
  font-variant-numeric: tabular-nums;
  color: var(--fo-accent);
}
.factor .name {
  font-size: 0.95rem;
  line-height: 1.3;
}
.factor:hover .name { color: var(--fo-accent); }
</style>
