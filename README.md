<div align="center">
  <img src="assets/banner.svg" alt="Nobody — backend, full-stack and applied ML" width="100%">
  <br><br>
  <a href="https://nobody-fullstack.codeberg.page/">Portfolio site</a> ·
  <a href="https://codeberg.org/nobody-fullstack">Codeberg</a> ·
  <a href="https://github.com/nobody-fullstack">GitHub</a>
  <br><br>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-0.99-009688?logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/TensorFlow-2.13-FF6F00?logo=tensorflow&logoColor=white" alt="TensorFlow">
  <img src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=0B1220" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white" alt="TypeScript">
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

<table>
<tr>
<td width="50%" valign="top">
  <a href="https://github.com/nobody-fullstack/handwriting-ai"><img src="assets/handwriting-grid.png" alt="Handwriting AI — uppercase symbol model" width="100%"></a>
  <h3>Handwriting AI</h3>
  <p>41-class uppercase symbol model with public weights, a 186k-image dataset, audit and a browser demo. <b>99.98% training top-1</b> and <b>99.88% on an 820-image control sample</b>; symbol-level, not whole-word accuracy.</p>
  <p><code>Python</code> <code>TensorFlow</code> <code>ONNX</code> <code>FastAPI</code></p>
  <p><a href="https://github.com/nobody-fullstack/handwriting-ai">Repository ↗</a> · <a href="https://nobody-fullstack.codeberg.page/handwriting.html">Model proof ↗</a></p>
</td>
<td width="50%" valign="top">
  <a href="https://github.com/nobody-fullstack/form-reader"><img src="assets/form-reader.png" alt="Exam Form Reader — cell detection and context resolution" width="100%"></a>
  <h3>Exam Form Reader</h3>
  <p>Cell detection, per-symbol classification with the public handwriting model and a separate context layer for exam forms. The word-level decision is separated from the symbol model.</p>
  <p><code>Python</code> <code>OpenCV</code> <code>FastAPI</code> <code>CNN</code></p>
  <p><a href="https://github.com/nobody-fullstack/form-reader">Repository ↗</a> · <a href="https://github.com/nobody-fullstack/form-reader/blob/main/REVIEW.md">Review guide ↗</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <a href="https://github.com/nobody-fullstack/dataset-doctor"><img src="assets/dataset-doctor.svg" alt="Dataset Doctor — pre-training audit" width="100%"></a>
  <h3>Dataset Doctor</h3>
  <p>Pre-training audit for corruption, exact/near duplicates, class balance and split leakage. Includes the public 186k-image handwriting audit and its limits.</p>
  <p><code>Python</code> <code>data quality</code> <code>duplicates</code> <code>audit</code></p>
  <p><a href="https://github.com/nobody-fullstack/dataset-doctor">Repository ↗</a> · <a href="https://github.com/nobody-fullstack/dataset-doctor/blob/main/examples/handwriting-audit.md">Audit report ↗</a></p>
</td>
<td width="50%" valign="top">
  <a href="https://github.com/nobody-fullstack/metod-pomoshnik-case-study"><img src="assets/metod.png" alt="Methodical Assistant — product case study" width="100%"></a>
  <h3>Methodical Assistant</h3>
  <p>Product case study: lessons, whiteboard, OCR checking and CRM. The source is private; the public page documents architecture, trade-offs and limits.</p>
  <p><code>FastAPI</code> <code>PostgreSQL</code> <code>React</code> <code>product</code></p>
  <p><a href="https://github.com/nobody-fullstack/metod-pomoshnik-case-study">Case study ↗</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <a href="https://github.com/nobody-fullstack/excalidraw-tombstone-case"><img src="assets/excalidraw.svg" alt="Excalidraw tombstone case" width="100%"></a>
  <h3>Excalidraw tombstone case</h3>
  <p>Code review and patch for a collaboration bug where a remote deletion could be discarded by <code>reconcileElements</code>. Reproduction, root cause, smallest correct patch and regression test.</p>
  <p><code>TypeScript</code> <code>Excalidraw</code> <code>WebSocket</code></p>
  <p><a href="https://github.com/nobody-fullstack/excalidraw-tombstone-case">Case study ↗</a> · <a href="https://github.com/nobody-fullstack/excalidraw-tombstone-case/blob/main/REVIEW.md">Review guide ↗</a></p>
</td>
<td width="50%" valign="top">
  <a href="https://github.com/nobody-fullstack/ledger-service"><img src="assets/ledger.svg" alt="Ledger Service — double-entry invariants" width="100%"></a>
  <h3>Ledger Service</h3>
  <p>Double-entry ledger in integer minor units: derived balances, zero-sum entries, atomic transfers and <code>Idempotency-Key</code> replay protection.</p>
  <p><code>Python</code> <code>FastAPI</code> <code>SQLite</code> <code>idempotency</code></p>
  <p><a href="https://github.com/nobody-fullstack/ledger-service">Repository ↗</a> · <a href="https://github.com/nobody-fullstack/ledger-service/blob/main/REVIEW.md">Review guide ↗</a></p>
</td>
</tr>
</table>

Additional experiments are kept private; the six above are the review-ready set.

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
