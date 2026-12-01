# PR-Agent Technical Architecture Handbook & Thyms-Code Integration Guide

> **Companion Documentation**: [features.md](features.md) (Complete feature inventory & Thyms-Code tracker) | [workflow.md](workflow.md) (CLI & execution lifecycles, flowcharts, sequence diagrams)

---

## Table of Contents

- [1. Project Introduction](#1-project-introduction)
- [2. Repository Structure](#2-repository-structure)
- [3. Technology Stack](#3-technology-stack)
- [4. Architecture and Component Responsibilities](#4-architecture-and-component-responsibilities)
- [5. Complete Module Inventory](#5-complete-module-inventory)
- [6. Important Source Files](#6-important-source-files)
- [7. Main Classes and Functions](#7-main-classes-and-functions)
- [8. CLI Architecture](#8-cli-architecture)
- [9. API Architecture (Webhooks, Lambda, Polling & MOSAICO A2A)](#9-api-architecture-webhooks-lambda-polling--mosaico-a2a)
- [10. GitHub Integration](#10-github-integration)
- [11. AI Architecture](#11-ai-architecture)
- [12. LLM Provider Abstraction](#12-llm-provider-abstraction)
- [13. Prompt Engineering Architecture](#13-prompt-engineering-architecture)
- [14. Context and Token Management](#14-context-and-token-management)
- [15. Configuration System](#15-configuration-system)
- [16. Database and Persistence](#16-database-and-persistence)
- [17. Testing Architecture](#17-testing-architecture)
- [18. Security Considerations](#18-security-considerations)
- [19. Third-Party Dependencies](#19-third-party-dependencies)
- [20. Licence Analysis & Code Provenance](#20-licence-analysis--code-provenance)
- [21. Installation and Setup](#21-installation-and-setup)
- [22. CLI Usage Guide](#22-cli-usage-guide)
- [23. Development and Debugging Guide](#23-development-and-debugging-guide)
- [24. Known Limitations](#24-known-limitations)
- [25. Extension Points](#25-extension-points)
- [26. Performance Considerations](#26-performance-considerations)
- [27. Thyms-Code Integration Strategy & Component Mapping](#27-thyms-code-integration-strategy--component-mapping)

---

## 1. Project Introduction

**PR-Agent** (`v0.49.0` in [`pyproject.toml`](file:///c:/Users/Rishi/Documents/pr-agent/pyproject.toml#L7)) is an open-source, community-maintained AI-powered pull request review, description, Q&A, and automation tool donated by Qodo (`README.md:240-254`). It runs via CLI, GitHub Actions, self-hosted webhook servers, AWS Lambda, GitHub Notifications polling, or as an A2A 1.0 network agent (`mosaico`), supporting 10 Git/diff providers and 10+ LLM backends through LiteLLM.

---

## 2. Repository Structure

| Directory / File | Purpose |
| --- | --- |
| `pr_agent/` | Core Python package (195 files total across submodules) |
| `pr_agent/agent/` | Central request dispatcher (`PRAgent`), `COMMAND_SPECS` registry, `enforce_request_policy` |
| `pr_agent/commands/` | All command implementations (`PRReviewer`, `PRDescription`, `PRQuestions`, `PR_LineQuestions`, `PRAddDocs`, `PRUpdateChangelog`, `PRGenerateLabels`, `PRConfig`, `PRHelpMessage`, disabled `PRHelpDocs`, `PRSimilarIssue`, ticket compliance, chunk progress) |
| `pr_agent/algo/` | Shared algorithms: token budgeting, diff compression, patch extension, YAML repair, deterministic risk, structural reach, merge verdict, auto-approval, finding state, deduplication, skills/repo context, artifacts, i18n, SSRF/ReDoS safety, `@mention` neutralization, `ai_handlers/` |
| `pr_agent/git_providers/` | Abstract `GitProvider` + 10 built-in provider adapters + diff parsing & repo settings utils |
| `pr_agent/servers/` | FastAPI/Starlette webhook servers, AWS Lambda handoff, GitHub polling bot, GitHub Action runner, Gunicorn config, body limit middleware |
| `pr_agent/mosaico/` | A2A 1.0 JSON-RPC Starlette server + `DiffInputProvider` (`mosaico_diff`) + Langfuse trace linking |
| `pr_agent/telemetry/` | Process-local OpenTelemetry tracer/meter + multiprocess Prometheus `/metrics` exporter |
| `pr_agent/identity_providers/` | Tenant/user eligibility interface (`DefaultIdentityProvider` stub) |
| `pr_agent/secret_providers/` | Cloud secret stores (`AWSSecretsManagerProvider`, `GoogleCloudStorageSecretProvider`) |
| `pr_agent/settings/` | 20 Dynaconf TOML files (defaults, prompts, ignore lists, labels, i18n) |
| `pr_agent/log/` | Loguru `CONSOLE`/`JSON` logger, analytics sink, Botocore credential redactor |
| `scripts/` | CI & tooling scripts (`generate_config_reference.py`, `check_docs_urls.py`, `structural_reach_producer.py`, `review_context/graph_bundle_ts.py`) |
| `tests/` | `unittest/` (457 files), `e2e_tests/` (6 files), `health_test/` (2 files), `packaging/` (1 file) |
| `docs/` | Docusaurus documentation site (Node.js 22) + `docs/docs/` packaged into `pr_agent/_help_docs` |
| `docker/` | Multi-stage `Dockerfile`, `Dockerfile.lambda`, and `docker/mosaico/` |
| `.github/workflows/` | CI pipelines (`build-and-test.yaml`, `pr-agent-review.yaml`, `pre-commit.yml`, `docs-ci.yaml`, `publish.yml`, `e2e_tests.yaml`, `provider-smoke.yaml`, `codeql.yml`, `release-drafter.yml`) |

---

## 3. Technology Stack

- **Runtime**: Python `>=3.12` (`pyproject.toml:10`; CI tests `3.12`, `3.13`, `3.14`; Docker ships `python:3.14.10-slim` and Lambda `python:3.14`), managed with `uv` (`0.13.10`).
- **Web & Concurrency**: `FastAPI`, `Starlette`, `starlette-context` (request-scoped isolation), `uvicorn`, `gunicorn`, `mangum` (AWS Lambda ASGI), `aiohttp`, `asyncio`.
- **LLM & Prompting**: `litellm==1.110.1`, `openai`, `anthropic`, `tiktoken`, `Jinja2==3.1.6`, `PyYAML`, `tenacity`, `pydantic`, `langfuse`.
- **Configuration & VCS**: `dynaconf`, `tomllib` (stdlib), `unidiff`, `GitPython`, `PyGithub`, `python-gitlab`, `atlassian-python-api`, `azure-devops`, `boto3`, `giteapy`.
- **Observability & Quality**: `opentelemetry-api`/`sdk`, `prometheus-client`, `loguru==0.8.0`, `ruff`, `pytest`, `pre-commit`.

---

## 4. Architecture and Component Responsibilities

```mermaid
flowchart LR
    Adapter["Adapters (CLI / Webhooks / Lambda / Polling / A2A)"] --> Context["Request Context Isolation (starlette_context deepcopy)"]
    Context --> Config["Layered Config + Security Boundaries"]
    Config --> Policy["Request Policy Gate (SKIPPED if ignored)"]
    Policy --> Agent["PRAgent Command Dispatcher"]
    Agent --> Cmd["Command Handler (e.g. PRReviewer)"]
    Cmd --> VCS["GitProvider (Read Diff / Publish Comments)"]
    Cmd --> Engine["Algo Engine (TokenBudget / Compression / Risk / YAML)"]
    Engine --> AI["LiteLLMAIHandler + Cloud Auth"]
```

- **Adapters** handle transport, signature/JWT/HMAC verification, body size caps (`RequestBodyLimitMiddleware`), and background execution.
- **`PRAgent`** enforces repository settings, request policies, argument validation, and per-PR initialization locking before running commands.
- **Commands** orchestrate business workflows without knowing HTTP/webhook details.
- **`GitProvider`** encapsulates platform APIs behind capability flags (`is_supported`, `supports_*`).
- **`algo`** contains pure domain logic: token budgeting, diff compression, risk rules, finding reconciliation, prompt rendering, and AI routing.

---

## 5. Complete Module Inventory

| Package | Key Modules | Responsibility |
| --- | --- | --- |
| `pr_agent` | `cli.py`, `cli_pip.py`, `doctor.py`, `config_loader.py`, `config_security.py`, `custom_merge_loader.py`, `command_descriptions.py` | CLI entrypoint, diagnostics, Dynaconf loader, TOML/CLI security boundaries |
| `pr_agent.agent` | `pr_agent.py`, `command_registry.py`, `request_policy.py` | Command registry (`COMMAND_SPECS`), policy evaluation, dispatch |
| `pr_agent.commands` | `pr_reviewer.py`, `pr_description.py`, `pr_questions.py`, `pr_line_questions.py`, `pr_add_docs.py`, `pr_update_changelog.py`, `pr_generate_labels.py`, `pr_config.py`, `pr_help_message.py`, `pr_help_docs.py` *(disabled)*, `pr_similar_issue.py`, `ticket_pr_compliance_check.py`, `progress_comment.py` | 11 active commands + 1 disabled command + ticket compliance & chunk progress helpers |
| `pr_agent.algo` | `pr_processing.py`, `token_budget.py`, `token_handler.py`, `git_patch_processing.py`, `file_filter.py`, `language_handler.py`, `repo_context.py`, `skills_loader.py`, `artifacts.py`, `deterministic_risk.py`, `structural_reach.py`, `merge_verdict.py`, `auto_approval.py`, `review_finding_state.py`, `inline_comment_dedup.py`, `review_merge.py`, `unchanged_diff.py`, `code_replacement.py`, `suggestion_checks.py`, `comment_identity.py`, `output_models.py`, `output_sinks.py`, `review_json_output.py`, `cli_args.py`, `model_routing.py`, `chunk_runner.py`, `findings.py`, `run_details.py`, `run_output.py`, `prompt_fragments.py`, `instruction_context.py`, `code_fence.py`, `markdown_span.py`, `command_words.py`, `setting_utils.py`, `types.py`, `utils.py`, `i18n.py`, `url_safety.py`, `user_regex.py` | Core algorithms, budgeting, risk, state markers, YAML parsing, security |
| `pr_agent.algo.mentions` | `neutralize.py`, `blocks.py`, `containers.py`, `links/autolinks.py`, `links/brackets.py` | CommonMark-aware `@mention` neutralization |
| `pr_agent.algo.ai_handlers` | `base_ai_handler.py`, `litellm_ai_handler.py`, `cloud_auth.py`, `litellm_helpers.py`, `openrouter_model_info.py`, `openai_ai_handler.py` *(cold)*, `langchain_ai_handler.py` *(cold)* | LLM invocation, cloud auth, retries, callbacks, cold legacy handlers |
| `pr_agent.git_providers` | `git_provider.py`, `__init__.py`, `utils.py`, `diff_parsing.py`, `request_timeout.py`, `github_provider.py`, `gitlab_provider.py`, `bitbucket_provider.py`, `bitbucket_server_provider.py`, `azuredevops_provider.py`, `codecommit_provider.py`, `codecommit_client.py`, `gitea_provider.py`, `gerrit_provider.py`, `local_git_provider.py`, `plain_diff_provider.py` | Base interface, lazy registry, repo settings merger, 10 providers |
| `pr_agent.servers` | `github_app.py`, `github_common.py`, `github_action_runner.py`, `github_polling.py`, `github_lambda_webhook.py`, `gitlab_webhook.py`, `gitlab_lambda_webhook.py`, `bitbucket_app.py`, `bitbucket_server_webhook.py`, `azuredevops_server_webhook.py`, `gitea_app.py`, `gerrit_server.py`, `lambda_handoff.py`, `request_body_limit.py`, `gunicorn_config.py`, `help.py`, `utils.py` | Webhook/Action/Lambda/Polling servers & shared server helpers |
| `pr_agent.mosaico` | `server.py`, `auth.py`, `card.py`, `dispatch.py`, `diff_provider.py`, `executor.py`, `env_bridge.py`, `observability.py`, `provider_registration.py`, `task_store.py` | A2A 1.0 solution agent server & supplied diff provider |
| `pr_agent.telemetry` | `config.py`, `meter.py`, `tracer.py`, `prometheus.py`, `prometheus_multiproc.py`, `registry.py`, `shutdown.py`, `types.py` | OTel spans/metrics & multiprocess Prometheus endpoint |
| `pr_agent.identity_providers` | `identity_provider.py`, `default_identity_provider.py`, `__init__.py` | Eligibility check interface |
| `pr_agent.secret_providers` | `secret_provider.py`, `aws_secrets_manager_provider.py`, `google_cloud_storage_secret_provider.py`, `__init__.py` | Cloud secret retrieval/storage |
| `pr_agent.log` | `__init__.py` | Loguru setup, analytics sink, Botocore redaction |

---

## 6. Important Source Files

- [`pr_agent/agent/pr_agent.py`](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/agent/pr_agent.py): Main request orchestrator (`PRAgent`).
- [`pr_agent/agent/command_registry.py`](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/agent/command_registry.py): Single source of truth for commands, aliases, JSON outputs, and Check Run names.
- [`pr_agent/commands/pr_reviewer.py`](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/commands/pr_reviewer.py): Largest command (2,920 lines); handles `/review` and aliased `/improve`.
- [`pr_agent/algo/ai_handlers/litellm_ai_handler.py`](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/ai_handlers/litellm_ai_handler.py): Unified LLM execution engine (4,227 lines).
- [`pr_agent/algo/token_budget.py`](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/token_budget.py): Immutable per-attempt context & output budgeting.
- [`pr_agent/git_providers/github_provider.py`](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/git_providers/github_provider.py): Full GitHub REST/GraphQL integration (3,407 lines).
- [`pr_agent/config_security.py`](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/config_security.py): Host-only vs repo vs monorepo-directory privilege boundaries.
- [`pr_agent/settings/configuration.toml`](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/configuration.toml): Authoritative defaults for all sections (658 lines).

---

## 7. Main Classes and Functions

- **`PRAgent`** (`handle_request`, `parse_command`, `prepare_command`) — `pr_agent/agent/pr_agent.py`
- **`GitProvider`** (`is_supported`, `get_diff_files`, `publish_comment`, `publish_inline_comments`, `publish_labels`) — `pr_agent/git_providers/git_provider.py`
- **`LiteLLMAIHandler`** (`chat_completion`, `prepare_model_token_limits`, `build_request_messages`, `probe_completion`) — `pr_agent/algo/ai_handlers/litellm_ai_handler.py`
- **`AttemptTokenBudget`** (`fit_optional_text`, `fit_prompt_variable`) — `pr_agent/algo/token_budget.py`
- **`TokenHandler`** (`prompt`, `count_tokens`, `limit_tokens`) — `pr_agent/algo/token_handler.py`
- **`PRReviewer`**, **`PRDescription`**, **`PRQuestions`**, **`PR_LineQuestions`**, **`PRAddDocs`**, **`PRUpdateChangelog`**, **`PRGenerateLabels`**, **`PRConfig`**, **`PRHelpMessage`**, **`PRSimilarIssue`** — `pr_agent/commands/`
- **`retry_with_fallback_models()`**, **`pr_generate_compressed_diff()`** — `pr_agent/algo/pr_processing.py`
- **`load_yaml()`**, **`try_fix_yaml()`**, **`update_settings_from_args()`** — `pr_agent/algo/utils.py`
- **`apply_repo_settings()`**, **`apply_host_settings()`** — `pr_agent/git_providers/utils.py`

---

## 8. CLI Architecture

`pr-agent` (`pr_agent/cli.py`) wraps `PRAgent` in an isolated `_cli_settings_scope` context:
- Supports hosted PR URLs (`--pr_url`), issue URLs (`--issue_url`), local checkouts (`--config.git_provider=local` with target branch), and offline patches (`--stdin` / `--diff-file` routing automatically to `PlainDiffGitProvider`).
- `--output` writes Markdown artifacts; `--json-output` validates & emits Pydantic v2 schemas (`PRReviewOutput`, `PRDescriptionOutput`, `PRQuestionsOutput`, `PRLabelsOutput`).
- `pr-agent doctor [--ping]` runs offline env/config/sink checks plus an optional live LLM ping.
- Drains background LiteLLM logging callbacks (`drain_litellm_callbacks`) before process exit so Langfuse/OTel events are not lost.

---

## 9. API Architecture (Webhooks, Lambda, Polling & MOSAICO A2A)

- **Webhook Servers** (`github_app.py`, `gitlab_webhook.py`, `bitbucket_app.py`, `bitbucket_server_webhook.py`, `azuredevops_server_webhook.py`, `gitea_app.py`, `gerrit_server.py`):
  - Built on **FastAPI + Starlette** with `RawContextMiddleware` (mandatory for per-request `starlette_context["settings"]` isolation) and `RequestBodyLimitMiddleware` (5 MiB default cap).
  - Run in production behind **Gunicorn + `UvicornWorker`** (`gunicorn_config.py` clamps workers `2..4` based on container cgroup CPU limits to avoid OOM from ~150 MB `litellm` imports per worker).
  - Deduplicate deliveries (`_completed_webhook_deliveries` TTL map) and debounce concurrent push events (`push_trigger_slot`).
- **AWS Lambda** (`github_lambda_webhook.py`, `gitlab_lambda_webhook.py`, `lambda_handoff.py`):
  - Uses `Mangum` (`lifespan="off"`). Verifies signature synchronously, then asynchronously self-invokes (`lambda:InvokeFunction`, `InvocationType="Event"`) so the webhook returns `200 OK` within seconds while the second invocation completes the review and flushes OTel (`flush_telemetry()`).
- **GitHub Polling** (`github_polling.py`):
  - Polls `/notifications` (`If-Modified-Since`) for `@mentions` on `github.polling_repositories` allowlist and spawns isolated child processes.
- **MOSAICO A2A 1.0** (`pr_agent/mosaico/`):
  - Starlette + `a2a-sdk==1.3.0` JSON-RPC server on port `9000` with `/.well-known/agent-card.json`, `GET /health`, Bearer token auth, and bounded `MosaicoTaskStore`.

---

## 10. GitHub Integration

`GithubProvider` ([github_provider.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/git_providers/github_provider.py)) supports:
- **Dual Auth**: PAT (`Auth.Token`) or GitHub App Installation (`Auth.AppInstallationAuth` with JWT RSA private key).
- **GraphQL Optimization**: Fetches file blobs in batches of 25 (`_GRAPHQL_BLOB_BATCH`) when `>= 3` blobs are needed, falling back to REST.
- **Check Runs & Statuses**: Opens `in_progress` Check Runs per auto-command (`review`, `describe`), closes with `success`/`failure`/`cancelled`; posts commit status for merge recommendations.
- **Interactive UX**: Adds/removes eyes reactions, outcome reactions, and parses checkbox clicks on `/help` or suggestion comments.
- **Safety Guards**: `IncompletePullRequestFilesError` aborts on truncated pagination; `auto_approve()` double-checks head/base SHAs after submitting approval and dismisses if raced.

---

## 11. AI Architecture

1. **Deterministic Pre-Analysis**: File filtering, language sorting, deterministic risk checks, and structural reach run *before* or *alongside* LLM calls.
2. **Model Routing (`model_routing.py`)**: Rules in `[model_routing]` override `CONFIG.MODEL` dynamically based on PR file count, diff lines, languages, or file extensions.
3. **2-Tier Resilience**: Inner Tenacity retries for transient HTTP errors (`num_retries=4`, `Retry-After` capped at 30s) + outer fallback loop across `CONFIG.FALLBACK_MODELS` (`retry_with_fallback_models`).
4. **Chunking (`ChunkRunner`)**: Splits oversized PRs across bounded async LLM calls, updates progress comments, and merges findings (`review_merge.py`) or file summaries (`pr_description.py`).

---

## 12. LLM Provider Abstraction

`LiteLLMAIHandler` ([litellm_ai_handler.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/ai_handlers/litellm_ai_handler.py)) wraps `litellm.acompletion` and `cloud_auth.py`:
- Captures request-scoped provider credentials/endpoints at handler construction so concurrent requests never cross-contaminate env vars.
- Normalizes model quirks: GPT-5/GPT-6 (`max_completion_tokens`, temperature stripping), Claude extended vs adaptive thinking (`budget_tokens` / `thinking`), Grok `reasoning_effort`, OpenRouter `:nitro`/`:floor` + live context lookup, Bedrock Guardrails + Mantle SigV4 signing, Azure AD/Entra OIDC exchange, Vertex AI WIF/ADC/impersonation guards, and Cloudflare AI Gateway detection.
- Legacy `OpenAIHandler` and `LangChainOpenAIHandler` exist as cold paths unreachable via config.

---

## 13. Prompt Engineering Architecture

- Prompts live in `pr_agent/settings/pr_*_prompts*.toml` and `prompt_fragments.toml`, all registered in `config_loader.py`.
- Rendered via Jinja2 `SandboxedEnvironment(undefined=StrictUndefined)` inside `TokenHandler.prompt()`.
- Host-only `config.system_instructions` is appended to every system prompt (`instruction_context.py`).
- Shared `<skills>` prefix (`render_skills_prefix`) is split into a separate Anthropic `cache_control: ephemeral` content block so `/review`, `/describe`, and `/ask` share cached prefixes.
- Output parsing relies on `load_yaml` + 9-stage `try_fix_yaml` repair, followed by Markdown rendering (`convert_to_markdown_v2`) and CommonMark `@mention` neutralization (`algo/mentions/`).

---

## 14. Context and Token Management

- `AttemptTokenBudget` computes per-model `input_limit` without mutating retry-shared variables, reserving output headroom and `image_input_token_allowance=4096`.
- `TokenHandler` counts tokens with `tiktoken` (`cl100k_base`) plus `model_token_count_estimate_factor=0.3` safety padding.
- `pr_generate_compressed_diff` degrades oversized PRs progressively: extended hunks -> standard hunks -> deleted/omitted file lists -> multi-chunk splitting.
- `repo_context.py` caches `AGENTS.md` / globbed files keyed on trusted commit SHA; `ticket_pr_compliance_check.py` trims ticket descriptions via `fit_related_tickets_to_prompt_budget`.

---

## 15. Configuration System

Precedence (lowest to highest):
1. Bundled 20 TOML files in `pr_agent/settings/`
2. Host `--extra_config_url` / `CONFIG.EXTRA_CONFIG_URL` TOML
3. Org `global_settings_repo` (`.pr_agent.toml`) + optional GitLab subgroup settings
4. Target repo root `.pr_agent.toml` (filtered by `REPO_HOST_ONLY_KEYS_BY_SECTION`)
5. Optional monorepo per-directory `.pr_agent.toml` (shallowest first, max 20 files, `REPO_PER_DIRECTORY_OVERRIDABLE_SECTIONS` only)
6. Environment variables (`SECTION__KEY`) — re-applied after TOML merges
7. CLI / PR comment `--section.key=value` overrides (filtered by `CLI_HOST_ONLY_KEYS_BY_SECTION`)

Note: Dynaconf merges preserve sibling keys in a section, but overlapping list/dict values **replace** rather than append/deep-merge (`AGENTS.md`).

---

## 16. Database and Persistence

PR-Agent has **no relational database**:
- **Primary State Store (Git Host Comments)**: Persistent review summaries carry hidden HTML markers (`comment_identity.py`, `review_finding_state.py`, `unchanged_diff.py`) storing reviewed commit SHAs, finding IDs, and dismissal statuses directly inside PR comments.
- **Optional Vector DBs (`/similar_issue` only)**: `LanceDB` (local/disk), `Pinecone` (cloud), or `Qdrant`.
- **In-Memory Caches**: `_repo_context_process_cache` (TTL cache), GitHub App `_completed_webhook_deliveries` & `push_trigger_slot`, and MOSAICO `MosaicoTaskStore` (bounded `OrderedDict` per owner).

---

## 17. Testing Architecture

- **Unit Suite (`tests/unittest/`, 457 files)**: Pytest with `asyncio_mode = "auto"`, stubbed AI handlers/providers, testing algorithms, parsers, security guards, and docs/config invariants (`test_config_reference.py`, `test_unreachable_code.py`).
- **Smoke Test (`tests/health_test/test_github_smoke.py`)**: Runs `/describe` end-to-end against live GitHub PR `#2940` using `StubDescribeHandler` (0 LLM cost).
- **Manual Health Test (`tests/health_test/main.py`)**: Runs live `/describe`, `/review`, `/improve` (contains stale `PR Code Suggestions` header assertion from pre-v0.51).
- **Packaging Test (`tests/packaging/test_help_docs_package.py`)**: Builds real wheel/sdist and verifies `pr_agent/_help_docs` ships intact.
- **E2E Suite (`tests/e2e_tests/`, 6 files)**: Creates real branches/PRs against GitHub/GitLab/Bitbucket/Gitea test repos.

---

## 18. Security Considerations

- **Privilege Separation**: `config_security.py` blocks repos and PR comments from altering models, secrets, `system_instructions`, `bot_display_name`, `enable_auto_approval`, `restricted_mode`, or `repo_context_sibling_repos`.
- **Untrusted PR Context Isolation**: `repo_context.py` reads `AGENTS.md` from the default/target branch (never PR head); `scripts/review_context/graph_bundle_ts.py` disables git hooks/ext-diff/network protocols and skips `.env*`/`*.pem`/`*.key`; `.github/workflows/pr-agent-review.yaml` isolates Tree-sitter parsing in a secret-free job.
- **SSRF & ReDoS**: `url_safety.py` blocks private/loopback/link-local IPs across every redirect hop; `user_regex.py` enforces pattern length caps and wall-clock timeouts.
- **Webhook & Body Hardening**: `RequestBodyLimitMiddleware` caps bodies at 5 MiB; webhook endpoints fail closed (`403`) if secrets are unconfigured; `redact_credentials` & `_redact_botocore` scrub secrets from prompts and logs.

---

## 19. Third-Party Dependencies

`uv.lock` pins **181 total packages**. Key direct dependencies from [`pyproject.toml`](file:///c:/Users/Rishi/Documents/pr-agent/pyproject.toml#L20-L92) and [`uv.lock`](file:///c:/Users/Rishi/Documents/pr-agent/uv.lock):

| Category | Packages & Locked Versions |
| --- | --- |
| **Core Runtime** | `litellm==1.110.1`, `openai==2.54.0`, `anthropic==2.6.0`, `dynaconf==3.3.5`, `fastapi==0.162.0`, `starlette==1.10.0`, `starlette-context==0.5.1`, `uvicorn==0.54.0`, `gunicorn==26.2.0`, `Jinja2==3.1.6`, `PyYAML==6.0.3`, `pydantic==2.14.3`, `pydantic-settings==2.16.2`, `aiohttp==3.14.5`, `tenacity==8.2.3`, `tiktoken==0.14.0`, `unidiff==1.0.1`, `GitPython==3.2.1`, `PyJWT==2.15.1`, `loguru==0.8.0`, `ujson==6.1.0`, `urllib3==2.8.0`, `certifi==2026.10.23`, `filelock==4.2.10`, `regex==2026.11.7`, `html2text==2025.4.15`, `langfuse==4.18.0`, `opentelemetry-api==1.45.2`, `opentelemetry-sdk==1.45.2`, `opentelemetry-exporter-otlp-proto-http==1.45.2`, `prometheus-client==0.26.0` |
| **Provider Extras** | `PyGithub==2.10.0` (`github`), `python-gitlab==8.6.0` (`gitlab`), `atlassian-python-api==5.0.5` (`bitbucket`), `azure-devops==7.1.0b4` + `azure-identity==1.27.0` (`azure`), `boto3==1.43.126` (`codecommit`/`lambda`), `giteapy==1.0.8` (`gitea`), `google-cloud-storage==3.12.0` (`google`), `a2a-sdk==1.3.0` (`mosaico`), `mangum==0.22.0` (`lambda`), `opentelemetry-exporter-otlp-proto-grpc==1.45.2` (`otel-grpc`), `langchain-openai==1.7.4` (`langchain`) |
| **Dependency Groups** | `similar-issue`: `pandas==3.1.1`, `pinecone==10.3.0`, `lancedb==0.41.0`, `qdrant-client==1.20.0`; `dev`: `pytest==9.2.0`, `ruff==0.17.5`, etc.; `scripts/review_context/requirements.txt`: `tree-sitter==0.26.0`, `tree-sitter-language-pack==1.22.1` |

---

## 20. Licence Analysis & Code Provenance

### Verified Repository Licenses & Provenance Notices
- **Main Project License ([`LICENSE`](file:///c:/Users/Rishi/Documents/pr-agent/LICENSE#L1-L21))**: **MIT License**, `Copyright (c) 2026 The PR Agent`. Permits commercial use, modification, distribution, and sublicensing, subject to retaining the copyright notice and MIT permission notice in copies or substantial portions.
- **MOSAICO Sub-License ([`docker/mosaico/LICENSE`](file:///c:/Users/Rishi/Documents/pr-agent/docker/mosaico/LICENSE#L1-L21))**: Identical **MIT License**, `Copyright (c) 2026 The PR Agent`.
- **In-Code Provenance Citations**:
  - [`pr_agent/algo/language_handler.py`](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/language_handler.py#L1-L27): Language extension table cites `bigcode-project/bigcode-dataset` (`programming-languages-to-file-extensions.json`); bad-extensions list cites `EleutherAI/github-downloader` (`download_repo_text.py`).
  - [`scripts/review_context/README.md`](file:///c:/Users/Rishi/Documents/pr-agent/scripts/review_context/README.md#L5): Context builder, instructions, and hardening tests cite import from `IsmaelMartinez/pr-agent` (`review-context-builder`, commit `3dcc022`).

### Third-Party Dependency Licenses & Legal Review Flags
Because this environment does not have a synced `.venv` or network access to PyPI, exact SPDX license expressions of the **180 third-party packages in `uv.lock` are `UNKNOWN` locally** and **must be verified** (`uv sync && uv run pip-licenses` or SBOM scan) before redistributing Python bundles or Docker images. In particular, flag these packages for legal review:

1. **`html2text` (`2025.4.15`, core runtime dependency)**: Historically distributed under GPL-3.0 upstream; **verify exact license before bundling PR-Agent Python code into proprietary/commercial distributions** (Thyms should NOT copy/bundle `html2text` — replace with MIT-licensed Markdown/HTML parsers in TypeScript).
2. **`PyGithub` (`2.10.0`) & `python-gitlab` (`8.6.0`)**: Historically LGPL-3.0 upstream; verify distribution/linking obligations if shipping Python containers vs SaaS API execution.
3. **`certifi` (`2026.10.23`)**: Historically MPL-2.0; verify file-level notice obligations if redistributing.
4. **Cloud & Vector SDKs (`pinecone`, `atlassian-python-api`, `azure-devops`, `giteapy`, `qdrant-client`, `lancedb`, `tree-sitter-language-pack`)**: Verify individual wheel licenses and individual tree-sitter grammar licenses (`scripts/review_context/requirements.txt`) before redistribution.

**Safe Reuse Guidance for Thyms-Code**: Reimplementing PR-Agent's **MIT-licensed algorithms, prompts, and architectural patterns natively in TypeScript** inside Thyms avoids all Python transitive dependency licensing risks while preserving MIT attribution obligations where PR-Agent text/prompts/tables are adapted.

---

## 21. Installation and Setup

1. Install Python `>=3.12` and `uv` (matching `tool.uv.required-version` in `pyproject.toml`).
2. Sync runtime + dev dependencies from `uv.lock`: `uv sync` (or `uv sync --extra all` for all Git providers).
3. Configure secrets via environment variables (`OPENAI__KEY`, `GITHUB__USER_TOKEN`, etc.) or gitignored `.secrets.toml` (never commit secrets).
4. Verify setup: `PYTHONPATH=. uv run pr-agent doctor --ping`.

---

## 22. CLI Usage Guide

- **Review a GitHub PR**: `PYTHONPATH=. uv run pr-agent --pr_url https://github.com/org/repo/pull/123 review`
- **Describe a PR + JSON export**: `PYTHONPATH=. uv run pr-agent --pr_url https://github.com/org/repo/pull/123 --json-output desc.json describe`
- **Offline unified diff review**: `git diff main...HEAD | PYTHONPATH=. uv run pr-agent --stdin --json-output - review`
- **Local branch review**: `PYTHONPATH=. uv run pr-agent --config.git_provider=local --pr_url main review`
- **Ask a question**: `PYTHONPATH=. uv run pr-agent --pr_url https://github.com/org/repo/pull/123 ask "Are there any race conditions?"`

---

## 23. Development and Debugging Guide

- **Run unit suite**: `PYTHONPATH=. uv run pytest tests/unittest -v`
- **Run packaging guard**: `uv run pytest -q tests/packaging/test_help_docs_package.py`
- **Lint & pre-commit**: `uv run ruff check --fix <paths>` and `uvx pre-commit run --files <paths>`
- **Regenerate config reference**: `python scripts/generate_config_reference.py /tmp/ref.md` and diff against `docs/docs/usage-guide/configuration_reference.md` (and update hard-coded active key count in `tests/unittest/test_config_reference.py` when adding keys).
- **Verify docs links**: Build Docusaurus in `docs/` (`npm ci && npm run build`) and run `python3 scripts/check_docs_urls.py`.
- **Debug verbosity**: Set `CONFIG__VERBOSITY_LEVEL=2` and `CONFIG__LOG_LEVEL=DEBUG` (remember `LITELLM__TURN_OFF_MESSAGE_LOGGING=true` suppresses prompt/diff logs).

---

## 24. Known Limitations

- **No Relational DB**: Comment-marker persistence hits provider character limits (65 KB GitHub, 31 KB BB Cloud, 10 KB CodeCommit) and lacks cross-PR analytics queries.
- **YAML Output Fragility**: LLM responses still rely on YAML + 500-line heuristic repair (`try_fix_yaml`) instead of native JSON Schema `response_format`.
- **Single-Language Suggestion Compilation**: Only Python suggestions verify syntax via `compile()`; TypeScript/Go/Rust/Java suggestions lack AST/compiler checks.
- **Disabled `/help_docs`**: Unavailable until `#2445` clone-target credential isolation is resolved.
- **`/similar_issue` Debt**: Hardcoded to GitHub + `text-embedding-ada-002` + external vector DBs.
- **Deprecated `/improve`**: Folded into `/review`; `tests/health_test/main.py` still carries a stale header check.

---

## 25. Extension Points

1. **Custom Git Providers**: Subclass `GitProvider` and register via `register_git_provider(id, cls)`.
2. **Custom AI Handlers**: Subclass `BaseAiHandler` and pass via `PRAgent(ai_handler=...)`.
3. **Custom Commands**: Add `CommandSpec` to `COMMAND_SPECS` + command class + TOML prompt registered in `config_loader.py`.
4. **Skills & Context**: Drop `SKILL.md` / `AGENTS.md` files or prebuilt CI artifacts (`[artifacts]`) without modifying PR-Agent code.
5. **Identity & Secret Providers**: Subclass `IdentityProvider` / `SecretProvider`.

---

## 26. Performance Considerations

- **Memory Footprint**: `litellm` adds ~150 MB per worker process; `gunicorn_config.py` caps Uvicorn workers (`2..4`) based on cgroup CPU limits.
- **GraphQL Blob Batching**: `GithubProvider` batches 25 file reads per GraphQL call (used when `>= 3` files are needed); `GitLabProvider` batches 10 blobs under a 5s/20MB budget.
- **Token & Cache Efficiency**: `AttemptTokenBudget` avoids wasted HTTP calls on oversized contexts; Anthropic skills prefix splitting (`#4007`) enables prompt cache hits across `/review`, `/describe`, and `/ask`.
- **Startup & Env**: Pin `LITELLM_LOCAL_MODEL_COST_MAP=True` in Docker/CI to eliminate remote cost-map fetches at import time.

---

## 27. Thyms-Code Integration Strategy & Component Mapping

### Architecture Comparison: PR-Agent vs. Thyms-Code

| Dimension | PR-Agent (Observed) | Thyms-Code (Target Architecture) | Integration Implication |
| --- | --- | --- | --- |
| **Language / Runtime** | Python `>=3.12` | TypeScript / Node.js (npm workspaces) | Prefer native TS reimplementation for core review/audit/diff/LLM logic to keep one unified toolchain and avoid Python `litellm`/`html2text` deps. |
| **Frontend** | None (PR comments only) | React + Vite | Expose rich interactive findings, risk breakdowns, Q&A threads, and config UI directly in React while syncing summaries to GitHub PRs. |
| **API & Workers** | FastAPI + `BackgroundTasks` / Lambda | Node.js API + Background Worker | Replace FastAPI + in-memory push slots with Node.js webhook ingestion + durable worker queue. |
| **Persistence** | Hidden HTML markers in PR comments | PostgreSQL | **Huge advantage**: store review runs, findings, dismissals, Q&A history, policies, and `pgvector` embeddings in PostgreSQL instead of fragile HTML markers. |
| **VCS Integration** | 10 providers (`GitProvider`) | Existing GitHub App | Keep Thyms's existing GitHub App; adopt PR-Agent's capability flags, GraphQL batching, Check Runs, and incomplete-pagination guards. |
| **Primary Goal** | General PR automation | AI code review + security auditing | Prioritize `/review`, deterministic risk engine, structural reach, SSRF/ReDoS hardening, and AST-verified suggestions. |

### Component Mapping Table

| PR-Agent Component | PR-Agent Source Path | Thyms Target Package | Required Adaptation | Dependencies | Priority |
| --- | --- | --- | --- | --- | --- |
| Unified PR Review (`/review`) | `pr_agent/commands/pr_reviewer.py`, `algo/review_merge.py`, `algo/review_finding_state.py` | `packages/review-engine`, `apps/worker`, `apps/web` | **Reimplement natively in TS**. Replace YAML + `try_fix_yaml` with Zod JSON Schema structured outputs; persist finding states in PostgreSQL; post GitHub review + sync React UI. | GitHub App, LLM Router, Diff Engine, Token Budgeter, PostgreSQL | **P0 (Critical)** |
| Deterministic Risk & Merge Verdict | `pr_agent/algo/deterministic_risk.py`, `algo/merge_verdict.py`, `algo/auto_approval.py` | `packages/security-audit`, `apps/worker`, `apps/web` | **Reimplement natively in TS**. Expand rules for Thyms security auditing (lockfiles, CI permissions, secrets, migrations); store risk checks in Postgres; drive GitHub Check Runs. | Diff Engine, PostgreSQL, GitHub App | **P0 (Critical)** |
| Token Budgeter & Compression | `pr_agent/algo/token_budget.py`, `token_handler.py`, `pr_processing.py`, `chunk_runner.py` | `packages/context-budgeter`, `apps/worker` | **Reimplement natively in TS**. Port immutable `AttemptTokenBudget`, language-sorted greedy packing, progressive hunk degradation, and worker chunk fan-out. | `js-tiktoken`, Diff Engine, Worker Queue | **P0 (Critical)** |
| Diff Engine & Suggestion Validator | `pr_agent/algo/git_patch_processing.py`, `git_providers/diff_parsing.py`, `algo/code_replacement.py`, `algo/file_filter.py` | `packages/diff-engine` | **Reimplement natively in TS**. Parse unified diffs, port ignore/lockfile filters, re-indentation, and add TS/JS/Python AST syntax checks before emitting ` ```suggestion `. | TS diff parser, `re2`, AST validator | **P0 (Critical)** |
| LLM Router & 2-Tier Fallbacks | `pr_agent/algo/ai_handlers/litellm_ai_handler.py`, `model_routing.py` | `packages/llm-router` | **Reimplement natively in TS** (or **Python sidecar** only if complex AWS IMDS/Vertex WIF auth is needed). Implement Retry-After backoff, fallback chain, and prompt cache breakpoints. | `openai`, `@anthropic-ai/sdk`, `@google/genai` | **P0 (Critical)** |
| Security Guardrails (SSRF/ReDoS/Config) | `pr_agent/algo/url_safety.py`, `user_regex.py`, `config_security.py`, `request_policy.py` | `packages/security-utils`, `packages/policy`, `apps/api` | **Reimplement natively in TS**. Port DNS IP-hop SSRF check, `re2` regex budgets, 5 MiB body limit, credential redactor, and host-vs-repo config boundaries. | `re2`, Node `dns/promises`, Zod | **P0 (Critical)** |
| GitHub App Hardening & Check Runs | `pr_agent/git_providers/github_provider.py`, `servers/github_app.py` | `apps/api`, `apps/worker` (existing GitHub App) | **Adapt into existing Thyms adapter**. Add GraphQL batch blob reads, incomplete file pagination guard, Check Run lifecycle, and push-trigger debounce. | Existing GitHub App (Octokit) | **P0 (Critical)** |
| PR Description (`/describe`) | `pr_agent/commands/pr_description.py`, `settings/pr_description*_prompts.toml` | `packages/review-engine`, `apps/worker` | **Reimplement natively in TS**. Use Zod structured output, chunked large-PR summarization, Mermaid sanitizer, and HTML marker preservation. | LLM Router, Diff Engine, Token Budgeter | **P1 (High)** |
| PR Q&A (`/ask` & `/ask_line`) | `pr_agent/commands/pr_questions.py`, `pr_line_questions.py` | `apps/api`, `apps/worker`, `apps/web` | **Reimplement natively in TS**. Support both GitHub inline/issue comments and React UI chat backed by Postgres `pr_qa_threads`. | LLM Router, SSRF Guard, PostgreSQL | **P1 (High)** |
| Structural Reach & Graph Context | `scripts/structural_reach_producer.py`, `scripts/review_context/graph_bundle_ts.py` | `packages/security-audit`, `apps/worker` (or **CLI subprocess** in sandbox) | **CLI subprocess (isolated) or TS engine**. Run `graph_bundle_ts.py` inside a secret-free sandbox container for 30-language Tree-sitter reach, or implement native TS/Python AST graph. | `web-tree-sitter` or isolated Python sandbox | **P1 (High)** |
| Agent Skills & Repo Context | `pr_agent/algo/skills_loader.py`, `algo/repo_context.py` | `packages/context-engine`, `apps/worker`, `apps/web` | **Reimplement natively in TS**. Fetch `AGENTS.md` / `SKILL.md` strictly from default branch, enforce line/glob caps, and combine with Postgres org rules. | GitHub App, PostgreSQL | **P1 (High)** |
| Prompt Safety & Mention Guard | `pr_agent/algo/instruction_context.py`, `algo/mentions/*`, `algo/i18n.py` | `packages/prompts`, `packages/markdown-utils` | **Reimplement natively in TS**. Port CommonMark `@mention` zero-width neutralizer (`@\u200b`) and host-locked system prompt suffix. | Markdown scanner | **P1 (High)** |
| Plain-Diff CLI & Smoke Harness | `pr_agent/cli.py`, `doctor.py`, `plain_diff_provider.py`, `tests/health_test/test_github_smoke.py` | `apps/cli`, `tests/` | **Reimplement natively in TS**. Build `thyms doctor` and `--diff-file` / `--json-output` CLI for offline testing & CI regression suites. | Diff Engine, Zod | **P1 (High)** |
| Labels, Docs & Changelog | `pr_agent/commands/pr_generate_labels.py`, `pr_add_docs.py`, `pr_update_changelog.py` | `packages/review-engine`, `apps/worker` | **Reimplement natively in TS** as secondary worker tasks with enum-constrained labels and optimistic SHA commits. | LLM Router, GitHub App | **P2 (Medium)** |
| Ticket Context & Similar Issues | `pr_agent/commands/ticket_pr_compliance_check.py`, `pr_similar_issue.py` | `packages/ticket-sync`, `packages/vector-search`, `apps/worker` | **Reimplement natively in TS**. Replace Pinecone/Qdrant/LanceDB with **PostgreSQL `pgvector`** and modern embeddings; add Jira/Linear adapters. | PostgreSQL (`pgvector`), Tracker APIs | **P2 (Medium)** |
| Observability | `pr_agent/telemetry/*`, `pr_agent/log/__init__.py` | `packages/observability` | **Reimplement natively in TS**. Use `@opentelemetry/api` + `prom-client` + Pino JSON logger with secret scrubbing. | OTel JS SDK, Pino | **P2 (Medium)** |
| Legacy / Cold / Disabled Paths | `PRHelpDocs`, `OpenAIHandler`, `LangChainOpenAIHandler`, `PRCodeSuggestions` (removed), `html2text`, `DefaultIdentityProvider` | **None** | **REJECT**: `/help_docs` has security issue `#2445`; `/improve` is deprecated; `html2text` has GPLv3 risk; cold handlers lack features; `DefaultIdentityProvider` is a stub. | N/A | **Reject** |
| Non-GitHub Providers & MOSAICO | `gitlab_provider.py`, `bitbucket_*`, `azuredevops_*`, `gitea_*`, `gerrit_*`, `codecommit_*`, `pr_agent/mosaico/*` | `packages/vcs-adapters` (future) | **Defer / Reusable Adapter**. Keep Thyms focused on GitHub App; design `VcsProvider` capability interface so GitLab/ADO or A2A can be added later without refactoring core. | Provider SDKs | **P3 (Future)** |

### Ordered Implementation Roadmap for Thyms-Code

1. **Phase 1 — Foundation & Security Core (Weeks 1–2)**:
   - Implement `packages/security-utils` (SSRF IP-hop validator, `re2` regex budgets, credential redactor) and `packages/config` (Zod schema separating Host vs. Repo vs. Monorepo-dir settings).
   - Implement `packages/diff-engine` (unified diff parser, lockfile/generated/ignore filters, hunk line mapper, re-indentation helper).
   - Build `apps/cli` (`doctor` + `--diff-file` + `--json-output`) and a `StubLlmHandler` smoke test suite so every downstream feature is testable without GitHub/LLM spend.
2. **Phase 2 — LLM Router, Token Budgeter & Deterministic Audit (Weeks 3–4)**:
   - Build `packages/llm-router` with Retry-After backoff, fallback model queue, conditional routing, and Anthropic cache breakpoints.
   - Port `AttemptTokenBudget` and language-sorted greedy diff compression (`packages/context-budgeter`).
   - Implement `packages/security-audit` (deterministic risk rules, `MergeVerdict`, and optional isolated Tree-sitter structural reach).
3. **Phase 3 — Core PR Workflows & Postgres Persistence (Weeks 5–7)**:
   - Create PostgreSQL tables (`review_runs`, `review_findings`, `finding_events`, `pr_qa_threads`, `repo_policies`).
   - Implement `/review` (Zod JSON Schema output, AST-checked committable suggestions, inline dedup, persistent finding reconciliation) + `/describe` (chunked large PRs, Mermaid sanitizer) + `/ask` & `/ask_line`.
   - Integrate with Thyms's existing GitHub App (GraphQL batch reads, incomplete file pagination guard, Check Runs, push debounce) and expose findings/risk/Q&A views in Thyms's React + Vite UI.
4. **Phase 4 — Context Enrichment & Secondary Automations (Weeks 8+)**:
   - Add trusted default-branch `AGENTS.md` / `SKILL.md` loading, `pgvector`-backed similar issues, Jira/Linear ticket compliance, `/generate_labels`, `/add_docs`, and `/update_changelog`.
