# Reference: Outbound DTMF voice survey with VobizXML

The details behind this example. To set it up and run it, start with the [README](./README.md).

## How it works

A survey is a chain of Vobiz XML documents. Each document either speaks and gathers a digit, or speaks and redirects to the next step. The `call_uuid` query parameter is carried on every `<Redirect>` and every `<Gather action="…">` URL, which is what keeps the three answers together.

```
POST /surveys/trigger  {"phone": "+15550003333"}
  │
  │  Vobiz Call API  →  answer_url = /answer?phone=+15550003333
  ▼
POST /answer                         store.start(CallUUID, phone)
  └── <Speak> intro
        └── <Redirect> /survey-q1?call_uuid=…
              │
POST /survey-q1
  └── <Gather numDigits="1" executionTimeout="10">
        └── <Speak> "Rate our service 1 to 5"
      no digit → <Speak> "No response received" → <Redirect> /survey-q2
      digit    → action → POST /survey-q1-result   store.update_answer(q1_rating)
                            └── <Speak> "You rated us good"
                                  └── <Redirect> /survey-q2?call_uuid=…
                                        │
POST /survey-q2
  └── <Gather> "Would you recommend us? 1 = yes, 2 = no"
      no digit → <Redirect> /survey-q3
      digit    → POST /survey-q2-result           store.update_answer(q2_recommend)
                            └── <Redirect> /survey-q3?call_uuid=…
                                  │
POST /survey-q3
  └── <Gather> "Overall experience? 1 / 2 / 3"
      no digit → <Redirect> /survey-done
      digit    → POST /survey-q3-result           store.update_answer(q3_experience)
                            └── <Redirect> /survey-done?call_uuid=…
                                  │
POST /survey-done                    store.complete(call_uuid) → SurveyResult
  └── <Speak> thank you
        └── <Hangup/>
                                  │
POST /hangup                         logs CallUUID
```

### How an answer is tied back to a call

This is the mechanism worth reading the source for, because it is the part that is easy to get wrong.

1. **The identifier comes from Vobiz, not from you.** When the call connects, Vobiz posts a form to `/answer` containing a `CallUUID` field. `answer()` reads it with `form.get("CallUUID", "unknown")` and calls `store.start(call_uuid, phone)`, which creates an entry in `SurveyStore._pending`. The caller's number comes from the `?phone=` query parameter that the trigger endpoint appended to the answer URL, falling back to the `From` form field.
2. **The identifier is propagated in the URL, not in a session.** Every subsequent XML document this server emits interpolates that value into its `<Redirect>` body and its `<Gather action="…">` attribute — for example `{BASE_URL}/survey-q1?call_uuid={call_uuid}`. Vobiz simply follows the URL it is given, so the identifier travels with the call. Each handler recovers it with `request.query_params.get("call_uuid", "unknown")`. No cookies, no server-side session, and nothing that breaks when a second call arrives concurrently.
3. **Answers accumulate in a pending map.** `store.update_answer(call_uuid, "q1_rating", digit)` writes into `_pending[call_uuid]` only if that key exists, so a stray webhook for an unknown call is dropped rather than creating a phantom record.
4. **The record is finalized once, at the end.** `store.complete(call_uuid)` pops the pending dictionary, builds a `SurveyResult` with a freshly generated `uuid4()` primary key, and files it in two places: `_store[result.id]` for lookup by result ID and `_call_index[call_uuid] = result.id` so a call UUID can be mapped back to its result. Because `complete()` pops, a duplicate `/survey-done` is a no-op and cannot produce two records for one call.

Note that the `call_uuid` field in the `POST /surveys/trigger` response is not the same identifier. `_trigger_vobiz_call()` returns `resp.json().get("api_id", "")` from the Vobiz Call API, which acknowledges the request with `api_id`, `request_uuid`, and `message`. The `CallUUID` that keys the store is issued when the call is actually answered and first appears on the `/answer` webhook. If you need to join the two, log both and match on the phone number and timestamp, or extend the store to record `request_uuid` at trigger time.

## Architecture

