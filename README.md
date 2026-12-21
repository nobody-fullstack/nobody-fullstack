<div align="center">

### Nobody — backend, full-stack and applied ML

[Portfolio site](https://nobody-fullstack.codeberg.page/) · [Codeberg](https://codeberg.org/nobody-fullstack) · [GitHub](https://github.com/nobody-fullstack)

</div>

### About

I build **and review** backend, full-stack and applied-ML systems: APIs, data
models, background workers, real-time features and the interfaces around them.
I like taking an existing codebase, finding the failure mode, writing the test
that reproduces it and leaving a smaller correct patch.

Open to **code review / backend / full-stack / applied ML** roles.

**Portfolio note:** these repositories are curated snapshots prepared for review.
Some are recent lab work; the original private history is not included.

### Selected work — six systems, explained end to end

| Project | What it is | Stack |
|---|---|---|
| **[Handwriting AI](https://github.com/nobody-fullstack/handwriting-ai)** | 41-class uppercase symbol model with public weights, dataset, audit and a browser demo. 99.98% training top-1 and 99.88% on an 820-image control sample; symbol-level, not whole-word accuracy. | Python · TensorFlow · ONNX · FastAPI |
| **[Exam Form Reader](https://github.com/nobody-fullstack/form-reader)** | Cell detection, per-symbol classification with the public handwriting model and a separate context layer. [Review guide](https://github.com/nobody-fullstack/form-reader/blob/main/REVIEW.md). | Python · OpenCV · FastAPI · CNN |
| **[Dataset Doctor](https://github.com/nobody-fullstack/dataset-doctor)** | Pre-training dataset audit for corruption, exact/near duplicates, class balance and split leakage; includes the 186k-image handwriting audit. | Python · data quality |
| **[Methodical Assistant](https://github.com/nobody-fullstack/metod-pomoshnik-case-study)** | Product case study: lessons, whiteboard, OCR checking and CRM. The source is private; the public page documents architecture, trade-offs and limits. | FastAPI · PostgreSQL · React |
| **[Excalidraw tombstone case](https://github.com/nobody-fullstack/excalidraw-tombstone-case)** | Code review and patch for a collaboration bug where a remote deletion could be discarded by `reconcileElements`. Reproduction, root cause, smallest correct patch and regression test. [Review guide](https://github.com/nobody-fullstack/excalidraw-tombstone-case/blob/main/REVIEW.md). | TypeScript · Excalidraw · WebSocket |
| **[Ledger Service](https://github.com/nobody-fullstack/ledger-service)** | Double-entry ledger in integer minor units: derived balances, zero-sum entries, atomic transfers and `Idempotency-Key` replay protection. [Review guide](https://github.com/nobody-fullstack/ledger-service/blob/main/REVIEW.md). | Python · FastAPI · SQLite · Idempotency |

Additional experiments are kept private; the six above are the review-ready set.

### Code review & maintenance

I work on code that already exists. The output is a maintainer-ready comment,
a failing test and a proposed patch — not a rewrite. The loop is deliberately
small:

1. **Reproduce** the failure with the smallest input that shows it.
2. **Map** the transaction, lease, retry or time boundary around it.
3. **Patch** the smallest correct surface; no unrelated rewrite.
4. **Verify** with a regression test, the full suite and the real command path.
5. **Hand off** the cause, the patch, remaining limits and the next check.

Recent review work is visible in public Codeberg/GitHub activity. The review
page describes the method; the fixes themselves stay in the repositories where
they belong.

### Open-source

- **Merged:** [rypel/tool#1](https://codeberg.org/rypel/tool/pulls/1) — exit non-zero when `uv python pin` fails. Maintainer: *"the fix is fine and catches a valid scenario."*
- **Open:** [gotmax23/pytest-cid#1](https://codeberg.org/gotmax23/pytest-cid/pulls/1) — preserve the `defaultdict` factory when normalizing CID values.
- **Open:** [dmytrolev/pytest-golden#1](https://codeberg.org/dmytrolev/pytest-golden/pulls/1) — read and write golden files as UTF-8.
- **Open:** [epilys/sic#4](https://codeberg.org/epilys/sic/pulls/4) — let story authors deactivate their own story with a moderation-log entry (issue #1).

### Proof, not just claims

The handwriting model is not only a screenshot. The weights, dataset, audit and
evaluation are public:

- **[Evaluation, metrics and limits](https://nobody-fullstack.codeberg.page/handwriting.html)** —
  99.98% training top-1, 99.88% on an 820-image control sample, audit results
  and explicit caveats.
- **[Press kit](https://nobody-fullstack.codeberg.page/press.html)** — approved
  facts and copy-paste descriptions for external pages.
- **[Live browser demo](https://nobody3301-handwriting-demo.static.hf.space/index.html)** —
  runs locally with ONNX Runtime Web; no image is uploaded.
- **[Model card](https://huggingface.co/Nobody3301/handwriting-uppercase-cnn)** ·
  **[dataset card](https://huggingface.co/datasets/Nobody3301/handwriting-uppercase)** ·
  **[release with weights and full dataset](https://github.com/nobody-fullstack/handwriting-ai/releases/tag/v1.0.0)**.

### Toolbox

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.99-009688?logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-3-003B57?logo=sqlite&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.13-FF6F00?logo=tensorflow&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=0B1220)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

Also used in private commercial products, not represented by these public
snapshots: Java 17 / Spring Boot 3, managed PostgreSQL and Redis.

### What I care about

- **Correctness over cleverness** — DB constraints, transactions and tests before
  micro-optimisations.
- **Observable systems** — structured errors, health checks, clear logs.
- **Real-time that behaves** — reconnect, conflict resolution and idempotency are
  part of the feature, not an afterthought.
- **Readable code** — a project should be understandable six months later.

### Contact

The fastest way is a GitHub or Codeberg issue, or a message here. I am open to
remote and office roles in code review, backend-heavy engineering, full-stack
work or applied ML.
