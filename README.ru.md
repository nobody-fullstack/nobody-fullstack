<div align="center">
  <img src="assets/bug-hunter-banner.png" alt="Nobody — баг-хантер, backend, full-stack и applied ML" width="100%">
  <br><br>
  <a href="https://nobody-fullstack.codeberg.page/">Портфолио</a> ·
  <a href="https://codeberg.org/nobody-fullstack">Codeberg</a> ·
  <a href="https://github.com/nobody-fullstack">GitHub</a>
  <br><br>
  <sub><code>01001110 01001111 01000010 01001111 01000100 01011001</code></sub>
  <br><br>
  <sub><a href="README.md">English</a> · <b>Русский</b></sub>
</div>

### О себе

<img align="right" width="150" src="assets/bug-hunter-avatar.gif" alt="Цикада-детектив рассматривает бага">

Я разрабатываю **и ревьюю** backend-, full-stack- и applied-ML-системы: API, модели данных, фоновые воркеры, realtime-фичи и интерфейсы вокруг них. Мне нравится брать существующую кодовую базу, находить режим отказа, писать тест, который его воспроизводит, и оставлять минимальный корректный патч.

Открыт к ролям **code review / backend / full-stack / applied ML**.

**Заметка о портфолио:** эти репозитории — отобранные снимки, подготовленные для ревью. Часть — недавняя лабораторная работа; исходная приватная история не включена.

### Полевая карточка

<div align="center">
  <img src="assets/profile-stats.svg" alt="Nobody — дело: 8 смерженных фиксов, 29 открытых PR, 39 публичных репозиториев, Python 92.4% исходного кода" width="100%">
</div>

### Проекты

<div align="center">
  <a href="https://github.com/nobody-fullstack/handwriting-ai"><img src="https://img.shields.io/badge/Handwriting_AI-Python_%C2%B7_CNN_%C2%B7_ONNX-155e75?style=for-the-badge&amp;labelColor=0b1220" alt="Handwriting AI"></a>
  <a href="https://github.com/nobody-fullstack/form-reader"><img src="https://img.shields.io/badge/Exam_Form_Reader-OpenCV_%C2%B7_FastAPI-0f766e?style=for-the-badge&amp;labelColor=0b1220" alt="Exam Form Reader"></a>
  <a href="https://github.com/nobody-fullstack/dataset-doctor"><img src="https://img.shields.io/badge/Dataset_Doctor-data_audit-4338ca?style=for-the-badge&amp;labelColor=0b1220" alt="Dataset Doctor"></a>
  <a href="https://github.com/nobody-fullstack/metod-pomoshnik-case-study"><img src="https://img.shields.io/badge/Methodical_Assistant-FastAPI_%C2%B7_React-92400e?style=for-the-badge&amp;labelColor=0b1220" alt="Methodical Assistant"></a>
  <a href="https://github.com/nobody-fullstack/excalidraw-tombstone-case"><img src="https://img.shields.io/badge/Excalidraw_Tombstone-TypeScript_%C2%B7_CR-1d4ed8?style=for-the-badge&amp;labelColor=0b1220" alt="Excalidraw tombstone case"></a>
  <a href="https://github.com/nobody-fullstack/ledger-service"><img src="https://img.shields.io/badge/Ledger_Service-FastAPI_%C2%B7_SQLite-0e7490?style=for-the-badge&amp;labelColor=0b1220" alt="Ledger Service"></a>
  <a href="https://github.com/nobody-fullstack/opencode-goal-loop"><img src="https://img.shields.io/badge/opencode--goal--loop-OpenCode_skill-475569?style=for-the-badge&amp;labelColor=0b1220" alt="opencode-goal-loop"></a>
</div>

### Шифр

<div align="center">
  <img src="assets/case-seal.png" alt="Печать дела — NOBODY, баг-хантер, отпечаток SHA-256" width="210">
  <br>
  <sub><code>CASE FILE № 3301 · SHA-256(NOBODY) A68062F1…20CF0499</code></sub>
</div>

Все значения ниже получены из **NOBODY** — ключ `CICADA` там, где он нужен:

