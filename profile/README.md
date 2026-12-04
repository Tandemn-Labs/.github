# Welcome to Tandemn 👋

<p align="center">
  <a href="https://www.tandemn.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Tandemn-Labs/.github/main/profile/assets/tandemn-wordmark-dark.svg">
      <img src="https://raw.githubusercontent.com/Tandemn-Labs/.github/main/profile/assets/tandemn-wordmark-light.svg" alt="Tandemn" width="480">
    </picture>
  </a>
</p>

<h3 align="center">Get more from the GPUs you already have.</h3>

<p align="center">
  <strong>Open-source, self-hosted planning for multi-cluster LLM inference fleets.</strong>
</p>

<p align="center">
  <a href="https://docs.tandemn.com/"><img src="https://img.shields.io/badge/Documentation-Read-0F766E?logo=readthedocs&amp;logoColor=white" alt="Read the documentation"></a>
  <a href="https://arxiv.org/abs/2610.24355"><img src="https://img.shields.io/badge/Research-Koi-2563EB" alt="Read the Koi research paper"></a>
  <a href="https://github.com/Tandemn-Labs/.github/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0-blue.svg" alt="Profile repository license: Apache 2.0"></a>
  <a href="https://github.com/Tandemn-Labs/tandemn-koi"><img src="https://img.shields.io/badge/Open_source-Explore-475569?logo=github&amp;logoColor=white" alt="Explore the open-source planner"></a>
  <a href="https://github.com/Tandemn-Labs/tandemn-koi#next-steps"><img src="https://img.shields.io/badge/Status-In_development-7C3AED" alt="In development — see the roadmap"></a>
</p>

<p align="center">
  <a href="https://docs.tandemn.com/">Documentation</a> ·
  <a href="https://docs.tandemn.com/architecture/tandemn-architecture/">Architecture</a> ·
  <a href="https://docs.tandemn.com/reference/job/">API reference</a> ·
  <a href="https://www.tandemn.com/blog/koi">Research</a> ·
  <a href="https://github.com/Tandemn-Labs/tandemn-koi/issues">Get involved</a>
</p>

**Tandemn is a global planner for LLM inference fleets.** Its planner, **Koi**, combines job requirements, available resources, and observed serving metrics to decide **where workloads should run and how they should be configured** across clusters, clouds, regions, and accelerator types.

Built for **online and batch inference**, Tandemn plans jobs together rather than optimizing each deployment in isolation. The goal: put fragmented capacity to work while accounting for latency targets, batch deadlines, cost, and the disruption of changing active deployments.

**Above your serving stack. Not instead of it.** Tandemn makes fleet-wide deployment decisions; your serving frameworks and inference engines continue to run the models.

## 🚀 Get started

New to Tandemn? Start here:

