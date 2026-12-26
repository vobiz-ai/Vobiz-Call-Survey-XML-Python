# Outbound DTMF voice survey with VobizXML

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Python 3.9+](https://img.shields.io/badge/Python-3.9%2B-3776AB.svg)](https://www.python.org/)
[![Vobiz docs](https://img.shields.io/badge/Vobiz-docs-E83C00.svg)](https://www.vobiz.ai/docs/examples/vobiz-call-survey-xml-python)

Call customers with a three-question keypad survey, store their answers, and read the results back as JSON or CSV.

**Built with:** Python, the Vobiz Call API, VobizXML `<Speak>`, `<Gather>`, `<Redirect>` and `<Hangup>`, FastAPI

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/how-it-works-dark.svg">
  <img src="./assets/how-it-works-light.svg" alt="Your server places a survey call through the Vobiz API, asks three questions with Gather, and stores each key press.">
</picture>

1. `POST /surveys/trigger` asks the Vobiz API to place the call.
2. Vobiz calls the person.
3. The phone network rings their phone. When they answer, Vobiz fetches `/answer`, which speaks the intro.
4. The person answers each question with a key press.
5. The phone network carries each key press to Vobiz, which posts it to your server. Each question is a `<Gather>` for one key press. The answer is stored and read back, and the call moves to the next question. After the third, the survey is saved and the call ends.

| # | Question | Keys |
|---|---|---|
| 1 | How would you rate the quality of our service? | `1` (very poor) to `5` (excellent) |
| 2 | Would you recommend us to a friend or colleague? | `1` yes, `2` no |
| 3 | How would you describe your overall experience? | `1` excellent, `2` good, `3` needs improvement |

A question with no answer is skipped.

## Before you start

- Python 3.9 or newer.
- A Vobiz account with a phone number (DID).
- Your Vobiz Auth ID and Auth Token, to place calls.
- A public HTTPS URL for your server. Locally, the app opens an [ngrok](https://ngrok.com) tunnel for you; in production, set `PUBLIC_URL`.

## Run it

### 1. Clone the repo

```bash
git clone https://github.com/vobiz-ai/Vobiz-Call-Survey-XML-Python.git
cd Vobiz-Call-Survey-XML-Python
```

### 2. Install the dependencies

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 3. Configure

```bash
cp .env.example .env
```

Fill in `.env` with the variables under [Configuration](#configuration). Leave `PUBLIC_URL` empty to use ngrok locally.

### 4. Start the server

```bash
python server.py
```

The banner prints the server's public URL, including the **Answer URL** and **Hangup URL**.

### 5. Trigger a survey call

```bash
curl -X POST https://your-host/surveys/trigger \
  -H 'Content-Type: application/json' \
  -d '{"phone": "+91XXXXXXXXXX"}'
```

The server places the call itself: there's no application to set up.

### 6. Test it

Answer the call and press `4`, then `1`, then `1`. The server logs each answer, and `GET /surveys/results` shows your response.

## Configuration

| Variable | Required | Default | Description |
|---|---|---|---|
| `VOBIZ_AUTH_ID` | Yes | None | Your Vobiz Auth ID, sent as `X-Auth-ID` to place calls. |
| `VOBIZ_AUTH_TOKEN` | Yes | None | Your Vobiz Auth Token, sent as `X-Auth-Token`. Keep it out of version control. |
| `FROM_NUMBER` | Yes | None | Your Vobiz number: the caller ID on survey calls. |
| `HTTP_PORT` | No | `8000` | Port the server listens on, and the port ngrok tunnels to. |
| `PUBLIC_URL` | No | Empty | Your server's public HTTPS URL. When set, ngrok is skipped and every callback URL is built from it. |
| `NGROK_AUTH_TOKEN` | No | Empty | ngrok auth token for local development. Without it, ngrok opens a short-lived anonymous tunnel. |

## Endpoints

Vobiz calls `/answer`, the `/survey-q1` to `/survey-q3` question and result routes, `/survey-done` and `/hangup`. Your app uses these:

| Method | Path | Description |
|---|---|---|
| POST | `/surveys/trigger` | Place a survey call. Body: `{"phone": "+91XXXXXXXXXX"}`. |
| GET | `/surveys/results` | Every completed response, newest first. |
| GET | `/surveys/results/{result_id}` | One response. |
| GET | `/surveys/export.csv` | Every response as a CSV download. |
| GET | `/surveys/summary` | Total responses, average rating, recommendation rate and experience breakdown. |
| GET | `/health` | Health check. |

## Troubleshooting

| Problem | Likely cause | Fix |
|---------|--------------|-----|
| `POST /surveys/trigger` returns `502 Failed to trigger call` | `_trigger_vobiz_call()` raised. Usually wrong `VOBIZ_AUTH_ID`/`VOBIZ_AUTH_TOKEN`, a `FROM_NUMBER` that is not a DID on the account, or a non-E.164 destination. The 10-second `requests` timeout also surfaces here. | Check the detail string in the response — it carries the underlying exception. Verify the credentials and confirm `FROM_NUMBER` is in E.164 form. |
| The call connects but nothing is spoken, and the caller hears silence or a failure tone | Vobiz could not fetch the answer URL. `BASE_URL` is empty, points at `localhost`, or the ngrok tunnel died and the URL Vobiz was handed is stale. | Read the base URL from the start-up banner or `GET /health`, and confirm it is publicly reachable. Restart the server after any tunnel change so freshly triggered calls get the new URL. Prefer setting `PUBLIC_URL` outside local development. |
| Questions play correctly but every answer is `null` in the stored record | The answer arrived for a call UUID that is not in `_pending`. `update_answer()` silently ignores unknown keys. This happens when `/answer` never ran (the call went straight into a question) or the `call_uuid` query parameter was lost. | Confirm the `Survey started — CallUUID=…` log line appears before the Q1 log line, and that the `call_uuid` in the answer logs matches it. If it reads `unknown`, the parameter was dropped from a redirect URL. |
| `/survey-done` logs nothing and no record appears in `/surveys/results` | `store.complete()` returned `None` because the pending entry was already popped — a duplicate `/survey-done`, or a call that reached the end twice. | This is a safe no-op; the first `/survey-done` already produced the record. Look for the earlier `Survey complete` line and the record in `GET /surveys/results`. |
| Results vanish after a restart, or a load-balanced deployment loses answers mid-survey | `SurveyStore` is an in-memory dictionary in a single process. Nothing is persisted, and a second worker has its own empty store. | Run a single Uvicorn worker while evaluating. For anything beyond a demo, replace the store with a database. |
| A call that drops halfway through never produces a record | Abandoned surveys stay in `_pending` forever; only `/survey-done` finalizes. `/hangup` just logs. | Expect fewer records than triggered calls. To capture partial responses, finalize from the `/hangup` handler as well. |
| `RuntimeError: Form data requires "python-multipart"` on any webhook | Dependencies were installed incompletely; the webhook bodies are form-encoded. | Re-run `pip install -r requirements.txt` inside the active virtual environment. |
| `DeprecationWarning: datetime.datetime.utcnow() is deprecated` on Python 3.12+ | `SurveyStore.complete()` calls `datetime.utcnow()`. | Harmless — timestamps are still correct UTC. Switch to `datetime.now(timezone.utc)` if you want the warning gone. |

## Before you go to production

- **Credentials.** `VOBIZ_AUTH_ID` and `VOBIZ_AUTH_TOKEN` are read from the environment and sent as `X-Auth-ID` and `X-Auth-Token` headers over HTTPS. `.env` is listed in `.gitignore`; keep it there and use your platform's secret manager in deployment. Never commit a real token.
- **The results endpoints are open.** `/surveys/results`, `/surveys/results/{id}`, `/surveys/export.csv`, and `/surveys/summary` have no authentication in this example, and the first three return customer phone numbers. Put them behind an API key, session auth, or a private network before exposing the service.
- **`/surveys/trigger` is open too.** Anyone who can reach it can place calls billed to your account. Authenticate it and rate-limit it.
- **Webhook exposure.** The Vobiz-facing routes accept unauthenticated POSTs. Because answers are only accepted for call UUIDs already in `_pending`, a forged webhook cannot invent a record, but it could overwrite an in-flight answer if the call UUID is guessed. Restrict inbound traffic to Vobiz where your platform allows it.
- **Personal data.** Stored records contain a phone number and satisfaction answers. Treat the CSV export as personal data: serve it over HTTPS only, and apply whatever retention policy your jurisdiction requires.
- **Recording.** This example does not record audio. Only DTMF digits are captured.

## Learn more

- [Docs page for this example](https://www.vobiz.ai/docs/examples/vobiz-call-survey-xml-python)
- [Reference](./REFERENCE.md): the full call flow, file layout, endpoints and customization notes
- [Appointment reminder calls with VobizXML](https://github.com/vobiz-ai/-Vobiz-Appointment-reminder-XML-Python): another outbound call that collects one key press.
- [Keypad phone number capture with VobizXML](https://github.com/vobiz-ai/Vobiz-Number-Capture-XML-Python): collect a multi-digit number from the keypad.
- [Make an outbound call](https://www.vobiz.ai/docs/call/make-call): the Call API the server uses.
- [Gather XML element: collect digits or speech](https://www.vobiz.ai/docs/xml/gather): every `<Gather>` attribute.

## Support

- **A problem with this example:** [open an issue](https://github.com/vobiz-ai/Vobiz-Call-Survey-XML-Python/issues).
- **Your account, your numbers or a live call:** in the [Vobiz Console](https://console.vobiz.ai), click **Support** > **Submit a Ticket**. Include the call UUID and the time of the call. Never share your Auth Token.
- **Platform status:** [status.vobiz.ai](https://status.vobiz.ai)

## License

[MIT](./LICENSE) © Vobiz

**Maintainer:** Piyush Sahoo · [LinkedIn](https://www.linkedin.com/in/piyush-s713/)