| File | Responsibility |
|------|----------------|
| `server.py` | FastAPI application. Holds the application-facing API (`/surveys/*`), the Vobiz webhook handlers that emit Vobiz XML, ngrok bootstrap, and the outbound call trigger `_trigger_vobiz_call()`. |
| `survey_store.py` | `SurveyResult` dataclass and `SurveyStore`. Pending-answer tracking keyed by call UUID, finalization, lookup, CSV serialization, and the aggregate summary. |
| `requirements.txt` | Pinned dependencies: FastAPI, Uvicorn, `python-multipart` (needed to parse the form-encoded webhook bodies), `python-dotenv`, `pyngrok`, `requests`, Pydantic. |
| `.env.example` | Template for the six environment variables the server reads. Copy to `.env`. |
| `.gitignore` | Excludes `.env`, virtualenvs, logs, and key material from version control. |
| `LICENSE` | MIT license text. |

`BASE_URL` is a module-level global set once in `main()` — from `PUBLIC_URL` if provided, otherwise from the ngrok tunnel that `setup_ngrok()` opens. Every XML document interpolates it, so the URLs Vobiz is told to call always point back at the address Vobiz can actually reach.

## Running it

Start the service:

```bash
python server.py
```

You should see a banner listing the endpoints, with `BASE_URL` resolved:

```
============================================================
  05 — Customer Feedback Survey
  Trigger call  : POST https://<your-host>/surveys/trigger
  Results       : GET  https://<your-host>/surveys/results
  Summary stats : GET  https://<your-host>/surveys/summary
  CSV export    : GET  https://<your-host>/surveys/export.csv
  Hangup URL    : https://<your-host>/hangup
============================================================
```

Confirm it is healthy:

```bash
curl https://<your-host>/health
```

```json
{ "status": "ok", "base_url": "https://<your-host>", "example": "05_survey", "total_responses": 0 }
```

Trigger a survey call. This repository is self-contained — the outbound call is placed by the service itself, so no separate call-placing script is required:

```bash
curl -X POST https://<your-host>/surveys/trigger \
  -H 'Content-Type: application/json' \
  -d '{"phone": "+15550003333"}'
```

```json
{ "status": "call_initiated", "phone": "+15550003333", "call_uuid": "5a9fcfee-3d4c-11ef-bef9-0242ac110005" }
```

Answer the call and press `4`, then `1`, then `1`. The server log follows the chain:

```
2026-02-18 09:40:12 [INFO] Survey call triggered — phone=+15550003333, call_uuid=5a9fcfee-…
2026-02-18 09:40:21 [INFO] Survey started — CallUUID=1b0d5f88-…, phone=+15550003333
2026-02-18 09:40:34 [INFO] Q1 answer — call=1b0d5f88-…, rating=4 (good)
2026-02-18 09:40:49 [INFO] Q2 answer — call=1b0d5f88-…, recommend=yes
2026-02-18 09:41:07 [INFO] Q3 answer — call=1b0d5f88-…, experience=excellent
2026-02-18 09:41:07 [INFO] Survey complete — {'id': '3f1c9e7a-…', 'call_uuid': '1b0d5f88-…', …}
2026-02-18 09:41:14 [INFO] Call ended — CallUUID=1b0d5f88-…
```

### The stored response shape

`GET /surveys/results` returns a list, newest first, of records produced by `SurveyResult.to_dict()`. The keys are deliberately question-named rather than field-named — `q1_rating` on the dataclass is serialised as `q1_service_rating`:

```json
[
  {
    "id": "3f1c9e7a-8c2b-4d51-9f0e-77a1c4b2d6e3",
    "call_uuid": "1b0d5f88-af2e-11ef-9c31-0242ac110004",
    "phone": "+15550003333",
    "q1_service_rating": "4",
    "q2_recommend": "yes",
    "q3_experience": "excellent",
    "completed": true,
    "timestamp": "2026-02-18T09:41:07.512394"
  }
]
```

`q1_service_rating` is the raw digit as a string (`"1"`–`"5"`). `q2_recommend` is `"yes"`, `"no"`, or `"unknown"`. `q3_experience` is `"excellent"`, `"good"`, `"needs improvement"`, or `"unknown"`. Any question the caller skipped is `null`, because the pending dictionary never received that key. `timestamp` is the UTC instant the record was finalized.

Fetch one record by its `id`:

```bash
curl https://<your-host>/surveys/results/3f1c9e7a-8c2b-4d51-9f0e-77a1c4b2d6e3
```

Read the aggregates:

```bash
curl https://<your-host>/surveys/summary
```

