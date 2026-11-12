---
theme: "@netways-managed-services/slidev-theme-nws"
title: Real-Time Threat Detection mit Falco
info: Ein Vortrag über Falco, eine Cloud-Native Echtzeit-Threat-Detection-Engine
date: 2026-11-12
event: CLC 2026
location: Mannheim, Germany
tags: ["Kubernetes", "Security", "Talk"]
---

# Real-Time Threat Detection mit Falco

CLC 2026, Mannheim

12\. November 2026

---
layout: section
---

# Warum nutzen wir Falco?

---
layout: image-right
image: ./nws-badges.png
---

# Wer sind wir?

<br/>

<br/>

- Public Cloud auf OpenStack
  - Compute
  - Networking
  - Block/Object Storage
  - Dedicated Compute/GPUs
- Managed Kubernetes®
- Managed AI Models
- Managed Apps und Individuallösungen


---

# NETWAYS Cloud in Zahlen

## Womit arbeiten wir?

<br/>

- 2 Rechenzentren (colocated)
- tausende CPUs
- mehrere PB in Ceph mit ~350 OSDs
- GPUs (A10, A40, RTX PRO 6000 Blackwell)
- tausende Client VMs
- ~100 Managed Kubernetes® Cluster

---
layout: quote
---

# Networks, systems and applications shall be monitored for anomalous behaviour and appropriate actions taken to evaluate potential information security incidents.

## ISO/IEC 27001:2022, Annex A, 8.16 Monitoring Activities

---
layout: section
---

# Falco im Überblick

## Runtime Security für Hosts, Container, Kubernetes und Cloudumgebungen

---

# Was ist Falco?

<br/>

<br/>

- Software zur **Echtzeit-Erkennung von Events**
- Baseline an Regeln inklusive
- Einsetzbar auf verschiedenen Ebenen:
  - Host (Bare Metal oder VM)
  - Container (Docker, containerd, CRI-O, podman)
  - Orchestratoren (Kubernetes, Nomad)
- Integrationen für externe Systeme, z.B.
  - Hyperscaler (AWS, GCP, Azure)
  - Observability-Lösungen (Grafana, Datadog)
  - IAM (z.B. Okta)

<img src="./public/falco.svg" alt="Falco logo" class="w-64 absolute right-20 top-40"/>

---

# Architektur von Falco

<img src="./public/falco-architecture.svg" alt="Figure displaying Falco's architecture" class="w-full m-t-12"/>

---
layout: two-cols
---

# Falco Rules

::left::

```yaml
- rule: shell_in_container
  desc: notice shell activity within a container
  condition: >
    evt.type = execve and 
    container.id != host and 
    (proc.name = bash or
     proc.name = ksh)    
  output: >
    shell in a container |
    user=%user.name
    container_id=%container.id
    container_name=%container.name 
    shell=%proc.name parent=%proc.pname
    cmdline=%proc.cmdline    
  priority: WARNING
```

::right::

- YAML-Objekte mit verschiedenen (teilweise optionalen) Keys
- `condition` kann aus Macros und Listen zusammengebaut werden
- `output` kann auf Metadaten des beobachteten Events zurückgreifen

---

# Falco im Kernel

Für die Verarbeitung von Events auf überwachten Endpoints beobachtet Falco **Tracepoints** im Kernel. Hierfür wird einer von zwei _Treibern_ installiert:

<br/>

<div class="grid grid-cols-2">
<div class="p-x-6">

### 🥈 Kernelmodul

- ab Kernel-Version:
  - **x86-Systeme**: >= 2.6
  - **aarch64-Systeme**: >= 3.4
- wird bei Installation von Falco auf dem Host heruntergeladen/gebaut und in den Kernel geladen.

</div>

<div class="p-x-2">

### 🥇 Modern eBPF Probe