1. **Understand the system** → Read the [documentation overview](https://docs.tandemn.com/) and [architecture guide](https://docs.tandemn.com/architecture/tandemn-architecture/).
2. **Explore the planner** → Visit [Tandemn Koi](https://github.com/Tandemn-Labs/tandemn-koi) for the implementation, current setup requirements, and [running instructions](https://github.com/Tandemn-Labs/tandemn-koi#running-koi).
3. **Describe your workload** → Explore the [Job](https://docs.tandemn.com/reference/job/), [Resource Map](https://docs.tandemn.com/reference/resource-map/), and [Plan](https://docs.tandemn.com/reference/plan/) references.
4. **Bring your fleet** → [Open an issue](https://github.com/Tandemn-Labs/tandemn-koi/issues) with your hardware, serving stack, and workload objectives, or [talk to the team](https://www.tandemn.com/contact).

## 🧠 What Koi plans

- **Placement and configuration, together.** Evaluate accelerator choice, cluster placement, parallelism, and serving configuration against the capacity available to all jobs.
- **Online and batch workloads, together.** Account for interactive latency targets and offline completion deadlines in the same fleet-wide plan.
- **A continuous learning loop.** Compare predicted performance with observed serving metrics and use that evidence to inform later plans.
- **Deterministic guardrails.** Candidate proposals pass through prediction, scoring, and feasibility checks before a plan is committed. Reconfiguration costs discourage unnecessary churn.

## 🏗️ How Tandemn fits

Koi takes **jobs + a live resource map + serving metrics** and produces a **validated deployment plan**. In the Kubernetes reference architecture, a Tandemn operator in each worker cluster translates that plan into resources managed by the existing serving framework.

<p align="center">
  <a href="https://docs.tandemn.com/architecture/tandemn-architecture/">
    <picture>
      <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Tandemn-Labs/.github/main/profile/assets/fleet-planning-mobile-dark.svg">
      <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/Tandemn-Labs/.github/main/profile/assets/fleet-planning-mobile-light.svg">
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Tandemn-Labs/.github/main/profile/assets/fleet-planning-dark.svg">
      <img src="https://raw.githubusercontent.com/Tandemn-Labs/.github/main/profile/assets/fleet-planning-light.svg" alt="Jobs, resources, and serving metrics feed Koi. Koi produces a validated global plan for per-cluster operators, while existing frameworks retain local serving and send telemetry back. Dynamo, llm-d, and AIBrix integrations are incoming." width="960">
    </picture>
  </a>
</p>

*Reference architecture; serving-framework integrations shown above are incoming.*

- **Koi:** fleet-wide placement, deployment configuration, and replica bounds.
- **Tandemn cluster operators:** plan reconciliation and cluster resource reporting.
- **Your serving stack:** in-cluster routing, autoscaling, model lifecycle, and inference execution.

[Explore the architecture →](https://docs.tandemn.com/architecture/tandemn-architecture/)

## 🔌 Incoming integrations

We’re building integrations with the open-source serving frameworks below. **Tandemn plans across the fleet; each framework keeps its existing in-cluster serving responsibilities.**

| Framework | Integration direction | Status |
| --- | --- | --- |
| **[NVIDIA Dynamo](https://github.com/ai-dynamo)** | Map per-job configurations to Dynamo deployments and supply replica bounds, while retaining Dynamo’s routing and local autoscaling. | **Incoming** |
| **[llm-d](https://github.com/llm-d)** | Connect fleet-wide placement and configuration decisions to Kubernetes-native distributed inference serving. | **Incoming** |
| **[AIBrix](https://github.com/vllm-project/aibrix)** | Connect global planning to AIBrix’s model-serving control plane and deployment resources. | **Incoming** |

These integrations are **in development, not yet released**. Follow the [cluster operator](https://github.com/Tandemn-Labs/cluster-operator) and [reference architecture](https://docs.tandemn.com/architecture/tandemn-architecture/) as this work develops. Prefill/decode planning is also [in development](https://github.com/Tandemn-Labs/tandemn-koi#next-steps).

## 📚 Documentation & resources

| You want to… | Start here |
| --- | --- |
| Understand the control plane and cluster operators | [Tandemn Architecture](https://docs.tandemn.com/architecture/tandemn-architecture/) |
| Understand the planner’s inputs, output, and feedback loop | [Tandemn Planner — Koi](https://docs.tandemn.com/architecture/koi/) |
| Define workloads and inspect deployment decisions | [Job](https://docs.tandemn.com/reference/job/) · [Resource Map](https://docs.tandemn.com/reference/resource-map/) · [Plan](https://docs.tandemn.com/reference/plan/) |
| Check prerequisites and integration responsibilities | [FAQ](https://docs.tandemn.com/others/faq/) |
| Explore the algorithm and evaluation | [Koi overview](https://www.tandemn.com/blog/koi) · [Research paper](https://arxiv.org/abs/2610.24355) |

## 📦 Explore the repositories

| Repository | What lives here |
| --- | --- |
| **[tandemn-koi](https://github.com/Tandemn-Labs/tandemn-koi)** | The global planner: candidate search, performance prediction, validation, and evidence-guided learning. |
| **[cluster-operator](https://github.com/Tandemn-Labs/cluster-operator)** | The per-cluster Kubernetes operator for plan reconciliation and resource reporting; in development. |
| **[Tandemn-docs](https://github.com/Tandemn-Labs/Tandemn-docs)** | Documentation, architecture, and API references. |

[Browse all repositories →](https://github.com/orgs/Tandemn-Labs/repositories)

## 🔬 Research behind the planner

Koi combines evidence-guided search with deterministic evaluation and a self-calibrating feedback loop. The design and evaluation are described in **[Koi: Evidence-Guided, Self-Calibrating Planning for Multi-Cloud, Heterogeneous LLM Inference Fleets](https://arxiv.org/abs/2610.24355)**.

Selected highlights from the broader benchmark suite:

| Effective GPU capacity | Cost per token | SLO-honoring throughput |
| --- | --- | --- |
| **2×** | **Up to 92% lower** | **3.8×** |

*These highlights use different benchmarks and baselines, not a single run. Capacity is conservatively rounded from the published 2.4× highlight; up to 92% lower cost is a suite-wide headline, and 3.8× refers to SLO-honoring goodput versus PRISM in the three-hour heterogeneous simulation.*

[Read the full evaluation and methodology →](https://www.tandemn.com/blog/koi#32-end-to-end-performance)

## 🤝 Build with us

We’re building Tandemn in the open. If you work on inference infrastructure, scheduling, or systems research, there’s room to contribute:

- **Serving integrations:** adapters and reconciliation for Dynamo, llm-d, AIBrix, and other serving stacks.
- **Benchmarks and workloads:** representative traces, heterogeneous fleets, and reproducible evaluations.
- **Prediction and telemetry:** better performance models, metrics adapters, and calibration.
- **Documentation and examples:** clearer onboarding, deployment guides, and explanations of the planning loop.

Have an idea? Start a conversation in [Koi issues](https://github.com/Tandemn-Labs/tandemn-koi/issues) for planning and research, or [cluster-operator issues](https://github.com/Tandemn-Labs/cluster-operator/issues) for integrations. Include your use case and the component you’d like to work on.

## 💬 Community & support

- **Questions, bugs, and ideas:** [Koi issues](https://github.com/Tandemn-Labs/tandemn-koi/issues) · [Cluster-operator issues](https://github.com/Tandemn-Labs/cluster-operator/issues)
- **Talk to the team:** [hello@tandemn.com](mailto:hello@tandemn.com) · [Contact](https://www.tandemn.com/contact)
- **Research and project updates:** [Tandemn blog](https://www.tandemn.com/blog)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Tandemn-0A66C2)](https://www.linkedin.com/company/tandemn/)
[![YouTube](https://img.shields.io/badge/YouTube-Tandemn_Labs-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/@TandemnLabs)

---

**Get more from the GPUs you already have. Plan the fleet, not just the next deployment.**

**License:** This organization profile repository is licensed under the [Apache License 2.0](https://github.com/Tandemn-Labs/.github/blob/main/LICENSE).

*Individual Tandemn projects retain their own repository licenses. See each project’s repository for setup requirements and development status.*
