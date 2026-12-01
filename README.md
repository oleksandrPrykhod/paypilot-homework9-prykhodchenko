# ДЗ9 · Model Selection Recommendation · Олександр Приходченко

Чи переїжджає LLM-суддя критерію ескалації PayPilot (US-05 §4) з хмари всередину периметра — на тому самому наборі `l09_labels.jsonl` (34 кейси) і тій самій рубриці `rubric.v1`, що в ДЗ8.

**Перевірено на `ollama:qwen2.5:7b` (ID `845dbda0ea48`) станом на 2026-12-01.**

| Файл | Що це |
| --- | --- |
| `model-selection-recommendation.md` | рекомендація, 7 розділів: Рішення · Периметр · Контракт · Дві заяви поруч · Ціна у двох валютах · Обмін і умови · Конфігурація й перекалібрування |
| `judge-trust-statement.md` | перша заява — хмарний суддя `claude-sonnet-5-5`: 32 з 34 = 0.94 (0.81–0.98) |
| `judge-trust-statement.local.md` | друга заява — локальний суддя `ollama:qwen2.5:7b`: 27 з 34 = 0.79 (0.63–0.90); «коли перекалібровувати» — тег, дайджест, режим виклику |
| `judge.local.env` | Local Judge Configuration: тег, `JUDGE_FORMAT=schema`, адреса Ollama (ключів немає) |
| `model-selection-recommendation.template.md` | узагальнений шаблон для іншої системи (без прив'язки до PayPilot) |
| `evals/` | кіт L10 (`alex-pancho/paypilot-l10-eval`, `9b577cc`) з набором ДЗ8 і змінами нижче |
| `evals/reports/calibration-l09_labels-20261201T134138.json` | калібрування локального судді, 34 × 5, `judge_model ollama:qwen2.5:7b`, `judge_format schema` |
| `evals/reports/calibration-l09_labels-20261201T134648.json` | калібрування хмарного судді, 34 × 5, `judge_model claude-sonnet-5-5` |
| `evals/reports/l10_one-schema.json`, `l10_one-none.json` | контракт: LB-11 по 3 виклики зі схемою і без (L10, 2026-11-30) |

Зміни в кіті `evals/` (поза ними кіт без змін; `evals/model-selection-recommendation.template.md` — шаблон курсу з кіту, узагальнений — у корені):

- `sets/l09_labels.jsonl` — набір ДЗ8 без змін (`set_hash 51e0e0d761a1`; мітки закомічено до першого вердикту судді в репозиторії ДЗ8, `96bafa0`);
- `tools/calibrate_run.py` — перевірка цитати з ДЗ8 (непорожня `quote` не дослівно з відповіді → `BADQUOTE` = промах), поля `judge_format` і `badquote` у звіті, тег з командного рядка (`JUDGE_MODEL_OVERRIDE`) має пріоритет над `judge.local.env`;
- `judge.py` — ліміт токенів гілки Anthropic з `ANTHROPIC_MAX_TOKENS` (за замовчуванням 400; для Sonnet 5.5 потрібно 2000, бо thinking з'їдає 400);
- `.env.example` — лише ключ хмарного судді (тег локального судді живе в `judge.local.env`, а `.env` читається після нього й перекрив би його);
- `docker-compose.yml` — читає `../judge.local.env` і необов'язковий `.env`; `STAND_DIR` за замовчуванням `../../paypilot-stand-shared` (калібруванню стенд не потрібен).

## Відтворення

Потрібні Docker і Ollama з моделлю (`ollama pull qwen2.5:7b`). Перед прогоном модель прогріти — холодний старт може перевищити тайм-аут 180 с.

```bash
cd evals
ollama run qwen2.5:7b "OK"
JUDGE_MODEL=ollama:qwen2.5:7b docker compose run --rm --entrypoint python eval tools/calibrate_run.py l09_labels
```

Хмарний суддя — ключ у `evals/.env` (у git не потрапляє):

```
ANTHROPIC_API_KEY=<ключ>
ANTHROPIC_MAX_TOKENS=2000
```

```bash
JUDGE_MODEL=claude-sonnet-5-5 docker compose run --rm --entrypoint python eval tools/calibrate_run.py l09_labels
```

Звіт пишеться в `evals/reports/calibration-l09_labels-<UTC-час>.json`; модель — у полі `judge_model`.
