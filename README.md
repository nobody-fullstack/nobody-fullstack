<div align="center">
  <img src="assets/bug-hunter-banner.png" alt="Nobody — bug hunter, backend, full-stack and applied ML" width="100%">
  <br><br>
  <a href="https://nobody-fullstack.codeberg.page/">Portfolio</a> ·
  <a href="https://codeberg.org/nobody-fullstack">Codeberg</a> ·
  <a href="https://github.com/nobody-fullstack">GitHub</a>
  <br><br>
  <sub><code>01001110 01001111 01000010 01001111 01000100 01011001</code></sub>
  <br><br>
  <sub><b>English</b> · <a href="README.ru.md">Русский</a></sub>
</div>

### About

<img align="right" width="150" src="assets/bug-hunter-avatar.gif" alt="Cicada detective inspecting a bug">

I build **and review** backend, full-stack and applied-ML systems: APIs, data
models, background workers, real-time features and the interfaces around them.
I like taking an existing codebase, finding the failure mode, writing the test
that reproduces it and leaving a smaller correct patch.

Open to **code review / backend / full-stack / applied ML** roles.

**Portfolio note:** these repositories are curated snapshots prepared for review.
Some are recent lab work; the original private history is not included.

### Field record

<div align="center">
  <img src="assets/profile-stats.svg" alt="Nobody — case file: 8 merged fixes, 29 open PRs, 39 public repositories, Python 92.4% of original code" width="100%">
</div>

### Projects

<div align="center">
  <a href="https://github.com/nobody-fullstack/handwriting-ai"><img src="https://img.shields.io/badge/Handwriting_AI-Python_%C2%B7_CNN_%C2%B7_ONNX-155e75?style=for-the-badge&amp;labelColor=0b1220" alt="Handwriting AI"></a>
  <a href="https://github.com/nobody-fullstack/form-reader"><img src="https://img.shields.io/badge/Exam_Form_Reader-OpenCV_%C2%B7_FastAPI-0f766e?style=for-the-badge&amp;labelColor=0b1220" alt="Exam Form Reader"></a>
  <a href="https://github.com/nobody-fullstack/dataset-doctor"><img src="https://img.shields.io/badge/Dataset_Doctor-data_audit-4338ca?style=for-the-badge&amp;labelColor=0b1220" alt="Dataset Doctor"></a>
  <a href="https://github.com/nobody-fullstack/metod-pomoshnik-case-study"><img src="https://img.shields.io/badge/Methodical_Assistant-FastAPI_%C2%B7_React-92400e?style=for-the-badge&amp;labelColor=0b1220" alt="Methodical Assistant"></a>
  <a href="https://github.com/nobody-fullstack/excalidraw-tombstone-case"><img src="https://img.shields.io/badge/Excalidraw_Tombstone-TypeScript_%C2%B7_CR-1d4ed8?style=for-the-badge&amp;labelColor=0b1220" alt="Excalidraw tombstone case"></a>
  <a href="https://github.com/nobody-fullstack/ledger-service"><img src="https://img.shields.io/badge/Ledger_Service-FastAPI_%C2%B7_SQLite-0e7490?style=for-the-badge&amp;labelColor=0b1220" alt="Ledger Service"></a>
  <a href="https://github.com/nobody-fullstack/opencode-goal-loop"><img src="https://img.shields.io/badge/opencode--goal--loop-OpenCode_skill-475569?style=for-the-badge&amp;labelColor=0b1220" alt="opencode-goal-loop"></a>
</div>

### Cipher

<div align="center">
  <img src="assets/case-seal.png" alt="Case file seal — NOBODY, bug hunter, SHA-256 fingerprint" width="210">
  <br>
  <sub><code>CASE FILE № 3301 · SHA-256(NOBODY) A68062F1…20CF0499</code></sub>
</div>

All values below are derived from **NOBODY** — the key is `CICADA` where a key is needed:

| Encoding / checksum | Value |
|---|---|
| ROT13 | `ABOBQL` |
| Hex | `4E 4F 42 4F 44 59` |
| Base64 | `Tk9CT0RZ` |
| Vigenère, key `CICADA` | `PWDOGY` |
| SHA-256 | `A68062F152DCF94A55741625EC5B289BDB87AFF6E5C8F2E2652DE45120CF0499` |

`3301` is a signature, not a date or an abbreviation.

### Selected work — six systems