```json
{
  "total_responses": 12,
  "avg_service_rating": 4.17,
  "recommend_rate_pct": 75.0,
  "experience_distribution": { "excellent": 7, "good": 4, "needs improvement": 1 }
}
```

`avg_service_rating` is computed only over records whose rating is a digit, and is `null` if none are. `recommend_rate_pct` is the share of *all* records answering `"yes"`, so skipped answers count against it. Before any survey completes, the summary is just `{"total_responses": 0}`.

Download everything as CSV:

```bash
curl -O -J https://<your-host>/surveys/export.csv
```

The file is served as `survey_results.csv`, oldest first, with the header row:

```csv
id,call_uuid,phone,q1_service_rating,q2_recommend,q3_experience,completed,timestamp
```

## API and XML reference

### Application-facing endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/surveys/trigger` | Place an outbound survey call. Body `{"phone": "+15550003333"}`. Returns `call_initiated` with the Vobiz `api_id`, or `502` if the Call API rejects the request. |
| GET | `/surveys/results` | All completed responses, newest first. |
| GET | `/surveys/results/{result_id}` | One response by its generated `id`. `404` if unknown. |
| GET | `/surveys/export.csv` | All responses as CSV, oldest first, as a file download. |
| GET | `/surveys/summary` | Total responses, average rating, recommendation rate, experience distribution. |
| GET | `/health` | `status`, `base_url`, `example`, plus the summary fields merged in. |

### Vobiz webhook endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/answer` | Answer URL. Reads `CallUUID` from the form and `phone` from the query string, starts the pending record, speaks the intro, redirects to Q1. |
| POST | `/survey-q1` | Gathers one digit for the service rating. On no input, speaks a skip notice and redirects to Q2. |
| POST | `/survey-q1-result` | Stores `q1_rating`, reads the rating back to the caller in words, redirects to Q2. |
| POST | `/survey-q2` | Gathers one digit for the recommendation question. On no input, redirects to Q3. |
| POST | `/survey-q2-result` | Stores `q2_recommend` as `yes`/`no`/`unknown`, acknowledges, redirects to Q3. |
| POST | `/survey-q3` | Gathers one digit for overall experience. On no input, redirects to `/survey-done`. |
| POST | `/survey-q3-result` | Stores `q3_experience`, redirects to `/survey-done`. |
| POST | `/survey-done` | Finalises the record, speaks the closing message, hangs up. |
| POST | `/hangup` | Hangup URL. Logs the `CallUUID` and returns `OK`. |

### Questions and accepted input

| # | Question | Valid input | Stored as |
|---|----------|-------------|-----------|
| Q1 | On a scale of 1 to 5, how would you rate the quality of our service? | `1`–`5` (1 = very poor, 5 = excellent) | `q1_service_rating`, the raw digit |
| Q2 | Would you recommend us to a friend or colleague? | `1` = yes, `2` = no | `q2_recommend`: `yes` / `no` / `unknown` |
| Q3 | How would you describe your overall experience? | `1` = excellent, `2` = good, `3` = needs improvement | `q3_experience`: the matching label, else `unknown` |

Any digit outside the listed range is stored as `unknown` for Q2 and Q3; for Q1 the raw digit is stored regardless, and only the spoken confirmation falls back to "unknown".

### Vobiz XML elements used

| Element | How this example uses it |
|---------|--------------------------|
| `<Speak voice="WOMAN" language="en-US">` | Every prompt, confirmation, skip notice, and the closing message. |
| `<Gather action="…" method="POST" inputType="dtmf" numDigits="1" executionTimeout="10">` | Collects a single keypad digit per question. `numDigits="1"` means the answer submits as soon as one key is pressed; `executionTimeout="10"` gives the caller ten seconds. The `<Speak>` prompt sits inside the `<Gather>` so a caller can barge in and answer early. |
| `<Redirect method="POST">` | Chains one step to the next, and provides the fall-through path when a `<Gather>` times out — anything after the `<Gather>` executes only if no digit was collected. |
| `<Hangup/>` | Ends the call after the thank-you message. |

The `call_uuid` query parameter appears on every `<Redirect>` target and every `<Gather action>` URL; that is what carries call identity across the stateless webhook chain. Full element documentation is in the [Vobiz XML reference](https://www.vobiz.ai/docs).
