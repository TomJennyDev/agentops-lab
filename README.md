# AgentOps lab: the research assistant, Sessions 05–08

One repository for the research-assistant service as it grows through the course: CI/CD to Cloud Run (Session 05),
observability (Session 06), continuous evaluation with Langfuse (Session 07), and cost and latency (Session 08).

The course publishes Sessions 07 and 08 as answer keys built on the **Session 04** service. This repository merges them
on top of **Session 06** instead, so nothing is lost: the deploy pipeline, the JSON logs, OpenTelemetry and Grafana stay,
and the eval gate, the experiments and the AI gateway are added. See [What differs from the course folders](#what-differs-from-the-course-folders).

```
                      ┌─► stdout, one JSON object per line ──► docker logs · Cloud Logging            (S06)
agent-api ── run ─────┼─► OpenTelemetry (OTLP) ──► lgtm: Prometheus + Tempo + Loki ──► Grafana :3000  (S06)
  one trace_id        └─► Langfuse: trace, prompt version, scores, search cost  ◄── evaluators, experiments (S06–S08)
       │
       └─ model calls ──► OpenAI, directly or through the LiteLLM gateway :4000                     (S08, optional)
```

## Lab guides

| Session | Guides |
|---|---|
| 05 · CI/CD | `.github/workflows/ci.yml`, `deploy.yml`, `rollback.yml` (the Session 05 guides are in the course repository) |
| 06 · Observability | [01 Logs](docs/s06/01_logs.md) · [02 Traces](docs/s06/02_traces.md) · [03 Metrics](docs/s06/03_metrics.md) · [04 Prompt release](docs/s06/04_prompt_release.md) · [05 Incident drill](docs/s06/05_incident_drill.md) · [06 Cloud Run](docs/s06/06_cloud_run.md) |
| 07 · Continuous evaluation | [00 Setup](docs/s07/00_setup.md) · [01 Traces and online evaluators](docs/s07/01_traces_and_online_evaluators.md) · [02 Triage and dataset](docs/s07/02_triage_and_dataset.md) · [03 Experiment and baseline](docs/s07/03_experiment_and_baseline.md) · [04 Release gate](docs/s07/04_release_gate.md) · [05 Go further](docs/s07/05_go_further.md) · [Troubleshooting](docs/s07/troubleshooting.md) |
| 08 · Cost and latency | [00 Setup](docs/s08/00_setup.md) · [01 Cost in Langfuse](docs/s08/01_cost_in_langfuse.md) · [02 Find the bottleneck](docs/s08/02_find_the_bottleneck.md) ([with Claude](docs/s08/ai_assistant.md)) · [03 Experiments](docs/s08/03_experiments.md) · [04 Gateway](docs/s08/04_gateway.md) · [Troubleshooting](docs/s08/troubleshooting.md) |

## Quick start

```bash
export UV_PROJECT_ENVIRONMENT=venvAO08 && uv sync --frozen
uv run ruff check .        # All checks passed!
uv run pytest -q           # 57 passed (no key, no network)
cp .env.example .env       # then fill in the keys (below)
docker compose up -d --build                     # agent-api + postgres + lgtm (Grafana)
docker compose --profile gateway up -d           # Session 08: also the LiteLLM gateway on :4000
```

PowerShell: `$env:UV_PROJECT_ENVIRONMENT="venvAO08"; uv sync --frozen`, then the same `uv run` commands.

`.env` needs: `OPENAI_API_KEY`, `TAVILY_API_KEY`, `POSTGRES_PASSWORD`, `JWT_SECRET`, `INVITE_CODE`, the two Langfuse keys and
`LANGFUSE_BASE_URL` (the region of your project), and `LITELLM_MASTER_KEY` + `LITELLM_SALT_KEY`: Compose checks these two
even when the gateway profile is off. Generate each with `echo "sk-$(openssl rand -hex 24)"`.

The service stops at start-up until Langfuse holds the prompt `research-assistant` with the label `production`:
`uv run python examples/prompt.py create examples/prompt_v1.txt --label production` (Session 06, Challenge 2).

## The files that matter

| File | Session | What it is |
|---|---|---|
| `.github/workflows/ci.yml` | 05 | ruff + offline tests on every PR (required check `test`) |
| `.github/workflows/deploy.yml`, `rollback.yml`, `whoami.yml`, `live-smoke.yml` | 05 | build by digest → staging (0 % traffic) → approval → production on Cloud Run, keyless (WIF) |
| `deploy/` | 04–05 | the Postgres VM start-up script, `setup_wif.sh`, `cloudrun.env.example` |
| `core/logging.py`, `core/telemetry.py`, `core/metrics.py` | 06 | JSON lines with `trace_id`; one TracerProvider and MeterProvider; OTLP to Grafana |
| `agent/tool_telemetry.py`, `agent/incidents.py` | 06 | one log line and metric point per tool call; the incident drill (`INCIDENT`) |
| `observability/`, service `lgtm` in `compose.yaml` | 06 | Grafana dashboard and alert, loaded at start-up |
| `agent/agent.py` | 06–08 | prompt from Langfuse by `PROMPT_LABEL` (or `PROMPT_VERSION` for the gate); the Session 08 levers |
| `evals/` | 07–08 | online evaluator, triage queue, dataset, gate and baseline, prompt release; `experiment.py`, `compare.py` |
| `src/research_assistant/evaluators.py` | 07 | the code checks of the gate |
| `.github/workflows/eval-gate.yml`, `prompt-release.yml` | 07 | the gate on every code PR (check `regression`); gated prompt release |
| `agent/tools.py` | 06, 08 | `web_search` fails as `ToolException` (S06) and records its Tavily credits in Langfuse (S08) |
| `gateway/`, service `gateway` in `compose.yaml` | 08 | LiteLLM, pinned by version and digest (profile `gateway`) |

## GitHub settings

| Setting | For |
|---|---|
| Variables `WIF_PROVIDER`, `DEPLOY_SA`, `GCP_PROJECT`, `GCP_REGION` | deploy (Session 05); `deploy/setup_wif.sh` prints them |
| Environment `production` with a required reviewer | the production deploy and the prompt release |
| Secrets `OPENAI_API_KEY`, `TAVILY_API_KEY`, `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY`; variable `LANGFUSE_BASE_URL` | `eval-gate.yml`, `prompt-release.yml`, `live-smoke.yml`. Without them `regression` fails on every PR that touches the agent |
| Required checks of `main` | `test` (Session 05); add `regression` once the Session 07 dataset and baseline exist |

## What differs from the course folders

| Here | Course folder 07/08 | Why |
|---|---|---|
| CI/CD, `deploy/`, `tests_live/`, Grafana, OpenTelemetry kept | removed (built on Session 04) | the deployed service keeps its pipeline and its signals |
| `build_agent(settings, checkpointer, model=None, tools=None)` | `tools=` only | the Session 05 tests pass a fake model; the Session 07 gate passes replayed tools |
| failed search → `ToolException` and an `ERROR` observation | a returned `{"error": ...}` | the Session 06 metric and log count failed tool calls |
| guides under `docs/s06`, `docs/s07`, `docs/s08` | `docs/` | the three sessions use the same file names |

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| Service exits: `Prompt not found: 'research-assistant' with label 'production'` | create prompt v1 (see Quick start). Same error with the wrong region in `LANGFUSE_BASE_URL` or keys of another project |
| Service exits with `UnauthorizedError` from Langfuse | the Langfuse keys are empty or of another project |
| `docker compose` stops: `LITELLM_MASTER_KEY ... set it in .env` | fill in both gateway keys, even if you do not run the gateway |
| Langfuse is empty | keys missing in `.env`, or the wrong region; traces arrive a few seconds after the run |
| Grafana panels say *No data* | send traffic twice, at least 10 s apart: a rate needs two exports. Check the time range (last 30 min) |
| `HTTP 429` in `send_traffic.py` | the daily quota of the test user: raise `RUNS_PER_USER_PER_DAY` and `RUNS_PER_DAY` |
| More | [Session 07](docs/s07/troubleshooting.md) · [Session 08](docs/s08/troubleshooting.md) |