| Кодировка / контрольная сумма | Значение |
|---|---|
| ROT13 | `ABOBQL` |
| Hex | `4E 4F 42 4F 44 59` |
| Base64 | `Tk9CT0RZ` |
| Vigenère, ключ `CICADA` | `PWDOGY` |
| SHA-256 | `A68062F152DCF94A55741625EC5B289BDB87AFF6E5C8F2E2652DE45120CF0499` |

`3301` — это подпись, а не дата и не аббревиатура.

### Избранные работы — шесть систем

| № | Система | Что это | Стек |
|---|---|---|---|
| **I** | **[Handwriting AI](https://github.com/nobody-fullstack/handwriting-ai)** | 41-классовая модель заглавных рукописных символов с публичными весами, датасетом на 186k изображений, аудитом и браузерным демо. **99.98% top-1 на обучении**, **99.88% на контрольной выборке из 820 изображений**; на уровне символов, а не целых слов. [Доказательства](https://nobody-fullstack.codeberg.page/handwriting.html). | Python · TensorFlow · ONNX · FastAPI |
| **II** | **[Exam Form Reader](https://github.com/nobody-fullstack/form-reader)** | Детекция ячеек, посимвольная классификация публичной моделью рукописного ввода и отдельный контекстный слой. Решение на уровне слова отделено от символьной модели. [Гайд для ревьюера](https://github.com/nobody-fullstack/form-reader/blob/main/REVIEW.md). | Python · OpenCV · FastAPI · CNN |
| **III** | **[Dataset Doctor](https://github.com/nobody-fullstack/dataset-doctor)** | Аудит датасета перед обучением: повреждения, точные и почти-дубликаты, баланс классов и утечка между выборками. Включает публичный аудит 186k рукописных изображений. [Отчёт](https://github.com/nobody-fullstack/dataset-doctor/blob/main/examples/handwriting-audit.md). | Python · качество данных · аудит |
| **IV** | **[Methodical Assistant](https://github.com/nobody-fullstack/metod-pomoshnik-case-study)** | Продуктовый кейс: уроки, доска, проверка OCR и CRM. Исходники приватны; публичная страница описывает архитектуру, компромиссы и ограничения. | FastAPI · PostgreSQL · React |
| **V** | **[Excalidraw tombstone case](https://github.com/nobody-fullstack/excalidraw-tombstone-case)** | Код-ревью и патч для бага коллаборации, где удалённый томбстоун мог быть отброшен в `reconcileElements`. Воспроизведение, минимальный корректный патч и регрессионный тест. [Гайд для ревьюера](https://github.com/nobody-fullstack/excalidraw-tombstone-case/blob/main/REVIEW.md). | TypeScript · Excalidraw · WebSocket |
| **VI** | **[Ledger Service](https://github.com/nobody-fullstack/ledger-service)** | Двухзаписный ledger в целых минорных единицах: производные балансы, zero-sum проводки, атомарные переводы и защита от повторов через `Idempotency-Key`. [Гайд для ревьюера](https://github.com/nobody-fullstack/ledger-service/blob/main/REVIEW.md). | Python · FastAPI · SQLite · идемпотентность |

Остальные эксперименты остаются приватными; шесть выше — набор, готовый к ревью.

### Open-source

- **Смержено:** [rypel/tool#1](https://codeberg.org/rypel/tool/pulls/1) — возвращать ненулевой код выхода, когда `uv python pin` падает. Мейнтейнер: *«the fix is fine and catches a valid scenario.»*
- **Смержено:** [xianyu-sheng/SmartBench#85](https://github.com/xianyu-sheng/SmartBench/pull/85) — принимать регистрации очистки, эксклюзивные для ветки, которые совместно покрывают все пути к использованию в анализаторе жизненного цикла ресурсов (fixes #80; смержен как `46b8cab` 24.12.2026).
- **Смержено:** [feder-observatory/stellarphot#812](https://github.com/feder-observatory/stellarphot/pull/812) — клиппинг запросов каталога по кадру с WCS и требование формы кадра вместо падения с TypeError (fixes #528; смержен как `dd3aeb0` 24.12.2026).
- **Смержено:** [shipth-is/cli#331](https://github.com/shipth-is/cli/pull/331) — `--gameId` больше не перезаписывает `shipthis.json` другой игры и не подсказывает имя пакета / bundle ID локального Godot-проекта (fixes #330; смержен как `159c3e8` 24.12.2026).
- **Смержено:** [exmergo/dex#2061](https://github.com/exmergo/dex/pull/2061) — отменять job BigQuery и списывать его расходы, когда timeout, прерывание или обрыв соединения прекращают ожидание, вместо записи statement как бесплатного (fixes #2060; смержен как `72b07fb` 24.12.2026).
- **Смержено:** [TC6IDM/Multi-MP3#267](https://github.com/TC6IDM/Multi-MP3/pull/267) — писать историю jobs через временный файл и атомарную замену под блокировкой записи, сохранять битые файлы как `jobs.json.bad`, ограничивать историю 200 задачами и загружать её один раз при старте (fixes #150; смержен как `9caa449` 24.12.2026).
- **Смержено:** [awslabs/stickler#853](https://github.com/awslabs/stickler/pull/853) — фиксировать строки, не прошедшие парсинг или валидацию в `evaluate_dataframe()`, как document failures подобно `update()`, вместо тихого выброса из метрик (fixes #851; смержен как `e585a64` 24.12.2026).
- **Смержено:** [VirInvictus/bindery-cli#268](https://github.com/VirInvictus/bindery-cli/pull/268) — держать временное имя при атомарной замене в пределах NAME_MAX для длинных имён EPUB: 244-байтовое имя книги + `.bindery.tmp` превышало 255 байт и падало с Errno 36, теперь длинные книги получают короткий хешированный `.bindery-<digest>.tmp` в том же каталоге (fixes #266; смержен как `df3fca0` 24.12.2026).
- **Открыто:** [gotmax23/pytest-cid#1](https://codeberg.org/gotmax23/pytest-cid/pulls/1) — сохранять фабрику `defaultdict` при нормализации CID-значений.
- **Открыто:** [dmytrolev/pytest-golden#1](https://codeberg.org/dmytrolev/pytest-golden/pulls/1) — читать и записывать golden-файлы как UTF-8.
- **Открыто:** [epilys/sic#4](https://codeberg.org/epilys/sic/pulls/4) — давать авторам историй деактивировать свою историю с записью в журнал модерации (issue #1).
- **Открыто:** [epilys/sic#5](https://codeberg.org/epilys/sic/pulls/5) — проставлять `data-option-name` на родительских `<option>` тегов внутри `<optgroup>`, чтобы wasm-поле тегов инициализировалось и обновляло поле parents при редактировании тега (issue #3).
- **Открыто:** [IT-Top-Software/ITtop-journal-api-doc#27](https://codeberg.org/IT-Top-Software/ITtop-journal-api-doc/pulls/27) — валидировать Bearer-авторизацию и методы GET/POST, нормализовать завершающие слэши, отражать Origin в проксируемом CORS и помечать mock-fallback логина статусом 203 и `x-mock-fallback` (fixes #23).
- **Открыто:** [louisnw01/lightweight-charts-python#584](https://github.com/louisnw01/lightweight-charts-python/pull/584) — учитывать единицы измерения при конвертации datetime для pandas 3 (fixes #582; та же причина, что #576, #581 и #583).
- **Открыто:** [legalize-dev/legalize-pipeline#219](https://github.com/legalize-dev/legalize-pipeline/pull/219) — классифицировать австрийские законы по текущему заголовку Norm, а не по первому устаревшему.
- **Открыто:** [legalize-dev/legalize-pipeline#220](https://github.com/legalize-dev/legalize-pipeline/pull/220) — рендерить аргентинские таблицы InfoLEG через общий рендерер (свёртка переносов, colspan/rowspan).
- **Открыто:** [chrisvel/tududi#2197](https://github.com/chrisvel/tududi/pull/2197) — игнорировать устаревшие ответы в глобальном поиске, чтобы старый запрос не перезаписывал свежие результаты (fixes #2196).
- **Открыто:** [shipth-is/cli#333](https://github.com/shipth-is/cli/pull/333) — подсказывать iOS bundle ID игры или имя Godot-пакета для Android только если Android его принимает; иначе `com.shipthis.game` + короткий ID игры; отклонять имена `com.example.` и предупреждать, что имя нельзя изменить после публикации в Google Play (fixes #332).
- **Открыто:** [shipth-is/cli#334](https://github.com/shipth-is/cli/pull/334) — принимать JSON-файл сервисного аккаунта напрямую и нормализовать импорт ZIP с API-ключом к `privateKey.json`, чтобы импорт не зависал (fixes #328).
- **Открыто:** [dask/dask#12925](https://github.com/dask/dask/pull/12925) — остановить целочисленное переполнение в групповых `var`/`std`/`cov`/`corr` на целочисленных колонках (fixes #12921).
- **Открыто:** [guessit-io/guessit#1095](https://github.com/guessit-io/guessit/pull/1095) — сохранять `rules_builder`, переданный в `GuessItApi.configure()`, после первого вызова, вместо отката к builder'у по умолчанию (fixes #1029).
- **Открыто:** [FormidableLabs/groqd#406](https://github.com/FormidableLabs/groqd/pull/406) — сохранять выбранные поля ветки с обычной проекцией в `conditionalByType`, когда соседняя ветка объявляет parser валидации (fixes #400).
- **Открыто:** [betterlib/typescript-bridge#141](https://github.com/betterlib/typescript-bridge/pull/141) — нормализовать абсолютные имена файлов с сегментами `.`/`..`, чтобы классические backend'ы возвращали те же пути, что TypeScript 7.0/7.1 (fixes #38).
- **Открыто:** [chetanbasuray/shorol#231](https://github.com/chetanbasuray/shorol/pull/231) — сохранять флаги дочернего builder'а (`unicodeProperty()` добавляет `u`) при компоновке групп, lookaround, `or()` и `oneOf()` (fixes #200).
- **Открыто:** [dmware-net/bunlet#32](https://github.com/dmware-net/bunlet/pull/32) — учитывать `filter.url` и границы сегментов пути в `session.cookies.get()`, чтобы `/api` больше не совпадал с `/apiv2` (fixes #30).
- **Открыто:** [toss/fixture-kit#31](https://github.com/toss/fixture-kit/pull/31) — разрешать симлинк или джанкшен исходного каталога перед копированием, чтобы `Fixture.fromDirectory()` копировал цель, а не падал (fixes #30).
- **Открыто:** [samlaycock/nookjs#402](https://github.com/samlaycock/nookjs/pull/402) — ставить в очередь конкурентные запросы `next()`/`throw()`/`return()` к async-генераторам в порядке вызова вместо отклонения с «Generator is already executing» (fixes #300).
- **Открыто:** [gfazioli/mantine-clock#89](https://github.com/gfazioli/mantine-clock/pull/89) — читать wall-clock строки `value`, секторов и дуг в `timezone` часов, а не в зоне читателя (fixes #80).
- **Открыто:** [meridianlabs-ai/inspect_viz#121](https://github.com/meridianlabs-ai/inspect_viz/pull/121) — агрегировать предикат подсветки в запросах сгруппированных и агрегированных меток, чтобы выбор по несгруппированной колонке подсвечивал подходящие группы, а не падал с ошибкой GROUP BY (fixes #80).
- **Открыто:** [dash0hq/opentelemetry-python-distribution#251](https://github.com/dash0hq/opentelemetry-python-distribution/pull/251) — принимать устаревшие точечные имена переменных окружения в маркерах (`os.name`, `sys.platform`, …) в вендоренном парсере маркеров, отображая их в современные underscore-имена как в `packaging` (fixes #200).
- **Открыто:** [tokibito/django-tasks-cloud-tasks#59](https://github.com/tokibito/django-tasks-cloud-tasks/pull/59) — заставить `verify_cloud_tasks_oidc()` использовать OIDC audience бэкенда задач и закрываться (fail closed), если audience не настроен (fixes #50).
- **Открыто:** [wok/wok#13](https://codeberg.org/wok/wok/pulls/13) — пропускать неинициализированные и битые вложенные сабмодули в `Repo.open()` и не давать `wok update` отцеплять уже инициализированные сабмодули (fixes #12).
- **Открыто:** [cyberphone/CBOR.js#5](https://github.com/cyberphone/CBOR.js/pull/5) — добавить top-level полифилл `Uint8Array` hex/base64 в `cbor.js`, чтобы форматирование байтов, diagnostic notation, сообщения об ошибках и программы, импортирующие `cbor-core`, перестали падать с `TypeError` в Node.js без этих методов (fixes #4).
- **Открыто:** [enscribejs/enscribe#956](https://github.com/enscribejs/enscribe/pull/956) — оставлять корневой `_metadata.yml` Quarto-проекта только для документов в папке проекта, чтобы документы в подпапках не получали метаданные, которых Quarto бы им не дал (fixes #955).
- **Открыто:** [btrdotgroup/medplum-patient-portal#201](https://github.com/btrdotgroup/medplum-patient-portal/pull/201) — показывать общее сообщение вместо сырого текста ошибки Medplum, когда ответ не является FHIR `OperationOutcome`, сохраняя собственные отказы Medplum (fixes #200).
- **Открыто:** [AhmedNAgy25/analysor#74](https://github.com/AhmedNAgy25/analysor/pull/74) — находить и скрывать GitHub App, user и refresh токены (`ghs_`, `ghu_`, `ghr_`) при скане секретов и скрывать значение токена под обычным именем query-параметра, а не оставлять его в `queryString` и URL (fixes #50).
- **Открыто:** [ML-KULeuven/deeplog#20](https://github.com/ML-KULeuven/deeplog/pull/20) — заключать составной операнд унарного оператора в скобки в текстовом принтере формул, чтобы `not (a_boolean or b_boolean)` проходил round-trip, а не парсился как `(not a_boolean) or b_boolean` (fixes #10).
- **Инструмент:** [opencode-goal-loop](https://github.com/nobody-fullstack/opencode-goal-loop) — устойчивый, ограниченный по ресурсам автономный skill/раннер goal-loop для OpenCode; community-проект по [anomalyco/opencode#75457](https://github.com/anomalyco/opencode/issues/75457).

### Доказательства, а не просто заявления

Модель рукописного ввода — не просто скриншот. Веса, датасет, аудит и оценка публичны:

- **[Оценка, метрики и ограничения](https://nobody-fullstack.codeberg.page/handwriting.html)** — 99.98% top-1 на обучении, 99.88% на контрольной выборке из 820 изображений, результаты аудита и явные оговорки.
- **[Пресс-кит](https://nobody-fullstack.codeberg.page/press.html)** — одобренные факты и готовые описания для копирования.
- **[Живое браузерное демо](https://nobody3301-handwriting-demo.static.hf.space/index.html)** — работает локально через ONNX Runtime Web; изображение никуда не загружается.
- **[Карточка модели](https://huggingface.co/Nobody3301/handwriting-uppercase-cnn)** · **[карточка датасета](https://huggingface.co/datasets/Nobody3301/handwriting-uppercase)** · **[релиз с весами и полным датасетом](https://github.com/nobody-fullstack/handwriting-ai/releases/tag/v1.0.0)**.

### Инструментарий

`Python` · `FastAPI` · `PostgreSQL` · `SQLite` · `React` · `TypeScript` · `TensorFlow` · `OpenCV` · `ONNX` · `Docker`

Также используется в приватных коммерческих продуктах и не представлено этими публичными снимками: Java 17 / Spring Boot 3, managed PostgreSQL и Redis.

### Что мне важно

- **Корректность важнее хитрости** — DB constraints, транзакции и тесты до микрооптимизаций.
- **Наблюдаемые системы** — структурированные ошибки, health checks, понятные логи.
- **Realtime, который ведёт себя как надо** — reconnect, разрешение конфликтов и идемпотентность — часть фичи, а не дополнительная мысль.
- **Читаемый код** — проект должен быть понятен через полгода.

### Контакты

Быстрее всего — GitHub или Codeberg issue, либо сообщение здесь. Открыт к удалённым и офисным ролям в code review, backend-разработке, full-stack или applied ML.

<div align="center"><sub>EX NIHILO · NOSCE TE IPSUM · 3301</sub></div>