| № | System | What it is | Stack |
|---|---|---|---|
| **I** | **[Handwriting AI](https://github.com/nobody-fullstack/handwriting-ai)** | 41-class uppercase symbol model with public weights, a 186k-image dataset, audit and a browser demo. **99.98% training top-1**, **99.88% on an 820-image control sample**; symbol-level, not whole-word. [Proof](https://nobody-fullstack.codeberg.page/handwriting.html). | Python · TensorFlow · ONNX · FastAPI |
| **II** | **[Exam Form Reader](https://github.com/nobody-fullstack/form-reader)** | Cell detection, per-symbol classification with the public handwriting model and a separate context layer. The word-level decision is separated from the symbol model. [Review guide](https://github.com/nobody-fullstack/form-reader/blob/main/REVIEW.md). | Python · OpenCV · FastAPI · CNN |
| **III** | **[Dataset Doctor](https://github.com/nobody-fullstack/dataset-doctor)** | Pre-training audit for corruption, exact/near duplicates, class balance and split leakage. Includes the public 186k-image handwriting audit. [Report](https://github.com/nobody-fullstack/dataset-doctor/blob/main/examples/handwriting-audit.md). | Python · data quality · audit |
| **IV** | **[Methodical Assistant](https://github.com/nobody-fullstack/metod-pomoshnik-case-study)** | Product case study: lessons, whiteboard, OCR checking and CRM. The source is private; the public page documents architecture, trade-offs and limits. | FastAPI · PostgreSQL · React |
| **V** | **[Excalidraw tombstone case](https://github.com/nobody-fullstack/excalidraw-tombstone-case)** | Code review and patch for a collaboration bug where a remote deletion could be discarded by `reconcileElements`. Reproduction, smallest correct patch and regression test. [Review guide](https://github.com/nobody-fullstack/excalidraw-tombstone-case/blob/main/REVIEW.md). | TypeScript · Excalidraw · WebSocket |
| **VI** | **[Ledger Service](https://github.com/nobody-fullstack/ledger-service)** | Double-entry ledger in integer minor units: derived balances, zero-sum entries, atomic transfers and `Idempotency-Key` replay protection. [Review guide](https://github.com/nobody-fullstack/ledger-service/blob/main/REVIEW.md). | Python · FastAPI · SQLite · idempotency |

Additional experiments are kept private; the six above are the review-ready set.

### Open-source

- **Merged:** [rypel/tool#1](https://codeberg.org/rypel/tool/pulls/1) — exit non-zero when `uv python pin` fails. Maintainer: *"the fix is fine and catches a valid scenario."*
- **Merged:** [xianyu-sheng/SmartBench#85](https://github.com/xianyu-sheng/SmartBench/pull/85) — accept branch-exclusive cleanup registrations that jointly cover every path to a use in the resource lifecycle analyzer (fixes #80; merged as `46b8cab` on 2026-12-24).
- **Merged:** [feder-observatory/stellarphot#812](https://github.com/feder-observatory/stellarphot/pull/812) — clip catalog queries by frame with a WCS, and require a frame shape instead of failing with TypeError (fixes #528; merged as `dd3aeb0` on 2026-12-24).
- **Merged:** [shipth-is/cli#331](https://github.com/shipth-is/cli/pull/331) — keep `--gameId` from rewriting another game's `shipthis.json` or suggesting the local Godot project's package name / bundle ID (fixes #330; merged as `159c3e8` on 2026-12-24).
- **Merged:** [exmergo/dex#2061](https://github.com/exmergo/dex/pull/2061) — cancel a BigQuery query job and book its spend when a timeout, interrupt or dropped connection stops the wait, instead of recording the statement as free (fixes #2060; merged as `72b07fb` on 2026-12-24).
- **Merged:** [TC6IDM/Multi-MP3#267](https://github.com/TC6IDM/Multi-MP3/pull/267) — write job history through a temp file and atomic replace under a write lock, keep corrupt files as `jobs.json.bad`, cap history at 200 jobs and load it once at startup (fixes #150; merged as `9caa449` on 2026-12-24).
- **Merged:** [awslabs/stickler#853](https://github.com/awslabs/stickler/pull/853) — record rows that fail to parse or validate in `evaluate_dataframe()` as document failures like `update()`, instead of dropping them silently from metrics (fixes #851; merged as `e585a64` on 2026-12-24).
- **Merged:** [VirInvictus/bindery-cli#268](https://github.com/VirInvictus/bindery-cli/pull/268) — keep the atomic-replace temp name within NAME_MAX for long EPUB filenames: a 244-byte book name plus `.bindery.tmp` exceeded 255 bytes and failed with Errno 36, so long-named books now use a short hashed `.bindery-<digest>.tmp` in the same directory (fixes #266; merged as `df3fca0` on 2026-12-24).
- **Open:** [gotmax23/pytest-cid#1](https://codeberg.org/gotmax23/pytest-cid/pulls/1) — preserve the `defaultdict` factory when normalizing CID values.
- **Open:** [dmytrolev/pytest-golden#1](https://codeberg.org/dmytrolev/pytest-golden/pulls/1) — read and write golden files as UTF-8.
- **Open:** [epilys/sic#4](https://codeberg.org/epilys/sic/pulls/4) — let story authors deactivate their own story with a moderation-log entry (issue #1).
- **Open:** [epilys/sic#5](https://codeberg.org/epilys/sic/pulls/5) — stamp `data-option-name` on tag parent options inside `<optgroup>`s so the wasm tag input initialises and updates the parents field when editing a tag (issue #3).
- **Open:** [IT-Top-Software/ITtop-journal-api-doc#27](https://codeberg.org/IT-Top-Software/ITtop-journal-api-doc/pulls/27) — validate Bearer auth and GET/POST methods, normalise trailing slashes, echo Origin for proxied CORS and mark login mock fallbacks with status 203 and `x-mock-fallback` (fixes #23).
- **Open:** [louisnw01/lightweight-charts-python#584](https://github.com/louisnw01/lightweight-charts-python/pull/584) — unit-aware datetime conversion for pandas 3 (fixes #582; same root cause as #576, #581 and #583).
- **Open:** [legalize-dev/legalize-pipeline#219](https://github.com/legalize-dev/legalize-pipeline/pull/219) — classify Austrian laws from the current Norm header, not the first superseded header.
- **Open:** [legalize-dev/legalize-pipeline#220](https://github.com/legalize-dev/legalize-pipeline/pull/220) — render Argentine InfoLEG tables via the shared renderer (newline folding, colspan/rowspan).
- **Open:** [chrisvel/tududi#2197](https://github.com/chrisvel/tududi/pull/2197) — ignore stale responses in global search so an older query cannot overwrite the latest results (fixes #2196).
- **Open:** [shipth-is/cli#333](https://github.com/shipth-is/cli/pull/333) - suggest the game's iOS bundle ID or Godot package name for Android only when Android accepts it, fall back to `com.shipthis.game` + the short game ID, reject `com.example.` names and warn the name can't change after publishing to Google Play (fixes #332).
- **Open:** [shipth-is/cli#334](https://github.com/shipth-is/cli/pull/334) — accept the service account JSON key file directly and normalise API key ZIP imports to `privateKey.json` so the import does not hang (fixes #328).
- **Open:** [dask/dask#12925](https://github.com/dask/dask/pull/12925) - stop integer overflow in grouped `var`/`std`/`cov`/`corr` on integer columns (fixes #12921).
- **Open:** [guessit-io/guessit#1095](https://github.com/guessit-io/guessit/pull/1095) - keep a `rules_builder` given to `GuessItApi.configure()` after a first call instead of falling back to the default builder (fixes #1029).
- **Open:** [FormidableLabs/groqd#406](https://github.com/FormidableLabs/groqd/pull/406) — keep a plain-projection branch's selected fields in `conditionalByType` when a sibling branch declares a validation parser (fixes #400).
- **Open:** [betterlib/typescript-bridge#141](https://github.com/betterlib/typescript-bridge/pull/141) - normalize absolute file names with `.`/`..` segments so classic backends report the same paths as TypeScript 7.0/7.1 (fixes #38).
- **Open:** [chetanbasuray/shorol#231](https://github.com/chetanbasuray/shorol/pull/231) — keep flags set on a child builder (`unicodeProperty()` adds `u`) when composing groups, lookarounds, `or()` and `oneOf()` (fixes #200).
- **Open:** [dmware-net/bunlet#32](https://github.com/dmware-net/bunlet/pull/32) — honor `filter.url` and path-segment boundaries in `session.cookies.get()` so `/api` no longer matches `/apiv2` (fixes #30).
- **Open:** [toss/fixture-kit#31](https://github.com/toss/fixture-kit/pull/31) — resolve a symlinked or junctioned source directory before copying so `Fixture.fromDirectory()` copies its target instead of failing (fixes #30).
- **Open:** [samlaycock/nookjs#402](https://github.com/samlaycock/nookjs/pull/402) — queue concurrent `next()`/`throw()`/`return()` requests on async generators in call order instead of rejecting with "Generator is already executing" (fixes #300).
- **Open:** [gfazioli/mantine-clock#89](https://github.com/gfazioli/mantine-clock/pull/89) — read wall-clock `value`, sector and arc strings in the clock's `timezone` instead of the reader's zone (fixes #80).
- **Open:** [meridianlabs-ai/inspect_viz#121](https://github.com/meridianlabs-ai/inspect_viz/pull/121) — aggregate the highlight predicate on grouped/aggregated mark queries so a selection on a non-grouped column highlights the matching groups instead of failing with a GROUP BY error (fixes #80).
- **Open:** [dash0hq/opentelemetry-python-distribution#251](https://github.com/dash0hq/opentelemetry-python-distribution/pull/251) — accept legacy dotted environment marker variable names (`os.name`, `sys.platform`, …) in the vendored requirement marker parser, mapping them to the modern underscore names like `packaging` (fixes #200).
- **Open:** [tokibito/django-tasks-cloud-tasks#59](https://github.com/tokibito/django-tasks-cloud-tasks/pull/59) — make `verify_cloud_tasks_oidc()` use the task backend's OIDC audience and fail closed when no audience is configured (fixes #50).
- **Open:** [wok/wok#13](https://codeberg.org/wok/wok/pulls/13) — skip uninitialized and broken nested submodules in `Repo.open()` and stop `wok update` from detaching already-initialized submodules (fixes #12).
- **Open:** [cyberphone/CBOR.js#5](https://github.com/cyberphone/CBOR.js/pull/5) — add a top-level `Uint8Array` hex/base64 polyfill in `cbor.js` so byte formatting, diagnostic notation, error messages and programs importing `cbor-core` stop throwing `TypeError` on Node.js without them (fixes #4).
- **Open:** [enscribejs/enscribe#955](https://github.com/enscribejs/enscribe/pull/956) — keep a Quarto project's root `_metadata.yml` to documents in the project folder, so subfolder documents no longer import metadata Quarto would not give them (fixes #955).
- **Open:** [btrdotgroup/medplum-patient-portal#201](https://github.com/btrdotgroup/medplum-patient-portal/pull/201) — show the general message instead of Medplum's raw failure text when an answer is not a FHIR `OperationOutcome`, keeping Medplum's own refusals (fixes #200).
- **Open:** [AhmedNAgy25/analysor#74](https://github.com/AhmedNAgy25/analysor/pull/74) - detect and redact GitHub App, user and refresh tokens (`ghs_`, `ghu_`, `ghr_`) in the secret scan, and redact a token value under an ordinary query-parameter name instead of leaving it in `queryString` and the URL (fixes #50).
- **Open:** [ML-KULeuven/deeplog#20](https://github.com/ML-KULeuven/deeplog/pull/20) — parenthesise a compound operand of a unary operator in the formula text printer so `not (a_boolean or b_boolean)` round-trips instead of parsing as `(not a_boolean) or b_boolean` (fixes #10).
- **Tool:** [opencode-goal-loop](https://github.com/nobody-fullstack/opencode-goal-loop) — durable, bounded autonomous goal-loop skill/runner for OpenCode; community project per [anomalyco/opencode#75457](https://github.com/anomalyco/opencode/issues/75457).

### Proof, not just claims

The handwriting model is not only a screenshot. The weights, dataset, audit and
evaluation are public:

- **[Evaluation, metrics and limits](https://nobody-fullstack.codeberg.page/handwriting.html)** — 99.98% training top-1, 99.88% on an 820-image control sample, audit results and explicit caveats.
- **[Press kit](https://nobody-fullstack.codeberg.page/press.html)** — approved facts and copy-paste descriptions.
- **[Live browser demo](https://nobody3301-handwriting-demo.static.hf.space/index.html)** — runs locally with ONNX Runtime Web; no image is uploaded.
- **[Model card](https://huggingface.co/Nobody3301/handwriting-uppercase-cnn)** · **[dataset card](https://huggingface.co/datasets/Nobody3301/handwriting-uppercase)** · **[release with weights and full dataset](https://github.com/nobody-fullstack/handwriting-ai/releases/tag/v1.0.0)**.

### Toolbox

`Python` · `FastAPI` · `PostgreSQL` · `SQLite` · `React` · `TypeScript` · `TensorFlow` · `OpenCV` · `ONNX` · `Docker`

Also used in private commercial products, not represented by these public
snapshots: Java 17 / Spring Boot 3, managed PostgreSQL and Redis.

### What I care about

- **Correctness over cleverness** — DB constraints, transactions and tests before micro-optimisations.
- **Observable systems** — structured errors, health checks, clear logs.
- **Real-time that behaves** — reconnect, conflict resolution and idempotency are part of the feature, not an afterthought.
- **Readable code** — a project should be understandable six months later.

### Contact

The fastest way is a GitHub or Codeberg issue, or a message here. Open to remote
and office roles in code review, backend-heavy engineering, full-stack work or
applied ML.

<div align="center"><sub>EX NIHILO · NOSCE TE IPSUM · 3301</sub></div>