- ab Kernel-Version: >= 5.8
- integriert in Falco und kernelunabhängig
- Falco lädt das eBPF-Programm bei Bedarf
- [_Least Privileged Mode_](https://falco.org/docs/concepts/event-sources/kernel/#least-privileged-mode-1) konfigurierbar

</div>

</div>

<style>
  .slidev-layout h1 + p {
    opacity: 1.0;
  }

  .slidev-layout li {
    line-height: 1.4em;
  }
</style>

---

# Userspace vs. Kernelspace

<img src="./public/falco-kernel-architecture.svg" alt="Figure explaining Falco's negotiation between user- and kernel-space" />

<div class="text-gray">

Grafik aus der [Falco Dokumentation](https://falco.org/docs/concepts/event-sources/kernel/architecture/#how-falco-interacts-with-kernel-components) entnommen.

</div>

---
layout: section
---

# Exkurs: Was ist eBPF?

---

# eBPF

## Sichere, privilegierte Programme im OS-Kernel

- Weiterentwicklung von BPF (_Berkeley Packet Filter_)
- Ermöglicht **Erweiterung** der Funktionen des OS-Kernels **zur Laufzeit**
- **Sandboxing** und **JIT-Kompilierung** für hohe Performanz und Sicherheit
- **Event-basiert** und an _Hooks_ gebunden (syscalls, Tracepoints, usw.)
- wachsender Einfluss in den Bereichen **Networking, Security** und **Observability**

---

# eBPF im Überblick

<img src="./public/ebpf-explained.png" alt="Overview of eBPF's applications and use-cases" class="w-180 m-x-auto m-t-4"/>

<div class="text-gray p-l-20">

Grafik von [ebpf.io](https://ebpf.io/what-is-ebpf/#what-is-ebpf) entnommen.

</div>

---

# Der eBPF Lifecycle

## Stark vereinfacht

<ol>
<li v-click>Schreiben des eBPF-Programms und Kompilieren in eBPF-Bytecode</li>
<li v-click>Identifizierung des gewünschten Hooks (z.B. <code>execve</code> syscall)</li>
<li v-click>Laden des eBPF Programms in den Kernel via <code>bpf()</code>-Syscall</li>
<li v-click>Verifizierung der Korrektheit und Sicherheit des eBPF Programms:
  <ul>
   <li>Ist der ladende Prozess ausreichend privilegiert?</li>
   <li>Ist die Größe des eBPF Programms im vorgegebenen Rahmen?</li>
   <li>Ist die Komplexität des eBPF Programms niedrig genug?</li>
   <li>Kann die Speichersicherheit des eBPF Programms garantiert werden?</li>
   <li>Terminiert das eBPF Programm nachweislich?</li>
  </ul>
</li>
<li v-click>JIT-Kompilierung in Maschinencode</li>
<li v-click>Anhängen an den gewünschten Hook (<i>Tracepoint, kprobe</i> oder <i>uprobe</i>) und Ausführung</li>
</ol>

---
layout: section
---

# Falco@NETWAYS

---
layout: two-cols
---

# Falco@NETWAYS

## Unsere Ausgangslage

::left::

- OpenStack-Komponenten als Container aus dem [OpenStack Kolla Projekt](https://github.com/openstack/kolla)
- Patches etc. via GitLab CI
- Konfiguration via Puppet
- Deployment auf Hypervisoren (Bare Metal) via GitLab CI
- Kein Managementlayer unter OpenStack (Kubernetes, Yaook, etc.)

::right::

<div class="m-l-4 h-full flex justify-center items-center">
  <img src="./public/nms-os.svg" alt="OpenStack setup at NMS" />
</div>

<style>
  h2 {
    margin-bottom: 1rem;
  }
</style>

---
layout: two-cols
---

# Falco@NETWAYS

## Unser Falco-Setup

::left::

- Deployment:
  - via Docker auf Hypervisoren
  - via DaemonSet in Kubernetes-Clustern
- Baseline Ruleset mit spezifischen Ergänzungen für unsere Umgebung(en)
- kein Falcosidekick oder Talon im Einsatz
- Eventlogs werden von Wazuh Agents gesammelt und zentral evaluiert

::right::

<img class="absolute right-15 w-100" v-click.hide="1" src="./public/nms-os-current.svg" alt="OpenStack falco setup at NMS" />
<img class="absolute right-15 w-100" v-click="1" src="./public/nms-os-current-ai.svg" alt="OpenStack falco setup at NMS with AI" />

<style>
  h2 {
    margin-bottom: 1rem;
  }
</style>

---

# Falco@NETWAYS

## Nächste Schritte

- Einbindung von Falcosidekick für Echtzeitbenachrichtigungen
- Verfolgung von Falco Talons Entwicklung
  - Unterbindung von verdächtigen Prozessen
  - Quarantäne für verdächtige Workloads
- Ausbau unserer AI-Prozesse
  - Runbooks mit n8n
  - Echtzeit- und On-Demand-Auswertung während Incidents

---

# Falco@NETWAYS

## Unsere Evaluierung Falco vs. Tetragon

| | **Falco** | **Tetragon** |
|:--- |----|----|
| Technologie | Kernelmodul/eBPF | eBPF |
| Management in Kubernetes | DaemonSet + Sidecar | DaemonSet + Operator |
| Konfiguration | Rulefiles + Baseline-Regelset | CRDs + Sammlung an Beispielen |
| Lernkurve | **Flach** | **Steil** |
| Features | **Ausreichend** (Eventsourcing, einfache Reaktionen) | **Umfangreich** (Eventsourcing mit Custom Hooks, Reaktionen auf Prozesslevel) |

---

# Fazit und Takeaways

<ul>
 <li v-click>Falco bietet einen exzellenten Einstieg für neue Nutzer:

  - Baseline an verfügbaren Regeln
  - abstrahierte Konzepte aus dem Kernel, menschenlesbar
  - Integrationen für verschiedene Eventquellen und -Destinationen

  </li>
  <li v-click>Falco ist ein stiller Beobachter:

  - Events werden nur protokolliert und weitergeleitet
  - Falco Talon ist noch nicht vollends ausgereift

  </li>
  <li v-click>Es gibt Tradeoffs zwischen Falco und anderen ähnlichen Lösungen:

  - Regelabstraktionen vs. vollständige Kontrolle im Kernel
  - schlankes Deployment-Modell vs. umfangreicher Managementlayer
  - All-in-One vs. Plugins/Spezialisierung

  </li>
</ul>

---
layout: two-cols
---

# Vielen Dank

## für eure Aufmerksamkeit

::left::

<br/>

<br/>

📊 **Slides**: [slides.dbodky.me/clc-mannheim-2026](https://slides.dbodky.me/clc-mannheim-2026)

💻 **Demos**: [netways-web-services/falco-k8s-demo](https://github.com/netways-web-services/falco-k8s-demo)

📚 **Falco Website**: [falco.org](https://falco.org)

::right::

<img src="./public/slides-qr.svg" alt="QR code for slides" class="m-x-auto w-60"/>