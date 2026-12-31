<div align="center">
  <img src="assets/bug-hunter-banner.png" alt="Nobody — bug hunter, backend, full-stack and applied ML" width="100%">
  <br><br>
  <a href="https://nobody-fullstack.codeberg.page/">Portfolio</a> ·
  <a href="https://codeberg.org/nobody-fullstack">Codeberg</a> ·
  <a href="https://github.com/nobody-fullstack">GitHub</a>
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
- **Merged:** [betterlib/typescript-bridge#141](https://github.com/betterlib/typescript-bridge/pull/141) — normalize absolute file names with `.`/`..` segments so classic backends report the same paths as TypeScript 7.0/7.1, keeping a leading `//` on POSIX (fixes #38; merged as `50c8df2` on 2026-12-25).
- **Merged:** [gfazioli/mantine-clock#89](https://github.com/gfazioli/mantine-clock/pull/89) — read wall-clock `value`, sector and arc strings in the clock's `timezone` instead of the reader's zone, including DST change days (fixes #80; merged as `c6b59ec` on 2026-12-25).
- **Merged:** [IT-Top-Software/ITtop-journal-api-doc#27](https://codeberg.org/IT-Top-Software/ITtop-journal-api-doc/pulls/27) — validate Bearer auth and GET/POST methods, normalise trailing slashes, echo Origin for proxied CORS and mark login mock fallbacks with status 203 and `x-mock-fallback` (fixes #23; merged as `e80964c` on 2026-12-26).
- **Merged:** [shipth-is/cli#333](https://github.com/shipth-is/cli/pull/333) — suggest the game's iOS bundle ID or Godot package name for Android only when Android accepts it, fall back to `com.shipthis.game` + the short game ID, reject `com.example.` names and warn the name can't change after publishing to Google Play (fixes #332; merged as `bc186d7` on 2026-12-26).
- **Merged:** [shipth-is/cli#334](https://github.com/shipth-is/cli/pull/334) — accept a Google Cloud service account JSON key file directly and wrap it as `privateKey.json` for `game android apiKey import`, uploading ZIPs unchanged (part of #328; merged as `fef400b` on 2026-12-26).
- **Merged:** [guessit-io/guessit#1095](https://github.com/guessit-io/guessit/pull/1095) — keep a `rules_builder` given to `GuessItApi.configure()` after a first call instead of falling back to the default builder, until `reset()` or another builder replaces it (fixes #1029; merged as `e0eaa1f` on 2026-12-26).
- **Merged:** [nrjdalal/smart-registry#31](https://github.com/nrjdalal/smart-registry/pull/31) — cut the folder of each tsconfig alias except one inside `@/` (`@/components/*`) or one named after its folder (`@features/*`), so a folder's own alias no longer strips targets and imports or breaks `registryDependencies` files (fixes #25; merged as `6a26d79` on 2026-12-27).
- **Merged:** [gfazioli/mantine-text-animate#66](https://github.com/gfazioli/mantine-text-animate/pull/66) — show the final `NumberTicker` value at once under `prefers-reduced-motion`, including when `animate` turns true after mount or `value` changes (fixes #60; merged as `8d74ee5` on 2026-12-28).
- **Merged:** [gfazioli/mantine-text-animate#67](https://github.com/gfazioli/mantine-text-animate/pull/67) — fire `onAnimationComplete` on mount under `prefers-reduced-motion` when `TextAnimate` starts with `animate="in"` or `"out"`, since the ref began at the initial direction and the disabled CSS animation never fired `onAnimationEnd` (fixes #62; merged as `16d67bb` on 2026-12-28).
- **Merged:** [gfazioli/mantine-text-animate#68](https://github.com/gfazioli/mantine-text-animate/pull/68) — cancel the RotatingText enter/exit animation under `prefers-reduced-motion: reduce`: the reduced-motion rule now matches the specificity of the animation rules it overrides and uses `animation: none !important` (fixes #61; merged as `eb6aaf3` on 2026-12-28).
- **Merged:** [gfazioli/mantine-text-animate#64](https://github.com/gfazioli/mantine-text-animate/pull/69) — keep the leaving `RotatingText` word in the same CSS grid cell as the entering one, so a long word is not clipped to the next word's width while it animates out (fixes #64; merged as `fd71610` on 2026-12-28).
- **Merged:** [chrisvel/tududi#2197](https://github.com/chrisvel/tududi/pull/2197) — ignore stale responses in global search so an older query cannot overwrite the latest results (fixes #2196; merged as `d69dc95` on 2026-12-29).
- **Merged:** [gfazioli/mantine-text-animate#63](https://github.com/gfazioli/mantine-text-animate/pull/70) - keep the characters of a word in one inline-block group when `TextAnimate` splits text with `by="character"`, so lines break between words instead of inside a word while CJK text, long words and URLs still wrap (fixes #63; merged as `b5da88d` on 2026-12-29).
- **Merged:** [nrjdalal/smart-registry#35](https://github.com/nrjdalal/smart-registry/pull/35) — skip import-regex matches that start in a comment, string or template and resume after that text, so an import below a comment holding the word `import` keeps its package and its `missing-import` check (fixes #24; merged as `666e2b8` on 2026-12-29).
- **Merged:** [btrdotgroup/medplum-patient-portal#201](https://github.com/btrdotgroup/medplum-patient-portal/pull/201) — show the general message instead of Medplum's raw failure text when an answer is not a FHIR `OperationOutcome`, keeping Medplum's own refusals (fixes #200; merged as `a3014c5` on 2026-12-30).
- **Merged:** [chetanbasuray/shorol#231](https://github.com/chetanbasuray/shorol/pull/231) — keep flags set on a child builder (`unicodeProperty()` adds `u`) when composing groups, lookarounds, `or()` and `oneOf()` (fixes #200; merged as `6fc021a` on 2026-12-30).
- **Open:** [gotmax23/pytest-cid#1](https://codeberg.org/gotmax23/pytest-cid/pulls/1) — preserve the `defaultdict` factory when normalizing CID values.
- **Open:** [dmytrolev/pytest-golden#1](https://codeberg.org/dmytrolev/pytest-golden/pulls/1) — read and write golden files as UTF-8.
- **Open:** [louisnw01/lightweight-charts-python#584](https://github.com/louisnw01/lightweight-charts-python/pull/584) — unit-aware datetime conversion for pandas 3 (fixes #582; same root cause as #576, #581 and #583).
- **Open:** [legalize-dev/legalize-pipeline#219](https://github.com/legalize-dev/legalize-pipeline/pull/219) — classify Austrian laws from the current Norm header, not the first superseded header.
- **Open:** [legalize-dev/legalize-pipeline#220](https://github.com/legalize-dev/legalize-pipeline/pull/220) — render Argentine InfoLEG tables via the shared renderer (newline folding, colspan/rowspan).
- **Open:** [dask/dask#12925](https://github.com/dask/dask/pull/12925) - stop integer overflow in grouped `var`/`std`/`cov`/`corr` on integer columns (fixes #12921).
- **Open:** [FormidableLabs/groqd#406](https://github.com/FormidableLabs/groqd/pull/406) — keep a plain-projection branch's selected fields in `conditionalByType` when a sibling branch declares a validation parser (fixes #400).
- **Open:** [dmware-net/bunlet#32](https://github.com/dmware-net/bunlet/pull/32) — honor `filter.url` and path-segment boundaries in `session.cookies.get()` so `/api` no longer matches `/apiv2` (fixes #30).
- **Open:** [toss/fixture-kit#31](https://github.com/toss/fixture-kit/pull/31) — resolve a symlinked or junctioned source directory before copying so `Fixture.fromDirectory()` copies its target instead of failing (fixes #30).
- **Open:** [samlaycock/nookjs#402](https://github.com/samlaycock/nookjs/pull/402) — queue concurrent `next()`/`throw()`/`return()` requests on async generators in call order instead of rejecting with "Generator is already executing" (fixes #300).
- **Open:** [meridianlabs-ai/inspect_viz#121](https://github.com/meridianlabs-ai/inspect_viz/pull/121) — aggregate the highlight predicate on grouped/aggregated mark queries so a selection on a non-grouped column highlights the matching groups instead of failing with a GROUP BY error (fixes #80).
- **Open:** [dash0hq/opentelemetry-python-distribution#251](https://github.com/dash0hq/opentelemetry-python-distribution/pull/251) — accept legacy dotted environment marker variable names (`os.name`, `sys.platform`, …) in the vendored requirement marker parser, mapping them to the modern underscore names like `packaging` (fixes #200).
- **Open:** [dash0hq/opentelemetry-python-distribution#252](https://github.com/dash0hq/opentelemetry-python-distribution/pull/252) — accept a parenthesized version specifier such as `botocore (<1.45.0,>=1.44.13)` in the vendored requirement parser so the dependency-conflict check runs instead of warning and skipping it (fixes #178).
- **Open:** [dash0hq/opentelemetry-python-distribution#253](https://github.com/dash0hq/opentelemetry-python-distribution/pull/253) — take the `~=` release prefix from the release segments instead of splitting on `a`/`b`/`c`/`r`, so `~=1.0pre1`, `~=1.0.0c3` and `~=1.0r1` match what `packaging` accepts instead of raising `InvalidVersion` and deactivating auto-instrumentation (fixes #177).
- **Open:** [tokibito/django-tasks-cloud-tasks#59](https://github.com/tokibito/django-tasks-cloud-tasks/pull/59) — make `verify_cloud_tasks_oidc()` use the task backend's OIDC audience and fail closed when no audience is configured (fixes #50).
- **Open:** [wok/wok#13](https://codeberg.org/wok/wok/pulls/13) — skip uninitialized and broken nested submodules in `Repo.open()` and stop `wok update` from detaching already-initialized submodules (fixes #12).
- **Open:** [enscribejs/enscribe#956](https://github.com/enscribejs/enscribe/pull/956) — keep a Quarto project's root `_metadata.yml` to documents in the project folder, so subfolder documents no longer import metadata Quarto would not give them (fixes #955).
- **Open:** [AhmedNAgy25/analysor#74](https://github.com/AhmedNAgy25/analysor/pull/74) - detect and redact GitHub App, user and refresh tokens (`ghs_`, `ghu_`, `ghr_`) in the secret scan, and redact a token value under an ordinary query-parameter name instead of leaving it in `queryString` and the URL (fixes #50).
- **Open:** [ML-KULeuven/deeplog#20](https://github.com/ML-KULeuven/deeplog/pull/20) — parenthesise a compound operand of a unary operator in the formula text printer so `not (a_boolean or b_boolean)` round-trips instead of parsing as `(not a_boolean) or b_boolean` (fixes #10).
- **Open:** [software-mansion/tsover#79](https://github.com/software-mansion/tsover/pull/79) — load `lib.tsover.d.ts` after the default and explicit `lib` branches rejoin so `TsoverEnabled` stays true without an explicit `lib` option (fixes #50).
- **Open:** [ML-KULeuven/deeplog#22](https://github.com/ML-KULeuven/deeplog/pull/22) — reject a repeated value in a symbolic domain, so `Domain.of(["a", "a"])` raises `ValueError` instead of making `forall(X): =(X,a)_boolean` false (fixes #15).
- **Open:** [tokibito/django-tasks-cloud-tasks#60](https://github.com/tokibito/django-tasks-cloud-tasks/pull/60) — send `task_started` and `task_finished` with the class of the backend named in the payload instead of always `CloudTasksBackend`, so receivers connected with `sender=MyBackend` get them too (fixes #54).
- **Open:** [dpla/dpla-frontend#1711](https://github.com/dpla/dpla-frontend/pull/1711) — read and parse the `/api/thumbnail-error` JSON body in the route with Next's body parser off, so malformed JSON returns the route's own 400 instead of a framework parser error raised before the handler runs (fixes #1709).
- **Open:** [tokibito/django-tasks-cloud-tasks#61](https://github.com/tokibito/django-tasks-cloud-tasks/pull/61) — read `takes_context` from the imported task instead of the payload, so a task enqueued before a deploy that changed its signature no longer runs without (or with) a `TaskContext` and fails with `TypeError` on every retry (fixes #55).
- **Open:** [ML-KULeuven/deeplog#23](https://github.com/ML-KULeuven/deeplog/pull/23) — keep separators inside quoted atoms when splitting a clause: `str_to_rule` and `str_to_rules` no longer split `,`, `;` or `:-` inside single or double quotes, and a clause that holds its functor twice raises a `ValueError` that names the clause (fixes #11).
- **Open:** [ML-KULeuven/deeplog#24](https://github.com/ML-KULeuven/deeplog/pull/24) — skip Prolog `%` and `/* ... */` comments when splitting clauses: `str_to_rules` no longer reads a comment into the next clause or splits on punctuation inside it, a comment marker inside quoted text stays text, and an unclosed block comment raises `ValueError` (fixes #5).
- **Open:** [ML-KULeuven/deeplog#25](https://github.com/ML-KULeuven/deeplog/pull/25) - give two ground disjunctions over one predicate their own binders: `d(1); d(2).` and `d(3); d(4).` no longer collide in compilation, and their choices stay independent (fixes #9).
- **Open:** [tokibito/django-tasks-cloud-tasks#62](https://github.com/tokibito/django-tasks-cloud-tasks/pull/62) — answer a failed OIDC verification with a fixed `401` reason and an unexpected executor error with a fixed `500` message instead of the verifier's text or `str(e)`; the full verifier message and issuer stay in the log (fixes #52).
- **Open:** [ML-KULeuven/deeplog#26](https://github.com/ML-KULeuven/deeplog/pull/26) — split `to_dict` entries with one `unbind`: backward through an `N`-symbol output is now linear in `N` instead of building one selection node per symbol (fixes #17).
- **Open:** [ML-KULeuven/deeplog#27](https://github.com/ML-KULeuven/deeplog/pull/27) — return an empty module from `to_module({})` instead of letting Klay crash the interpreter with a segmentation fault (fixes #8).
- **Open:** [tokibito/django-tasks-cloud-tasks#63](https://github.com/tokibito/django-tasks-cloud-tasks/pull/63) — reuse one HTTP session and cache Google's signing certificates for the `max-age` of their `Cache-Control` header instead of downloading them on every OIDC verification (fixes #49).
- **Open:** [tokibito/django-tasks-cloud-tasks#64](https://github.com/tokibito/django-tasks-cloud-tasks/pull/64) — raise the build requirement to `setuptools>=77`, the first release that reads the PEP 639 `license` and `license-files` metadata in `pyproject.toml`, instead of declaring `setuptools>=61.0` (fixes #56).
- **Open:** [tokibito/django-tasks-cloud-tasks#51](https://github.com/tokibito/django-tasks-cloud-tasks/pull/65) — log the cause, task id, path and Cloud Tasks headers on the execute endpoint's invalid-JSON, auth-failure and executor-error paths, keeping argument values out (fixes #51).
- **Open:** [tokibito/django-tasks-cloud-tasks#13](https://github.com/tokibito/django-tasks-cloud-tasks/pull/66) — name each Cloud Task after its task id and log the enqueued task with the id, path, queue and Cloud Tasks name (fixes #13).
- **Open:** [tokibito/django-tasks-cloud-tasks#48](https://github.com/tokibito/django-tasks-cloud-tasks/pull/67) — require the OIDC token to be issued to the expected service account with a verified email, refusing any other Google-signed token for the audience (fixes #48).
- **Open:** [tokibito/django-tasks-cloud-tasks#14](https://github.com/tokibito/django-tasks-cloud-tasks/pull/68) — count Cloud Tasks retries in context.attempt, recording one unknown worker id per earlier attempt so a retried task sees the attempt number instead of always 1 (fixes #14).
- **Open:** [dpla/dpla-frontend#1712](https://github.com/dpla/dpla-frontend/pull/1712) — look up a local markdown route with optional chaining, so `/local/markdown` returns its 404 on locals without a `routes` key (wisconsin, florida, nwdh, njde) instead of throwing a 500 (fixes #1706).
- **Open:** [dash0hq/opentelemetry-python-distribution#254](https://github.com/dash0hq/opentelemetry-python-distribution/pull/254) — strip whitespace from `DASH0_OTEL_COLLECTOR_BASE_URL` in the gate and before writing `OTEL_EXPORTER_OTLP_ENDPOINT`, count a blank value as unset and warn when it has no scheme, so padded values get their per-signal port rewrite instead of failing every export (fixes #188).
- **Open:** [dash0hq/opentelemetry-python-distribution#190](https://github.com/dash0hq/opentelemetry-python-distribution/pull/255) — log the unsupported-protocol fallback warning only for signals whose exporter variable is unset, so an explicit `OTEL_TRACES_EXPORTER=otlp` is no longer announced as defaulted after `OTEL_EXPORTER_OTLP_PROTOCOL=http/json` (fixes #190).
- **Open:** [dash0hq/opentelemetry-python-distribution#201](https://github.com/dash0hq/opentelemetry-python-distribution/pull/256) — reject local version labels on ordered comparison and compatible release specifiers in the vendored specifier parser, matching `packaging` (fixes #201).
- **Open:** [aiortc/aiortc#1564](https://github.com/aiortc/aiortc/pull/1567) — treat an H.264 frame as a keyframe only when its data starts at a NAL boundary and its first slice is an IDR slice that starts the picture (`first_mb_in_slice` 0), so a keyframe whose first packets were lost is dropped and a PLI is sent instead of decoding a partial picture (fixes #1564).
- **Open:** [stylus/stylus#2596](https://github.com/stylus/stylus/pull/2966) — stop a `return` inside an `if`/`else` block or `for`/`each` loop of a function called for its declarations, so later statements are not run and declarations after the return are not emitted (fixes #2596).
- **Open:** [nrjdalal/smart-registry#34](https://github.com/nrjdalal/smart-registry/pull/40) — keep `clsx` and `tailwind-merge` when an item keeps its own utils file such as `utils/cn.ts`, dropping them only when the utils filter actually leaves a utils file out (fixes #34).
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

<div align="center"><sub>EX NIHILO · NOSCE TE IPSUM</sub></div>

