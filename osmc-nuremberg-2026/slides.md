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

# Client-side vs. server-side apply

<div class="grid grid-cols-2 gap-8 m-t-6">
<div>

### `kubectl apply` (client-side)

- the **client** computes a three-way merge
- last state is stored in an annotation (`last-applied-configuration`)
- the server does not know _who_ set what

</div>
<div>

### Server-side apply (SSA)

- the client sends its **intent**: the fields it cares about
- the **API server** merges it into the live object
- the server tracks the **owner of every field**

</div>
</div>

<div v-click class="m-t-6">

Flux uses SSA. Its identity is the **field manager** `kustomize-controller`.

</div>

---

# Three-way merge in practice

<MergeTable mode="three-way" />

---

# Server-side apply in practice

<MergeTable mode="ssa" />

---

# Field ownership

Every object records its owners in `metadata.managedFields`:

```yaml
managedFields:
  - manager: kustomize-controller   # Flux
    operation: Apply
    fieldsV1:
      f:spec:
        f:replicas: {}
        f:template: { f:spec: { f:containers: ... } }
  - manager: kube-controller-manager
    operation: Update
    subresource: status
    fieldsV1:
      f:status: { f:readyReplicas: {} }
```

<div v-click>

Different managers can own **different fields** of the same object, without stepping on each other.

</div>

---

# Conflicts: who wins?

<br />

| Situation | Result |
|:--|:--|
| Two managers **apply** the same field with the **same value** | shared ownership |
| Two managers **apply** the same field with **different values** | **conflict** (HTTP 409), unless forced |
| A client **updates** a field (`kubectl scale`, `patch`, an HPA) | takes ownership of it |
| Flux applies a field someone else changed | Flux **forces** ownership back |

<br />

<div v-click>

That last row is why manual changes to Flux-managed fields **vanish** on the next reconcile.

</div>

---

# How controllers leverage this

<br />

<ul>
  <li v-click>Each controller writes <b>only its own fields</b>, with its own manager name</li>
  <li v-click>Fields Flux never mentions stay untouched: <code>clusterIP</code>, webhook annotations, <code>status</code></li>
  <li v-click>Drop a field from your manifest and Flux removes it, <b>if it owned it</b></li>
  <li v-click>Drift detection is a server-side <b>dry-run</b>: no annotations, no full-object diffs</li>
</ul>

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
layout: two-cols
---

# A minimal Flux monorepo

<br/>

::left::

```text
clusters/
  workshop/
    flux-system/         # created by bootstrap
    infrastructure.yaml  # Kustomization
    apps.yaml            # Kustomization
infrastructure/
  configs/               # namespaces, quotas
  controllers/           # add-ons
apps/
  podinfo/               # the workload
```

::right::

<ul>
  <li v-click><code>clusters/&lt;name&gt;/</code>: <b>entry points only</b>, one <code>Kustomization</code> per concern</li>
  <li v-click><code>infrastructure/</code> and <code>apps/</code>: <b>cluster-agnostic</b> content, reusable by the next cluster</li>
  <li v-click><code>dependsOn</code> orders the layers: infrastructure → apps</li>
  <li v-click>Adding a cluster means adding a directory in <code>clusters/</code></li>
</ul>

---

# Mono-repo or multi-repo?

<div class="grid grid-cols-2 gap-8 m-t-6">
<div>

### Mono-repo

- one place to look, one review process
- atomic changes across clusters and apps
- **but**: everyone's CI runs on every commit, and access control is all-or-nothing

</div>
<div>

### Repo per team / app

- clean ownership and RBAC
- teams move independently
- **but**: changes spanning platform and app need coordination across repositories

</div>
</div>

<div v-click class="m-t-6">

A common middle ground: the **platform repo** owns `clusters/` and `infrastructure/`, **app teams** own their repositories, referenced via additional `GitRepository` sources.

</div>

---
layout: section
---

# Environments

## Module 7: Kustomize overlays

---
layout: two-cols
---

# Base and overlays

## How Kustomize works

<br/>

::left::

```text
apps/podinfo/
  base/
    deployment.yaml
    kustomization.yaml
  overlays/
    staging/
      kustomization.yaml
    production/
      kustomization.yaml
```

::right::

<ul>
  <li v-click><b>Base:</b> a complete, valid set of manifests</li>
  <li v-click><b>Overlay:</b> base + transformations (patches, namespace, prefixes, labels, images)</li>
  <li v-click>No variables, no conditionals: the output is always <b>plain YAML</b> you can diff</li>
</ul>

---
layout: two-cols
---

# Two ways to patch

<br/>

<br/>

::left::

### Strategic merge

Write the fields you want to change:

```yaml
spec:
  replicas: 2
```

Lists merge by name (containers, env vars).

::right::

### JSON 6902

**Explicit operations** on explicit paths:

```yaml
- op: replace
  path: /spec/replicas
  value: 5
```

Fails loudly if the path is missing.

---

# Per environment vs. per cluster

## How to configure what?

<br />

| | Differs per... | Lives in... |
|:--|:--|:--|
| Replicas, banner, resources | **environment** | overlay patch |
| Hostnames, region, cluster name | **cluster** | `postBuild` substitution |

<br />

<div v-click class="m-t-4">

⚠️ The substituted output from `postBuild` no longer matches `kustomize build`. Use `flux build kustomization`.

</div>

---

# dependsOn: a hard gate

<br />

<br/>

<br/>

```mermaid {scale: 0.9}
flowchart LR
  A[infrastructure-configs] --> B[apps-staging] --> C[apps-production]
```

<br />

- A dependent `Kustomization` waits until its dependency is `Ready`
- With `wait` and `healthChecks`, "ready" means **actually running**
- ⚠️ One broken dependency **blocks everything behind it**: you will break it on purpose

---
layout: section
---

# Helm

## Module 8: HelmReleases

---

# Helm, the Flux way

<br />

```mermaid {scale: 0.9}
flowchart LR
  A[HelmRepository<br/>source-controller] --> B[HelmChart<br/>generated]
  B --> C[HelmRelease<br/>helm-controller]
  C --> D[Helm release<br/>in cluster]
```

<br />

<ul>
  <li v-click>Not <code>helm upgrade</code> in a pipeline: the <b>same source/applier split</b> as before</li>
  <li v-click>A real Helm release underneath: your Helm troubleshooting habits still apply</li>
</ul>

---

# Remediation and drift

<div class="grid grid-cols-2 gap-8 m-t-6">
<div>

### If an install or upgrade fails

- retry a few times
- then **uninstall** (install) or **roll back** (upgrade)

Configured via `install` / `upgrade.remediation`.

</div>
<div>

### If someone edits the rendered objects

`driftDetection.mode`:

- `warn`: report it, change nothing
- `enabled`: correct it

<br />

Start with `warn` until you know which controllers legitimately mutate objects.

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
