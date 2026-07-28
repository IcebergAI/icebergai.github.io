---
# The theme renders this as both the <title> (as "<title> - IcebergAI") and an <h1>.
# "IcebergAI" would give a stuttering "IcebergAI - IcebergAI" tab, and omitting it
# falls back to the filename ("Index"), so use the tagline: it reads well in a tab
# and as a search result. site.css hides the <h1> visually — the hero wordmark is
# the visible title — but keeps it in the accessibility tree.
title: AI-native security tooling
hide:
  - navigation
  - toc
---

<div class="iceberg-hero" markdown>

<img class="hero-wordmark" src="assets/icebergai-horizontal.svg" alt="IcebergAI">

<p class="eyebrow">AI-native security tooling</p>

<p class="tagline" markdown>
Most of the threat sits below the surface.
</p>

<p class="hero-sub" markdown>
Security tooling where AI isn't bolted on — it's a first-class citizen in the
design, the workflow, and the output. The work spans threat intelligence,
incident response, and the tooling that makes both faster and sharper for the
analysts and engineers who rely on them.
</p>

<div class="hero-cta" markdown>
[Explore the projects](#projects){ .md-button .md-button--primary }
[View on GitHub](https://github.com/IcebergAI){ .md-button }
</div>

</div>

## What we build

The name is the thesis: what's visible is a fraction of what's there. Our tools are
built to surface the rest — structured intelligence products that reach the people who
actually consume them, exercises that rehearse the incident before it's real, and the
reusable agent skills the rest of it is built on.

Every project is API-first, server-rendered, security-hardened by default, and shares
one design system.

## Projects { #projects }

<div class="grid cards project-cards" markdown>

-   :material-crosshairs-gps: __IcebergCTI__ <span class="pill pill--wip">In development</span>

    ---

    A cyber threat intelligence authoring and dissemination platform: structure, write,
    and share intelligence products built for the people who actually consume them —
    notebook-based collection, structured report authoring, requirement-aligned
    dissemination.

-   :material-chess-rook: __IcebergTTX__ <span class="pill pill--live">Shipping</span>

    ---

    A cyber and business-resilience tabletop exercise platform. Branching injects, live
    participant responses over WebSocket, simulated regulator and press comms, and
    optional AI-assisted assessment.

    [:octicons-arrow-right-24: Documentation](https://icebergai.github.io/IcebergTTX/)

    [:octicons-mark-github-16: Source](https://github.com/IcebergAI/IcebergTTX)

-   :material-package-variant-closed: __IcebergSCA__ <span class="pill pill--wip">In development</span>

    ---

    Supply chain analysis for software projects. Lockfile-first dependency scanning
    across seven ecosystems, checked against OSV, with a report that never implies a
    clean result it did not earn.

    [:octicons-arrow-right-24: Documentation](https://icebergai.github.io/IcebergSCA/)

    [:octicons-mark-github-16: Source](https://github.com/IcebergAI/IcebergSCA)

-   :material-puzzle-check: __skilldeck__ <span class="pill pill--live">Shipping</span>

    ---

    Composable, agent-agnostic security and code-review skills for AI coding assistants —
    Claude, Codex, Cursor, Copilot, and Kiro. The foundation the rest is built on.

    [:octicons-mark-github-16: Source](https://github.com/IcebergAI/skilldeck)

-   :material-monitor-eye: __IcebergEBS__ <span class="pill pill--live">Shipping</span>

    ---

    A monitoring tool for Chromium, Electron, and similar extension surfaces — watching
    for risky or changing extensions before they become an incident.

    [:octicons-arrow-right-24: Documentation](https://icebergai.github.io/IcebergEBS/)

    [:octicons-mark-github-16: Source](https://github.com/IcebergAI/IcebergEBS)

</div>

## Getting involved

Each repository carries its own README, issues, and contribution notes. Start with a
project above, open an issue for anything non-trivial, and keep pull requests small and
tested. Reviews are thorough and friendly.
