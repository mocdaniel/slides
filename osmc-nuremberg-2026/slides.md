---
theme: "@netways-managed-services/slidev-theme-nws"
title: "GitOps with Flux"
info: Theoretical background for the hands-on GitOps with Flux workshop.
date: 2026-11-17
event: OSMC 2026
location: Nuremberg, Germany
tags: ["Kubernetes", "GitOps", "Flux", "Workshop"]
---

# GitOps with Flux

OSMC 2026, Nuremberg

Workshop slides

---
layout: two-cols
---

# Who am I?

::left::

- Senior Platform Advocate from Germany at **NETWAYS Web Services**
- Especially interested in Kubernetes, GitOps, Observability
- In my spare time...
  - ...I tinker with my homelab
  - ...I contribute to Open Source projects
  - ...I do things outside of IT

::right::

<div class="h-full flex flex-col justify-center">
  <img src="./public/daniel-bodky.jpg" alt="Headshot of Daniel Bodky" class="w-64 rounded-full m-x-auto "/>
</div>

---

# Accessing the workshop

## Starting your workshop environment

<br />

Three simple steps:

1. Go to [osmc.nws.netways.de](https://osmc.nws.netways.de)
2. Enter the password: `osmc-gitops-2026`
3. Click **Start workshop**

<br />

You get your own cluster, Git server, editor and terminals. **You cannot break anyone else's environment.**

---

# Agenda

<br />

- 📚 **Foundations**: GitOps, and how Flux is built
- 🔧 **First deployment**: `GitRepository` + `Kustomization`, drift & reconciliation
- 🚀 **Bootstrap**: Flux manages itself
- 🧩 **Environments, Helm & Secrets**
- 🔭 **Debugging & monitoring Flux** (because this is OSMC 😉)

<br />

Fell behind? `verify NN` checks a module, `catch-up NN` gets you to its end state.

---
layout: section
---

# Foundations

## Modules 1–3: GitOps and installing Flux

---

# GitOps in four ideas

<br />

<ol>
  <li v-click><b>Declarative:</b> desired state lives in Git as _single source of truth_</li>
  <li v-click><b>Pull-based:</b> the cluster fetches state, there is no push</li>
  <li v-click><b>Continuous:</b> state is continuously reconciled, not deployed once</li>
  <li v-click><b>Visible:</b> drift shows up as a status</li>
</ol>

<br />

<div v-click>

<p class="text-2xl font-bold" style="color: #1DFBD0;">The cluster is a cache of the repository.</p>

</div>

---

# How the pull mechanism works

<GitOpsPull />

---

# Flux is a set of controllers

<br />

| Controller | Owns |
|:--|:--|
| **source-controller** | `GitRepository`, `OCIRepository`, `HelmRepository`, ... |
| **kustomize-controller** | `Kustomization` |
| **helm-controller** | `HelmRelease` |
| **notification-controller** | `Alert`, `Provider`, `Receiver` |

<br />

<div v-click>

**Sources fetch, appliers apply.** When something breaks, troubleshooting is about _which half is broken_.

</div>

---
layout: section
---

# First deployment & drift

## Modules 4–5: sources, Kustomizations, reconciliation

---

# Drift: who owns which field?

<br />

- Flux applies with **server-side apply** as field manager `kustomize-controller`
- It corrects only the fields **your manifests set**
- It does **not** back off when another controller (HPA!) writes the same field

<br />

<div v-click>

⚠️ No error, just a **tug-of-war**: the field flaps every interval.

</div>

---
layout: section
---

# Bootstrap

## Module 6: Flux manages itself

---

# Bootstrap: Flux in Git

<br />

<div class="grid grid-cols-2 gap-8">
<div>

### `flux install`

- imperative, like `kubectl apply`
- no Git involved

</div>
<div>

### `flux bootstrap`

- commits Flux's manifests to Git
- Flux then applies **itself**
- an upgrade is a **commit**

</div>
</div>

<br />

<div v-click>

Bootstrap is the same two objects you already know, **pointed at themselves**.

</div>

---
layout: section
---

# Environments & Helm

## Modules 7–8: overlays and HelmReleases

---

# Kustomize and Helm

<div class="grid grid-cols-2 gap-8 m-t-6">
<div>

### Kustomize

**Base** + **overlay** per environment. Plain YAML out, no templating.

`dependsOn` orders `Kustomization`s, but a broken dependency blocks everything behind it.

</div>
<div>

### Helm

Same split as before:

```mermaid {scale: 0.7}
flowchart LR
  A[HelmRepository] --> B[HelmChart]
  B --> C[HelmRelease]
```

</div>
</div>

---
layout: section
---

# Secrets

## Module 9: SOPS + age

---

# Secrets: ciphertext in Git

<br />

```mermaid {scale: 0.9}
flowchart LR
  A[Plaintext Secret] -->|sops + age public key| B[Encrypted in Git]
  B -->|Flux + age private key| C[Secret in cluster]
```

<br />

- Only **values** are encrypted: merge requests still show _that_ something changed
- The private key lives **only** in the cluster
- Rotation is the hard part, not encryption

---
layout: section
---

# Debugging & monitoring

## Module 10: and the break/fix challenge

---

# Debugging and monitoring

<br />

- 🔍 **Start with** `flux get all -A`: source or applier?
- 🩺 Read the conditions: `Ready`, `Reconciling`, `Stalled`
- 🛡️ `flux diff` in your merge request pipeline catches breakage before it ships
- 📈 Metrics + alerts: a silent GitOps pipeline is worse than none

---

# Let's get hands-on

<br />

📚 **Flux docs**: [fluxcd.io/flux](https://fluxcd.io/flux/)

🧭 **Flux Operator**: [fluxoperator.dev](https://fluxoperator.dev/docs/)

🌐 **Workshop portal**: [osmc.nws.netways.de](https://osmc.nws.netways.de)
