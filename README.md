<div align="center">

<img src="assets/brand/sever-banner.png" alt="SEVER — Personal AI Operating Environment" width="100%">

# SEVER

### Personal AI Operating Environment

*Synthetic Entity with Volition, Experience and Reflection*

**Don't just use AI. Grow your own.**

A local-first personal AI with a persistent identity, evolving capabilities, computer interaction and its own digital habitat.

![Status](https://img.shields.io/badge/status-in%20development-66758b)
![Platform](https://img.shields.io/badge/platform-Windows-4477aa)
![Preview](https://img.shields.io/badge/developer%20preview-January%202027-66758b)

English · [Русский](README.ru.md)

</div>

## The name

**SEVER — Synthetic Entity with Volition, Experience and Reflection.**

| | Meaning | In SEVER |
| --- | --- | --- |
| **S** | Synthetic | A software-based intelligence, independent of any single model. |
| **E** | Entity | A persistent agent identity and a personal environment. |
| **V** | Volition | The design goal of bounded, user-governed intentions and initiative. |
| **E** | Experience | Memory of interactions, outcomes and acquired procedures. |
| **R** | Reflection | Reviewing experience, evaluating skills and consolidating memory. |

Volition is used here as an architectural concept for goal-directed behavior, not a claim of consciousness, feelings or unrestricted autonomy.

## What is SEVER?

Most AI assistants start with a conversation. SEVER starts with a different question: what if your personal AI could accumulate experience, develop skills and maintain continuity across conversations, models and devices?

SEVER is an experimental personal AI operating environment. Its architecture separates the agent's identity, memory and experience from the language model used for inference. Local models and optional cloud providers serve a shared runtime rather than defining separate personalities.

The goal is a useful, adaptable companion that belongs to its user.

## What we are building

| Area | Direction |
| --- | --- |
| Persistent identity | A shared identity and memory across compatible models |
| Computer intelligence | Screen and application perception, voice interaction, desktop actions and verification |
| Developmental intelligence | Experience, reflection, skill acquisition and evaluation |
| Personal environment | SeverPC, a virtual workspace, and Habitat, an interactive digital home |
| Local-first inference | Consumer hardware, resource-aware execution and optional cloud delegation |
| Privacy and ownership | A private identity core, minimal cloud context and portable encrypted backups |

## Architecture: one identity, many models

SEVER is built around a shared native Rust/Tauri runtime. The model is a reasoning component, not the owner of the agent's state. Chat, voice, computer interaction and personal space are different interfaces to that runtime.

![One identity, many models](assets/diagrams/architecture-en.svg)

The diagram is a conceptual map of the system and its planned integration. It is not a production-readiness claim or an implementation specification.

### Key architectural layers

| Layer | Responsibility |
| --- | --- |
| Living Core | Visual presence in the desktop island, reflecting agent activity and interaction states. |
| Cognitive workspace | Shared task state, planning, interruptions, background work, intentions and reflection. |
| Adaptive capability engine | Select relevant tools, memory and instructions for a request rather than exposing the entire catalog to a small model. Context budgets and routing reduce unnecessary inference. |
| Perception and action | Screen and window context, voice, structured desktop interaction, permissions and evidence-based verification. |
| Model and resource runtime | Local inference, optional cloud providers and external task delegation; resource-aware model scheduling and unloading. |
| Identity, memory and knowledge | Persistent local state, scoped retrieval, notes, experience, source-linked knowledge and a versioned skill lifecycle. |
| Personal environment | SeverPC presents the same underlying state rather than introducing a second agent or memory database. Habitat is intended to express real agent activity in its own digital world. |

## How SEVER is designed to learn

Rather than silently changing model weights or trusting its own output, SEVER records outcomes and treats newly proposed procedures as candidates. Evaluation and owner approval govern the skill lifecycle.

![Learning lifecycle](assets/diagrams/learning-en.svg)

The development build contains experience and reflection mechanisms, sleep/consolidation phases, candidate skills, evaluation scaffolding and simulated tasks. An initial procedural skill was acquired and reused in a live Windows test. Sustained real-model improvement and long-running behavior still require validation. Continuous weight training, learning by observing a user's workflow, cloud-to-local skill transfer and autonomous self-improvement are research or roadmap directions.

## Local identity, optional cloud intelligence

![Local identity](assets/diagrams/privacy-en.svg)

The intended privacy boundary keeps the agent's personal history separate from the minimal task context sent to an optional external provider. The current development build has scoped knowledge retrieval and privacy controls; complete protection across every route, and portable encrypted identity archives, remain work in progress.

## Capabilities and readiness

| Capability | Current development status |
| --- | --- |
| Persistent identity, local memory and model routing | Implemented in development builds; live consistency and resource use are under validation. |
| Voice, screen perception and desktop actions | Implemented in development builds; robust speech isolation, visual grounding and reliable actions need further testing. |
| Background tasks, intentions, reflection and sleep | Experimental runtime mechanisms; sustained behavior is not yet validated. |
| Knowledge library and skill acquisition | Integrated with evaluation and approval paths; an initial live local-model skill acquisition and reuse scenario passed; generalization remains unvalidated. |
| SeverPC personal workspace and cognitive gym | Integrated in the development branch; Windows acceptance ongoing. |
| Habitat and embodied perception | Integrated with the shared runtime in development builds; full acceptance is ongoing. |
| Bidirectional learning, portable identity and self-improvement | Roadmap and research. |

## Development status

The private development build includes a Rust/Tauri desktop runtime, React interface, local model integration, voice pipeline, computer-use tools, persistent memory and experimental cognitive mechanisms. Reliability, performance and integration are still being tested on Windows.

Current work focuses on grounded reasoning, safe computer actions, voice reliability, verified skill acquisition and the personal environment. Observation-based learning, self-improvement, portable identity archives and the complete Habitat experience are roadmap goals, not validated public features.

## Roadmap

![Release roadmap](assets/diagrams/roadmap-en.svg)

- **Public readiness:** privacy, security and licensing review; prepare a sanitized source release.
- **Developer Preview — January 2027 (target):** publish reviewed source, architecture and development instructions.
- **Public Alpha:** clean installation, model setup, reliable core workflows and early tester feedback.
- **Public Beta:** expand Habitat, personal workspace, evaluated learning and identity portability.

Dates are targets, subject to testing and review.

## Principles

- Your identity and memories should remain yours, independent of a subscription or model provider.
- Local processing is preferred; cloud delegation should be optional and receive only authorized, task-relevant context.
- Learning should be evaluated through observable results, not simulated progress.
- Computer actions should respect permissions, user control and verification.
- We do not claim machine consciousness or subjective experience.

## Downloads

There is nothing to download yet. When builds appear, they will be published only in the releases of this repository. Channels, file checks and the release process are described in [Releases and updates](docs/RELEASES.md).

## Follow the project

This repository is the public home of SEVER before its source release. There is no downloadable build or email waitlist yet.

- **Star** the repository if you are interested.
- **Watch** releases and announcements to follow development.
- Follow future demonstrations, technical experiments and release updates here.

A free Community edition and optional PRO extensions are planned. Voluntary project support will be introduced when payment infrastructure is ready. Core data ownership and export should not depend on payment.

## Origins

SEVER builds on [App_JarvisIsland](https://github.com/Sansay411/App_JarvisIsland) by Sansay411 (MIT). We gratefully acknowledge the original project. Source and third-party license notices will accompany the reviewed code release. This announcement repository does not yet contain the application source.

---

<div align="center">

<img src="assets/brand/sever-icon.png" alt="SEVER mascot, Living Core" width="112">

**Local-first. Personal. Yours.**

</div>
