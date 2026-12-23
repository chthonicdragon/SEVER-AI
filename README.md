<div align="center">

<img src="assets/brand/sever-banner.png" alt="SEVER — Personal AI Operating Environment" width="100%">

# SEVER

### Personal AI Operating Environment

**Don't just use AI. Grow your own.**

A local-first personal AI with a persistent identity, evolving capabilities, computer interaction and its own digital habitat.

![Status](https://img.shields.io/badge/status-in%20development-66758b)
![Platform](https://img.shields.io/badge/platform-Windows-4477aa)
![Preview](https://img.shields.io/badge/developer%20preview-January%202027-66758b)

English · [Русский](README.ru.md)

</div>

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

## How it fits together

```mermaid
flowchart TD
    U[User] <--> I[Voice · Desktop · Personal space]
    I <--> R[Shared agent runtime]
    R <--> M[Local models / optional cloud providers]
    R <--> W[Perception · Planning · Tools · Verification]
    R <--> P[Private identity and memory]
    W --> E[Experience and evaluation]
    E --> P
    R <--> H[SeverPC / Habitat]
```

This is a conceptual architecture, not a claim that every component is production-ready.

## Development status

The private development build includes a Rust/Tauri desktop runtime, React interface, local model integration, voice pipeline, computer-use tools, persistent memory and experimental cognitive mechanisms. Reliability, performance and integration are still being tested on Windows.

Current work focuses on grounded reasoning, safe computer actions, voice reliability, verified skill acquisition and the personal environment. Observation-based learning, self-improvement, portable identity archives and the complete Habitat experience are roadmap goals, not validated public features.

## Roadmap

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
