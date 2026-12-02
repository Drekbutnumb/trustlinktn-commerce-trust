<div align="center">

# TrustLinkTN — Commerce Trust Platform

### Verify before you pay. Verify before you ship.

**Project showcase · Drekbutnumb**

Python 3.12 · FastAPI · PostgreSQL/pgvector · Redis/arq · Next.js 16 · Expo 57 · S3-compatible storage

[Overview](#overview) · [Engineering](#engineering-work) · [Architecture](#architecture) · [Validation](#validation)

</div>

---

![Web and mobile landing experiences in light and dark themes.](assets/landing.jpg)

*Web and mobile landing experiences in light and dark themes.*

## Overview

A cross-platform project for evidence-backed reporting and trust verification in Tunisian online commerce. It combines controlled dispute threads, a right of reply, identity linking, moderation, and access-controlled evidence handling.

This package presents the project without including its application source, credentials, private records, or executable build artifacts. Source access can be discussed separately with the project owner.

## Engineering work

| Area | Project scope |
| :--- | :--- |
| **Evidence-first reporting** | Claims and responses supported by proof, with structured thread and outcome rules. |
| **Privacy-aware views** | Private originals, moderator-confirmed masked public material, and restricted personal/buyer lookups. |
| **Evidence processing** | OCR, image hashing, embeddings, video metadata, and asynchronous processing. |
| **Web and mobile** | French, Arabic with RTL, and English experiences over the same versioned API. |
| **Commerce and community** | Verified stores, cash-on-delivery order flows, product/order conversations, and moderated communities. |

## Design challenges

### Evidence versus accusation

Represent facts, evidence states, replies, and resolutions without automated verdicts.

### Public versus private records

Use role- and context-dependent access rather than one public directory of people.

### Reliable background work

Connect persisted application events to processing through a transactional outbox and workers.

## Architecture

```mermaid
flowchart TD
    WEB[Next.js web] --> API[FastAPI]
    PHONE[Expo mobile] --> API
    API --> DB[(PostgreSQL and pgvector)]
    API --> STORE[(Evidence storage)]
    DB --> OUTBOX[Transactional outbox]
    OUTBOX --> WORKER[Background worker]
    WORKER --> ANALYSIS[OCR and analysis]
    WORKER --> DB
```

<details>
<summary><strong>Explore more of the interface</strong></summary>

### A demo store check showing evidence-based facts and report states.

![A demo store check showing evidence-based facts and report states.](assets/store-check.jpg)

A demo store check showing evidence-based facts and report states.

</details>

## Validation

The repository includes backend, web, mobile, integration, and browser-test tooling, plus a GitHub Actions workflow. The documentation review checked the implementation structure and configuration; it did not execute the full application or CI suite. Workflow definitions are evidence of configured checks, not a claim that the current branch passed them.

## Current boundaries

A final-year project demonstrated locally, not a publicly deployed service. AI assists with evidence preparation; moderators decide outcomes. The numeric trust score stays internal. The screenshots below are existing report compositions using the project’s demo presentation.

## Technologies

- Python 3.12, FastAPI, Pydantic, SQLAlchemy, asyncpg, Alembic, PostgreSQL 18/pgvector, Redis 8, and arq.
- Next.js 16.3.6, React 19, TypeScript, Tailwind CSS 4, next-intl, openapi-fetch, and generated OpenAPI types.
- Expo SDK 57, React Native 0.86, Expo Router, SecureStore, document/image pickers, notifications, and localization components.
- S3-compatible storage through boto3; SeaweedFS in local development.
- RapidOCR, optional PaddleOCR, OpenCV, Pillow, image hashing, FastEmbed, and scikit-learn.
- Argon2, JWT, cryptography, identifier normalization, keyed HMAC/encrypted-identifier workflows, and role/context authorization.
- Docker Compose, uv, pnpm, Ruff, pytest/pytest-asyncio, Vitest, Jest, Playwright, and GitHub Actions.

## Engineering skills

- Full-stack web/mobile architecture and versioned API design.
- Relational modeling, migrations, access-control rules, and identity linking.
- Transactional outbox design, job queues, asynchronous evidence processing, and object-storage workflows.
- OCR/image-processing integration and human-reviewed AI assistance.
- French/Arabic/English localization, right-to-left interfaces, and reusable client components.
- Integration/browser test organization, CI configuration, local deployment, and technical documentation.

## Technical discussion

API and data-model design, authorization, asynchronous processing, multilingual interfaces, evidence workflows, human-in-the-loop AI, test organization, and local deployment tooling.

For a technical interview, the project can be discussed through its domain model, architecture, trade-offs, failure handling, test strategy, and recorded limitations. Implementation access is a separate decision; this page does not promise public source availability.

[Project owner](https://github.com/Drekbutnumb) · [Existing project page](https://github.com/Drekbutnumb/trustlinktn) · [Presentation rights](RIGHTS.md)
