# PR-Agent Complete CLI Working Model & Execution Workflows

> **Companion Documentation**: [features.md](features.md) (Complete feature inventory & Thyms-Code tracker) | [pr-agent.md](pr-agent.md) (Technical architecture handbook, module inventory, license provenance, Thyms-Code mapping)

---

## Table of Contents

- [1. Corrected Overall Execution Architecture](#1-corrected-overall-execution-architecture)
- [2. Deep Dive into the CLI & Request Pipeline](#2-deep-dive-into-the-cli--request-pipeline)
  - [2.1 CLI Entry Point & Argument Parsing](#21-cli-entry-point--argument-parsing)
  - [2.2 Command Registration & Dispatch](#22-command-registration--dispatch)
  - [2.3 Configuration Loading & Environment Variables](#23-configuration-loading--environment-variables)
  - [2.4 Authentication & Git Provider Initialization](#24-authentication--git-provider-initialization)
  - [2.5 Repository, Pull Request & Issue Identification](#25-repository-pull-request--issue-identification)
  - [2.6 Diff Fetching, File Filtering & Dynamic Context](#26-diff-fetching-file-filtering--dynamic-context)
  - [2.7 Context Construction & Token Budgeting](#27-context-construction--token-budgeting)
  - [2.8 Prompt Generation & LLM Invocation](#28-prompt-generation--llm-invocation)
  - [2.9 Response Parsing, Review Generation & GitHub Publishing](#29-response-parsing-review-generation--github-publishing)
  - [2.10 Exit Codes, Error Handling & Logging](#210-exit-codes-error-handling--logging)
- [3. Complete CLI Command Reference (All Commands)](#3-complete-cli-command-reference-all-commands)
  - [3.1 `review` / `review_pr`](#31-review--review_pr)
  - [3.2 `describe` / `describe_pr`](#32-describe--describe_pr)
  - [3.3 `improve` / `improve_code` (Deprecated Alias)](#33-improve--improve_code-deprecated-alias)
  - [3.4 `ask` / `ask_question`](#34-ask--ask_question)
  - [3.5 `ask_line`](#35-ask_line)
  - [3.6 `add_docs`](#36-add_docs)
  - [3.7 `update_changelog`](#37-update_changelog)
  - [3.8 `generate_labels`](#38-generate_labels)
  - [3.9 `similar_issue`](#39-similar_issue)
  - [3.10 `config` / `settings`](#310-config--settings)
  - [3.11 `help`](#311-help)
  - [3.12 `doctor`](#312-doctor)
  - [3.13 `help_docs` (Disabled)](#313-help_docs-disabled)
- [4. Mermaid Architecture, Lifecycle & Sequence Diagrams](#4-mermaid-architecture-lifecycle--sequence-diagrams)
  - [4.1 Overall PR-Agent Architecture](#41-overall-pr-agent-architecture)
  - [4.2 CLI Startup & Command Execution](#42-cli-startup--command-execution)
  - [4.3 Pull Request Review Lifecycle](#43-pull-request-review-lifecycle)
  - [4.4 AI Request & Response Lifecycle](#44-ai-request--response-lifecycle)
  - [4.5 Code Suggestion Lifecycle](#45-code-suggestion-lifecycle)
  - [4.6 Configuration Loading & Security Precedence](#46-configuration-loading--security-precedence)
  - [4.7 GitHub Authentication & API Interaction](#47-github-authentication--api-interaction)
  - [4.8 Error & Retry Handling](#48-error--retry-handling)

---

## 1. Corrected Overall Execution Architecture

A common misconception is that PR-Agent parses command arguments first, then loads configuration, then initializes the provider. **Verification of [`PRAgent.handle_request`](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/agent/pr_agent.py) and [`pr_agent/cli.py`](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/cli.py) shows a stricter security-first sequence**:

1. **CLI / Webhook Entrypoint** (`cli.py::run()` or FastAPI/Lambda/MOSAICO server) creates an **isolated request-scoped settings copy** (`starlette_context.context["settings"] = copy.deepcopy(global_settings)`).
2. **`apply_repo_settings(pr_url)` runs FIRST** (before parsing user command arguments!):
   - Loads trusted host settings (`--extra_config_url` / `CONFIG.EXTRA_CONFIG_URL`).
   - Instantiates the `GitProvider` (`get_git_provider_with_context(pr_url)`), which authenticates and fetches PR/repo metadata.
   - Fetches and merges org-level (`global_settings_repo`), optional GitLab subgroup, repo-root `.pr_agent.toml`, and optional monorepo per-directory `.pr_agent.toml` layers (filtering out host-only keys via `config_security.py`), then re-applies environment variables.
3. **`enforce_request_policy(pr_url)` runs SECOND**: checks ignore/include regex rules (`title`, `sender`, `repo`, `branch`, `labels`). If rejected, returns `RequestOutcome.SKIPPED` immediately without running AI or parsing untrusted command args.
4. **Command Parsing & Arg Validation**: splits command tokens (`parse_command`), resolves alias (`resolve_command` in `command_registry.py`), checks `CliArgs.validate_user_args` against `CLI_HOST_ONLY_KEYS_BY_SECTION`, and mutates request-scoped settings via `update_settings_from_args`.
5. **Command Instantiation & Execution**: acquires per-PR initialization lock (`_serialize_command_initialization`), instantiates the command class (`PRReviewer`, `PRDescription`, etc.), and awaits `command.run()`.
6. **Diff + Context + Token Budget + LLM Loop**: fetches/filters diffs (`get_diff_files`), builds repo/skills/ticket/artifact context, computes per-attempt `AttemptTokenBudget`, runs `retry_with_fallback_models` -> `LiteLLMAIHandler.chat_completion`, parses YAML, validates suggestions, publishes comments/reviews/statuses or writes `--output` / `--json-output`, and drains LiteLLM callbacks & OTel telemetry.

---

## 2. Deep Dive into the CLI & Request Pipeline

### 2.1 CLI Entry Point & Argument Parsing

- **Installed Console Script**: Declared in [`pyproject.toml`](file:///c:/Users/Rishi/Documents/pr-agent/pyproject.toml#L96-L97) as `pr-agent = "pr_agent.cli:run"`.
- **Parser**: [`set_parser()`](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/cli.py#L172-L239) in [pr_agent/cli.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/cli.py) uses `argparse.ArgumentParser` with:
  - `--version` (prints version from `run_output.get_version()` and exits `0`).
  - Target flags: `--pr_url`, `--issue_url`, `--diff-file`, `--stdin`.
  - Config flags: `--config-branch` (branch for `.pr_agent.toml`), `--extra_config_url` (host TOML path or HTTP(S) URL).
  - Output flags: `--output` (Markdown file path), `--json-output` (structured JSON path or `-` for stdout).
  - Positional `command` (choices: `[*commands, *DOCTOR_COMMANDS]`, default `"review"`) and `rest` (`argparse.REMAINDER` for `--section.key=value` overrides or question text).
- **Validation Guards**:
  - Rejects combining `--stdin` with `--diff-file`, or combining plain-diff flags with `--pr_url` / `--issue_url`.
  - Validates `--output` and `--json-output` support against `COMMAND_SPECS` before running (`_validate_output_options`).
  - Plain-diff text size and file safety checks prevent reading non-regular files or unbounded streams.

### 2.2 Command Registration & Dispatch

- Defined in [`pr_agent/agent/command_registry.py`](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/agent/command_registry.py#L50-L89) via `COMMAND_SPECS: dict[str, CommandSpec]`.
- `pr_agent/agent/pr_agent.py` builds `command2class` and `commands` directly from `COMMAND_SPECS`, while [`DOCTOR_COMMANDS`](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/doctor.py#L35) (`("doctor",)`) is handled directly in `cli.py` before `PRAgent` is instantiated.
- **Aliases**: `review_pr -> review`, `describe_pr -> describe`, `improve` / `improve_code -> PRReviewer` (deprecated alias), `ask_question -> ask`, `settings -> config`.
- **Disabled Command**: `"help_docs"` is commented out of `COMMAND_SPECS` pending security review (`#2445`).

### 2.3 Configuration Loading & Environment Variables

- [`pr_agent/config_loader.py`](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/config_loader.py) configures a global `Dynaconf` object with:
  - `envvar_prefix=False`, `load_dotenv=False`, `AUTO_CAST_FOR_DYNACONF=false` (set in `pr_agent/log/__init__.py:3` and `git_providers/utils.py:411`).
  - `loaders=['pr_agent.custom_merge_loader', 'dynaconf.loaders.env_loader']`.
  - 20 bundled TOML files (`configuration.toml`, `ignore.toml`, `custom_labels.toml`, `prompt_fragments.toml`, `generated_code_ignore.toml`, `language_extensions.toml`, `pr_*_prompts*.toml`, `pr_add_docs.toml`, `pr_custom_labels.toml`, `i18n/en.toml`, `.secrets.toml` if present).
- **Environment Variable Mapping**: Double-underscore syntax maps nested keys: e.g. `OPENAI__KEY`, `GITHUB__USER_TOKEN`, `CONFIG__MODEL`, `CONFIG__EXTRA_CONFIG_URL`, `LITELLM__ENABLE_CALLBACKS`. `PR_AGENT_EXTRA_CONFIG_AUTH_HEADER` supplies auth headers (`Header: Value`) for remote `extra_config_url` fetches.
- **Security Validation**: [`custom_merge_loader.py`](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/custom_merge_loader.py) caps TOML size at 100 MB, recursion depth at 50, and forbids Dynaconf meta-directives (`includes`, `preload`, `dynaconf_merge`, `loaders`, `settings_module`, `envvar_prefix`).

### 2.4 Authentication & Git Provider Initialization

- `get_git_provider_with_context(pr_url)` in [`pr_agent/git_providers/__init__.py`](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/git_providers/__init__.py) consults `settings.config.git_provider` (or forces `"plain-diff"` if `plain_diff.content` is populated) and lazily imports the provider class from `_BUILTIN_GIT_PROVIDERS` (or custom `register_git_provider`, e.g., `"mosaico_diff"`).
- **GitHub Client Creation (`GithubProvider._get_github_client`)**:
  - `GITHUB.DEPLOYMENT_TYPE == "user"` (default for CLI): reads `GITHUB.USER_TOKEN` -> `PyGithub.Auth.Token(token)`.
  - `GITHUB.DEPLOYMENT_TYPE == "app"`: reads `GITHUB.APP_ID`, `GITHUB.PRIVATE_KEY`, and `context["installation_id"]` -> `PyGithub.Auth.AppInstallationAuth(Auth.AppAuth(...), installation_id)`.
  - Builds `Github(auth=..., base_url=GITHUB.BASE_URL, per_page=100, seconds_between_requests=..., seconds_between_writes=..., retry=GithubRetry(...))`.
- **Other Providers**: GitLab (`GITLAB.PERSONAL_ACCESS_TOKEN` + `oauth_token`/`private_token`), Bitbucket Cloud (`BITBUCKET.BEARER_TOKEN`/`BASIC_TOKEN`), Bitbucket Server (`BEARER_TOKEN` or `USERNAME`/`PASSWORD`), Azure DevOps (PAT/Managed Identity), Gitea (`GITEA.PERSONAL_ACCESS_TOKEN`), Gerrit (`GIT_CONFIG_COUNT` HTTP header / SSH), CodeCommit (Boto3 IAM).

### 2.5 Repository, Pull Request & Issue Identification

- **GitHub**: `_get_url_resource(pr_url)` checks path segments (`pull`/`pulls` vs `issues`). `_parse_pr_url` extracts `(owner/repo, pr_number)` supporting `github.com`, `api.github.com/repos/...`, and GHES URLs. `_get_pr_retrying_transient_errors` retries 5xx/connection errors with `(1, 2, 4)s` backoff when `github.api_retries == 0`.
- **Plain-Diff & Local**: Plain-diff uses sentinel URL (`"plain-diff://stdin"` or `"plain-diff://file"`) and `PullRequestMimic`. Local provider locates `.git` root via `_find_repository_root()` and compares `HEAD` against `<target_branch>`.

### 2.6 Diff Fetching, File Filtering & Dynamic Context

1. **`get_diff_files()`** fetches changed files from the provider API (or parses `unidiff` for plain-diff / `GitPython` for local).
   - GitHub batches blob reads via GraphQL (`_GRAPHQL_BLOB_BATCH = 25`) whenever `>= 3` files are needed, falling back to REST `get_contents`.
   - Incomplete file pagination raises `IncompletePullRequestFilesError` (or `GitLabDiffNotReadyError` with `(2, 5, 10)s` retry on GitLab).
2. **Filtering (`file_filter.py`, `language_handler.py`)**:
   - Excludes `ignore.glob`, `ignore.regex` (bounded by `UserRegexBudget`), lockfiles (`AUTO_GENERATED_FILES_EXACT`), minified/map files, `bad_extensions`, and generated code banners (`generated_code_ignore.toml`).
3. **Patch Extension (`git_patch_processing.py::extend_patch`)**:
   - If `allow_dynamic_context=true` and extension not in `patch_extension_skip_types` (`.md`, `.txt`), expands up to `max_extra_lines_before_dynamic_context` (10) lines before each hunk to capture enclosing function/class signatures, plus explicit `patch_extra_lines_before`/`after`.

### 2.7 Context Construction & Token Budgeting

- **Auxiliary Context**:
  - `get_repo_context` loads `AGENTS.md` (and globs/sibling files) from default/target branch.
  - `get_skills_context` loads `SKILL.md` files for active command.
  - `extract_and_cache_pr_tickets` fetches linked GitHub/GitLab/ADO/Jira/Asana/Linear tickets.
  - `inject_artifact_context` loads sanitized CI artifacts (e.g., `graph_bundle_ts.py` output).
- **Token Budgeting (`AttemptTokenBudget` in `token_budget.py`)**:
  - Calls `ai_handler.prepare_model_token_limits(model)` (handles OpenRouter live `/models` window lookup).
  - Computes `input_limit = min(model_window, config.max_model_tokens) - output_reserve - image_allowance`.
  - `pr_generate_compressed_diff` sorts files by repo's dominant languages (`sort_files_by_main_languages`) and greedily packs extended -> standard -> deleted-only -> filename-only patches. If a single call still overflows and chunking is enabled, `get_pr_multi_files_diff` + `ChunkRunner` splits files across bounded async chunks.

### 2.8 Prompt Generation & LLM Invocation

1. **Template Rendering**: `TokenHandler.prompt()` renders Jinja2 system/user strings from `settings.pr_*_prompts` inside `SandboxedEnvironment(undefined=StrictUndefined)`.
2. **Protected Instructions**: `LiteLLMAIHandler.build_request_messages()` calls `append_protected_system_instructions(system)` (host-locked `config.system_instructions`), combines system+user for `user_message_only_models` or `custom_reasoning_model`, and splits system prompt blocks for Anthropic skills prompt caching (`_split_system_prompt_for_skills_cache`).
3. **Execution (`retry_with_fallback_models` -> `LiteLLMAIHandler.chat_completion`)**:
   - Outer loop iterates `[primary_or_routed_model, *config.fallback_models]`.
   - Inner Tenacity `@retry` retries transient HTTP 429/5xx/timeouts up to `config.num_retries` (default `4`), honoring `Retry-After` headers (up to 30s).
   - Model-specific parameter bridges normalize GPT-5/6 (`max_completion_tokens`, temperature), Claude extended/adaptive thinking, Grok `reasoning_effort`, Bedrock Guardrails, and Azure/Vertex/AWS IMDS auth.

### 2.9 Response Parsing, Review Generation & GitHub Publishing

1. **Parsing**: `load_yaml()` strips fences and runs `_load_yaml_initial` (`CSafeLoader`/`SafeLoader`), falling back to `_extract_labelled_yaml_block` and 9-stage `try_fix_yaml` repair.
2. **Validation & Deduplication**:
   - Code suggestions map target lines (`find_line_number_of_relevant_line_in_file`), re-indent (`reindent_to_line`), verify Python syntax (`python_replacement_compiles`), and deduplicate against existing review threads (`dedupe_inline_comments`).
   - Deterministic risk checks + structural reach + human dismissals (`review_finding_state.py`) merge into the final Markdown and `MergeVerdict`.
3. **Publishing**:
   - Neutralizes accidental `@mentions` (`neutralize_github_mentions`).
   - Publishes or edits persistent summary comment (`publish_comment` / `edit_comment`), posts batch inline review comments (`publish_inline_comments`), applies effort/security/custom labels, updates commit status (`publish_merge_recommendation_status`), and optionally runs `auto_approve`.
   - If `config.publish_output=false` (e.g. MOSAICO/tests) or `--output`/`--json-output` is passed, renders into `settings.data["artifact"]` and `output_sinks.py` writes Markdown/JSON files.

### 2.10 Exit Codes, Error Handling & Logging

- **Exit Codes (`cli.py`)**:
  - `doctor`: returns `0` if all checks pass, `1` if any check fails.
  - Normal CLI commands: returns `1` if `result is False`, `command_failed()` recorded an internal failure, `json_artifact_required and result is RequestOutcome.SKIPPED`, or hosted `--output` write/artifact generation fails; otherwise returns `None` (process exit `0`).
- **Error Handling**:
  - Config errors (`ValueError`) abort immediately without LLM retries.
  - `IncompleteProviderPullRequestFilesError` publishes an explanatory notice comment on the PR and fails the run.
  - Background servers/Actions convert `command_failed()` into GitHub Check Run `conclusion="failure"` (`github_app.py`) or Action failure (`github_action_runner.py`).
- **Logging (`pr_agent/log/__init__.py`)**:
  - Uses `loguru` configured with `LoggingFormat.CONSOLE` (CLI) or `LoggingFormat.JSON` (servers).
  - Applies `_redact_botocore` filter to scrub AWS credentials from exception traces; `LITELLM.TURN_OFF_MESSAGE_LOGGING` suppresses prompt/diff payloads from debug logs.

---

## 3. Complete CLI Command Reference (All Commands)

### 3.1 `review` / `review_pr`
- **Exact Syntax**: `pr-agent [--pr_url URL | --stdin | --diff-file PATH] [--output PATH] [--json-output PATH] [--config-branch BRANCH] [--extra_config_url PATH_OR_URL] review [flags...]` (alias: `review_pr`)
- **Arguments & Options**: `-i` (incremental review since last PR-Agent review), `--pr_reviewer.<key>=<val>`, `--pr_code_suggestions.<key>=<val>`, `--config.<key>=<val>`.
- **Required Env Vars**: Provider auth (`GITHUB__USER_TOKEN` etc., unless plain-diff/local) + LLM key (e.g. `OPENAI__KEY`, `ANTHROPIC__KEY`, or cloud IAM/ADC).
- **Internal Entry Point**: `cli.run()` -> `PRAgent.handle_request()` -> `PRReviewer(pr_url, args=args).run()`.
- **Execution Sequence**: `apply_repo_settings` -> `enforce_request_policy` -> `UnchangedDiffGuard` check -> incremental/per-commit diff load -> context/tickets/skills/risk/reach -> chunked or single LLM call -> YAML parse + suggestion compilation check + finding reconciliation -> publish review/inline comments/labels/status/auto-approve -> optional JSON/MD output.
- **Input & Output**: Input: PR URL or unified diff. Output: PR review comment + inline suggestions + optional `--output` Markdown & `--json-output` (`PRReviewOutput` schema).
- **Example Invocation**:
  ```bash
  pr-agent --pr_url https://github.com/org/repo/pull/42 --json-output review.json review -i --pr_reviewer.require_security_review=true
  ```

### 3.2 `describe` / `describe_pr`
- **Exact Syntax**: `pr-agent [--pr_url URL | --stdin | --diff-file PATH] [--output PATH] [--json-output PATH] describe [flags...]` (alias: `describe_pr`)
- **Arguments & Options**: `--pr_description.<key>=<val>` (e.g. `--pr_description.generate_ai_title=true`, `--pr_description.enable_pr_diagram=true`, `--pr_description.publish_description_as_comment=true`).
- **Required Env Vars**: Provider token (unless plain-diff/local) + LLM key.
- **Internal Entry Point**: `PRAgent.handle_request()` -> `PRDescription(pr_url, args=args).run()`.
- **Execution Sequence**: `apply_repo_settings` -> `enforce_request_policy` -> fetch diff + commits + tickets -> single-pass or large-PR chunked file/summary LLM calls -> sanitize Mermaid diagram & build walkthrough table -> apply markers or update PR title/body + labels.
- **Input & Output**: Input: PR URL or diff. Output: Updated PR title & description (or comment) + labels + optional `--output` / `--json-output` (`PRDescriptionOutput`).
- **Example Invocation**:
  ```bash
  pr-agent --pr_url https://github.com/org/repo/pull/42 describe --pr_description.enable_pr_diagram=true
  ```

### 3.3 `improve` / `improve_code` (Deprecated Alias)
- **Exact Syntax**: `pr-agent [--pr_url URL | --stdin | --diff-file PATH] [--output PATH] [--json-output PATH] improve [flags...]` (alias: `improve_code`)
- **Arguments & Options**: Same as `review` (accepts `--pr_code_suggestions.*` and `--pr_reviewer.*` flags).
- **Required Env Vars**: Same as `review`.
- **Internal Entry Point**: `command_registry.py` maps `improve`/`improve_code` directly to `PRReviewer` (`pr_agent.py` sets `improve.alias_notice`).
- **Execution Sequence**: Identical to `review`, prepending deprecation notice (`"/improve has been merged into /review and will be removed in the next version."`) to published output.
- **Input & Output**: Same as `review` (with deprecation banner).
- **Example Invocation**:
  ```bash
  pr-agent --pr_url https://github.com/org/repo/pull/42 improve
  ```

### 3.4 `ask` / `ask_question`
- **Exact Syntax**: `pr-agent [--pr_url URL | --stdin | --diff-file PATH] [--output PATH] [--json-output PATH] ask "<question>"` (alias: `ask_question`)
- **Arguments & Options**: Free-text question words (all non-`--` remainder tokens joined into `question_str`), `--pr_questions.use_ticket_context=true`.
- **Required Env Vars**: Provider token (unless plain-diff/local) + LLM key.
- **Internal Entry Point**: `PRAgent.handle_request()` -> `PRQuestions(pr_url, args=args).run()`.
- **Execution Sequence**: `apply_repo_settings` -> `enforce_request_policy` -> sanitize slash commands -> detect image URL -> compress diff (or read `file_question_path`) + optional tickets -> single LLM call -> post answer comment / write `--json-output` (`PRQuestionsOutput`).
- **Input & Output**: Input: PR/diff + question (+ optional image URL). Output: Markdown Q&A answer comment / stdout / JSON.
- **Example Invocation**:
  ```bash
  pr-agent --pr_url https://github.com/org/repo/pull/42 ask "Does this migration lock the users table?"
  ```

### 3.5 `ask_line`
- **Exact Syntax**: `pr-agent --pr_url URL ask_line --pr_line_questions.file_name=PATH --pr_line_questions.start_line=N --pr_line_questions.end_line=N --pr_line_questions.side=RIGHT "<question>"`
- **Arguments & Options**: Line context flags (`file_name`, `start_line`, `end_line`, `side`, `comment_id`, `thread_id`, `resolve_threads`), question string. Normally constructed automatically by GitHub/GitLab/ADO webhook handlers from inline `/ask` comments.
- **Required Env Vars**: Provider token (GitHub/GitLab/ADO) + LLM key.
- **Internal Entry Point**: `PRAgent.handle_request()` -> `PR_LineQuestions(pr_url, args=args).run()`.
- **Execution Sequence**: Extract hunk lines around target line -> fetch thread conversation history (if supported) -> LLM completion -> optionally resolve review thread if `[THREAD_RESOLVED]` emitted -> post inline thread reply.
- **Input & Output**: Input: PR URL + line coordinates + question. Output: Inline threaded reply comment.
- **Example Invocation**:
  ```bash
  pr-agent --pr_url https://github.com/org/repo/pull/42 ask_line --pr_line_questions.file_name=app.py --pr_line_questions.start_line=10 --pr_line_questions.end_line=12 "Is this null-safe?"
  ```

### 3.6 `add_docs`
- **Exact Syntax**: `pr-agent [--pr_url URL | --stdin | --diff-file PATH] add_docs [flags...]`
- **Arguments & Options**: `--pr_add_docs.docs_style=...`, `--pr_add_docs.extra_instructions="..."`.
- **Required Env Vars**: Provider token (unless plain-diff/local) + LLM key.
- **Internal Entry Point**: `PRAgent.handle_request()` -> `PRAddDocs(pr_url, args=args).run()`.
- **Execution Sequence**: Filter blacklisted extensions (`pr_add_docs.toml`) -> detect languages & doc styles -> LLM completion -> dedent/align docstrings -> batch/retry inline comment publishing.
- **Input & Output**: Input: PR URL / diff. Output: Inline docstring review comments (with committable suggestion blocks where supported).
- **Example Invocation**:
  ```bash
  pr-agent --pr_url https://github.com/org/repo/pull/42 add_docs --pr_add_docs.docs_style=google
  ```

### 3.7 `update_changelog`
- **Exact Syntax**: `pr-agent [--pr_url URL | --stdin | --diff-file PATH] update_changelog [flags...]`
- **Arguments & Options**: `--pr_update_changelog.push_changelog_changes=true|false`, `--pr_update_changelog.create_review=true|false`.
- **Required Env Vars**: Provider token (write scope required if `push_changelog_changes=true`) + LLM key.
- **Internal Entry Point**: `PRAgent.handle_request()` -> `PRUpdateChangelog(pr_url, args=args).run()`.
- **Execution Sequence**: Snapshot existing `CHANGELOG.md` -> LLM bullet synthesis -> `strip_wrapping_code_fence` -> commit `CHANGELOG.md` (`[skip ci]`) with SHA guard (or fallback to PR comment).
- **Input & Output**: Input: PR URL / diff. Output: Committed `CHANGELOG.md` update (+ optional commit review) or PR comment.
- **Example Invocation**:
  ```bash
  pr-agent --pr_url https://github.com/org/repo/pull/42 update_changelog --pr_update_changelog.push_changelog_changes=true
  ```

### 3.8 `generate_labels`
- **Exact Syntax**: `pr-agent [--pr_url URL | --stdin | --diff-file PATH] [--json-output PATH] generate_labels [flags...]`
- **Arguments & Options**: `--config.enable_custom_labels=true|false`.
- **Required Env Vars**: Provider token (unless plain-diff/local) + LLM key.
- **Internal Entry Point**: `PRAgent.handle_request()` -> `PRGenerateLabels(pr_url, args=args).run()`.
- **Execution Sequence**: Load custom/repo label definitions -> LLM completion -> Pydantic `Labels` validation + unknown label filter -> preserve existing user labels -> apply labels (or comment fallback) + optional `--json-output` (`PRLabelsOutput`).
- **Input & Output**: Input: PR URL / diff. Output: Updated PR labels (or comment) + optional JSON.
- **Example Invocation**:
  ```bash
  pr-agent --pr_url https://github.com/org/repo/pull/42 --json-output labels.json generate_labels
  ```

### 3.9 `similar_issue`
- **Exact Syntax**: `pr-agent --issue_url <GITHUB_ISSUE_URL> similar_issue [flags...]`
- **Arguments & Options**: `--pr_similar_issue.vectordb=lancedb|pinecone|qdrant`, `--pr_similar_issue.max_issues_to_scan=N`, `--pr_similar_issue.force_update_new_issues=true|false`.
- **Required Env Vars**: `GITHUB__USER_TOKEN` + `OPENAI__KEY` (for `text-embedding-ada-002`) + vector DB credentials if Pinecone/Qdrant. Requires `similar-issue` extra deps.
- **Internal Entry Point**: `PRAgent.handle_request()` -> `PRSimilarIssue(issue_url, args=args).run()`.
- **Execution Sequence**: Check `supports_issue_indexing()` (GitHub only) -> scan/embed unindexed issues into vector store -> query top-K nearest neighbors -> post issue comment with similarity scores.
- **Input & Output**: Input: GitHub issue URL. Output: GitHub issue comment table of similar issues.
- **Example Invocation**:
  ```bash
  pr-agent --issue_url https://github.com/org/repo/issues/88 similar_issue --pr_similar_issue.vectordb=lancedb
  ```

### 3.10 `config` / `settings`
- **Exact Syntax**: `pr-agent [--pr_url URL | --stdin | --diff-file PATH] [--output PATH] config` (alias: `settings`)
- **Arguments & Options**: None required.
- **Required Env Vars**: Provider token (unless plain-diff/local). **No LLM key needed.**
- **Internal Entry Point**: `PRAgent.handle_request()` -> `PRConfig(pr_url, args=args).run()`.
- **Execution Sequence**: `apply_repo_settings` -> collect effective non-secret config entries (skipping `config.skip_keys` and secret/token keys) -> format YAML comment -> publish comment / `--output`.
- **Input & Output**: Input: PR URL / diff. Output: Collapsible YAML configuration dump.
- **Example Invocation**:
  ```bash
  pr-agent --pr_url https://github.com/org/repo/pull/42 config
  ```

### 3.11 `help`
- **Exact Syntax**: `pr-agent [--pr_url URL | --stdin | --diff-file PATH] [--output PATH] help ["<question>"]`
- **Arguments & Options**: Optional free-text question about PR-Agent usage/configuration.
- **Required Env Vars**: Provider token (unless plain-diff/local); LLM key required only when `<question>` is provided.
- **Internal Entry Point**: `PRAgent.handle_request()` -> `PRHelpMessage(pr_url, args=args).run()`.
- **Execution Sequence**: If no question -> render static command walkthrough table (`supports_checkbox_commands()` / `supports_markdown_tables()`); if question -> search packaged `pr_agent/_help_docs/` snippets -> LLM completion -> post cited Markdown answer.
- **Input & Output**: Input: PR/issue URL (+ optional question). Output: Command table or cited docs answer.
- **Example Invocation**:
  ```bash
  pr-agent --pr_url https://github.com/org/repo/pull/42 help "How do I ignore lockfiles?"
  ```

### 3.12 `doctor`
- **Exact Syntax**: `pr-agent [--output PATH] [--json-output PATH] [--extra_config_url URL] doctor [--ping]`
- **Arguments & Options**: `--ping` (executes a live, non-retried minimal completion probe against `CONFIG.MODEL`).
- **Required Env Vars**: None required to run; inspects whatever provider/LLM env vars are configured.
- **Internal Entry Point**: `cli.py::run()` -> `doctor.run_doctor_checks(ping=..., output_path=..., json_output_path=...)`.
- **Execution Sequence**: Validate config & `--extra_config_url` -> inspect active LLM provider env vars & warn on common typos (`OPENAI_API_KEY` vs `OPENAI__KEY`) -> check `--output` / `--json-output` writability -> optionally run `LiteLLMAIHandler.probe_completion()` -> print check report and return `0` (all pass) or `1` (any fail).
- **Input & Output**: Input: Local environment/config. Output: Human-readable pass/fail diagnostic lines on stdout/stderr + exit code `0`/`1`.
- **Example Invocation**:
  ```bash
  pr-agent doctor --ping
  ```

### 3.13 `help_docs` (Disabled)
- **Status**: **Disabled** in [`pr_agent/agent/command_registry.py`](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/agent/command_registry.py#L86-L88) (`# SECURITY: "/help_docs" is temporarily disabled... #2445`). Attempting to invoke `pr-agent ... help_docs` fails CLI choice validation / command lookup.

---

## 4. Mermaid Architecture, Lifecycle & Sequence Diagrams

### 4.1 Overall PR-Agent Architecture

```mermaid
flowchart TB
    subgraph Entrypoints["Entrypoints"]
        CLI["CLI (pr_agent/cli.py)"]
        GH["GitHub App / Action / Polling / Lambda"]
        OtherWH["GitLab / Bitbucket / ADO / Gitea / Gerrit Webhooks"]
        A2A["MOSAICO A2A 1.0 Server"]
    end

    subgraph Orchestration["Agent & Policy Layer"]
        Scope["Isolated Request Settings (starlette_context deepcopy)"]
        RepoCfg["apply_repo_settings (Host -> Org -> Repo -> Monorepo TOMLs)"]
        Policy["enforce_request_policy (Ignore/Include Regexes)"]
        Dispatch["PRAgent.handle_request -> COMMAND_SPECS"]
    end

    subgraph Commands["Command Handlers (pr_agent/commands)"]
        Rev["PRReviewer (/review, /improve alias)"]
        Desc["PRDescription (/describe)"]
        Ask["PRQuestions & PR_LineQuestions (/ask, /ask_line)"]
        Util["PRAddDocs / PRUpdateChangelog / PRGenerateLabels / PRConfig / PRHelpMessage / PRSimilarIssue"]
    end

    subgraph Core["Core Engines (pr_agent/algo)"]
        Diff["Diff Processing & File Filtering"]
        Ctx["Context Builders (AGENTS.md, SKILL.md, Tickets, Artifacts)"]
        Budget["AttemptTokenBudget & Greedy Compression / ChunkRunner"]
        Risk["Deterministic Risk, Structural Reach & Merge Verdict"]
        AI["LiteLLMAIHandler + Cloud Auth + Model Routing"]
        Parse["YAML Repair, Suggestion Checks & Mention Guard"]
    end

    subgraph External["External Services & Sinks"]
        VCS["Git Providers (10 Built-in + mosaico_diff)"]
        LLMs["LLM APIs (OpenAI, Anthropic, Bedrock, Vertex, Azure, OpenRouter)"]
        Obs["OTel / Prometheus /metrics / Loguru / Langfuse"]
        Files["--output / --json-output / Local Files"]
    end

    Entrypoints --> Scope --> RepoCfg --> Policy --> Dispatch
    Dispatch --> Commands
    Commands --> Diff & Ctx & Budget & Risk
    Budget --> AI --> LLMs
    AI --> Parse --> Commands
    Commands --> VCS & Files
    RepoCfg --> VCS
    Core --> Obs
```

### 4.2 CLI Startup & Command Execution

```mermaid
flowchart TD
    Start(["pr-agent CLI invoked"]) --> ParseArgs["set_parser(): parse --pr_url, --stdin, --diff-file, --output, --json-output, command, rest"]
    ParseArgs --> IsVer{"--version?"}
    IsVer -- Yes --> PrintVer["Print version & exit 0"]
    IsVer -- No --> IsDoc{"command == doctor?"}
    IsDoc -- Yes --> RunDoc["run_doctor_checks(--ping) -> exit 0 or 1"]
    IsDoc -- No --> ValOut["_validate_output_options() & plain-diff checks"]
    ValOut --> ValidOK{"Valid args?"}
    ValidOK -- No --> Exit1(["Exit 1"])
    ValidOK -- Yes --> Scope["_cli_settings_scope(): deepcopy global_settings"]
    Scope --> HandleReq["await PRAgent().handle_request(pr_url, command_args)"]
    HandleReq --> Drain["drain_litellm_callbacks()"]
    Drain --> CheckResult{"result is False or command_failed() or required JSON skipped?"}
    CheckResult -- Yes --> Exit1
    CheckResult -- No --> WriteSinks{"Hosted --output or --json-output?"}
    WriteSinks -- Yes --> WriteFiles["write_command_outputs()"]
    WriteFiles --> Exit0(["Exit 0"])
    WriteSinks -- No --> Exit0
```

### 4.3 Pull Request Review Lifecycle

```mermaid
flowchart TD
    Start(["PRReviewer.run()"]) --> Guard["UnchangedDiffGuard: same head SHA or patch fingerprint?"]
    Guard -- Unchanged --> Skip(["Skip / preserve existing review"])
    Guard -- Changed or Forced --> IncCheck{"Incremental (-i) or per_commit_review?"}
    IncCheck -- Yes --> DeltaDiff["Compute delta diff since last reviewed commit"]
    IncCheck -- No --> FullDiff["Fetch full PR diff (GraphQL batch + filter_ignored)"]
    DeltaDiff --> BuildCtx["Load AGENTS.md, SKILL.md, Tickets, Artifacts & Dismissed Findings"]
    FullDiff --> BuildCtx
    BuildCtx --> DetRisk["Evaluate deterministic_risk + structural_reach"]
    DetRisk --> FitCheck{"Fits AttemptTokenBudget?"}
    FitCheck -- Single Call --> SingleLLM["retry_with_fallback_models(PRReviewer prompt)"]
    FitCheck -- Oversized PR --> ChunkLLM["ChunkRunner + ChunkProgressReporter -> merge_chunked_reviews()"]
    SingleLLM --> ParseYAML["load_yaml() + try_fix_yaml()"]
    ChunkLLM --> ParseYAML
    ParseYAML --> ValidateSugg["Map line numbers + reindent_to_line() + python_replacement_compiles()"]
    ValidateSugg --> Reconcile["Reconcile persistent finding state + dedupe_inline_comments()"]
    Reconcile --> Verdict["compute_merge_verdict()"]
    Verdict --> Publish["Publish/Edit persistent summary + inline suggestions + labels + commit status"]
    Publish --> AutoApprove{"enable_auto_approval?"}
    AutoApprove -- Yes --> RaceCheck["auto_approve() + verify head SHA unchanged"]
    AutoApprove -- No --> Done(["Complete & record RunDetails"])
    RaceCheck --> Done
```

### 4.4 AI Request & Response Lifecycle

```mermaid
sequenceDiagram
    participant Cmd as Command Handler
    participant Proc as pr_processing / Budget
    participant Handler as LiteLLMAIHandler
    participant Auth as cloud_auth
    participant API as LLM Provider (via LiteLLM)
    participant Parser as load_yaml / try_fix_yaml

    Cmd->>Proc: retry_with_fallback_models(candidates)
    loop For each model in [routed_or_primary, *fallback_models]
        Proc->>Handler: prepare_model_token_limits(model)
        Proc->>Proc: Build immutable AttemptTokenBudget
        Proc->>Proc: Fit diff/context & render Jinja2 system/user prompts
        alt Prompt exceeds model window
            Proc-->>Proc: Raise FallbackEligibleError -> try next model
        else Fits budget
            Proc->>Handler: chat_completion(model, system, user, img_path)
            Handler->>Auth: Snapshot AWS/Azure/Vertex/API credentials
            Handler->>Handler: Build messages + protected instructions + cache breakpoints + thinking kwargs
            Handler->>API: litellm.acompletion(...) with Tenacity @retry
            API-->>Handler: Completion text + usage + finish_reason
            Handler-->>Proc: (response_text, finish_reason)
            Proc->>Parser: load_yaml(response_text)
            Parser-->>Cmd: Parsed structured dict
        end
    end
```

### 4.5 Code Suggestion Lifecycle

```mermaid
flowchart TD
    LLMOut["LLM returns code_suggestions list (existing_code, improved_code, relevant_file, lines, score)"] --> FilterScore["Filter by suggestions_score_threshold & focus_only_on_problems"]
    FilterScore --> Actionable{"suggestion_is_actionable()?"}
    Actionable -- No (no-op) --> Drop["Drop suggestion"]
    Actionable -- Yes --> Locate["find_line_number_of_relevant_line_in_file() + difflib cutoff 0.93"]
    Locate --> Found{"Valid hunk line range?"}
    Found -- No --> FallbackSummary["Keep in summary table only (skip inline)"]
    Found -- Yes --> Reindent["reindent_to_line(): align tabs/spaces to target file line"]
    Reindent --> PyCheck{"Is Python file?"}
    PyCheck -- Yes --> Compile["python_replacement_compiles() via compile()"]
    Compile -- SyntaxError --> Drop
    Compile -- Valid --> Dedup["dedupe_inline_comments() vs existing PR threads"]
    PyCheck -- No --> Dedup
    Dedup -- Duplicate --> Drop
    Dedup -- Unique --> Render["Render ```suggestion (GitHub/GitLab) or diff block (BB/ADO) & publish"]
```

### 4.6 Configuration Loading & Security Precedence

```mermaid
flowchart TD
    Defaults["1. Bundled 20 TOMLs (configuration.toml, prompts, ignore, i18n)"] --> GlobalInit["global_settings (Dynaconf + custom_merge_loader)"]
    GlobalInit --> ReqCopy["2. Per-Request deepcopy into starlette_context"]
    ReqCopy --> HostExt["3. apply_host_settings(): load --extra_config_url / CONFIG.EXTRA_CONFIG_URL"]
    HostExt --> RestoreAuth["Restore authenticated_provider_settings (e.g. github.deployment_type=app)"]
    RestoreAuth --> OrgCfg["4. Fetch org global_settings_repo / GitLab subgroup .pr_agent.toml"]
    OrgCfg --> RepoCfg["5. Fetch target repo .pr_agent.toml (default or --config-branch)"]
    RepoCfg --> FilterHost["Filter out REPO_HOST_ONLY_KEYS_BY_SECTION"]
    FilterHost --> MonoCfg["6. Optional monorepo per-directory .pr_agent.toml (shallowest first, max 20, overridable sections only)"]
    MonoCfg --> EnvWin["7. Re-apply Environment Variables (SECTION__KEY overrides files)"]
    EnvWin --> CliArgs["8. Validate & apply CLI / PR comment --section.key=val (rejects CLI_HOST_ONLY_KEYS_BY_SECTION)"]
```

### 4.7 GitHub Authentication & API Interaction

```mermaid
sequenceDiagram
    participant GH as GitHub
    participant Web as github_app.py (FastAPI)
    participant Lambda as lambda_handoff.py
    participant Prov as GithubProvider (PyGithub)

    GH->>Web: POST /api/v1/github_webhooks (X-Hub-Signature-256)
    Web->>Web: RequestBodyLimitMiddleware (5 MiB cap) + verify_signature()
    alt Running on AWS Lambda
        Web->>Lambda: lambda:InvokeFunction (InvocationType="Event")
        Web-->>GH: HTTP 200 OK (immediate ack)
        Lambda->>Web: Async self-invocation resumes handler
    else Standard Server (Gunicorn/Uvicorn)
        Web->>Web: Enqueue BackgroundTasks.add_task(handle_request)
        Web-->>GH: HTTP 200 OK
    end
    Web->>Prov: Init GithubProvider (AppInstallationAuth JWT or PAT)
    Prov->>GH: GET PR + Commits + Files (retry 5xx: 1s, 2s, 4s)
    Prov->>GH: GraphQL batch blob fetch (25 files/query)
    Web->>Prov: start_check_run("review", "in_progress") / add_eyes_reaction()
    Prov->>GH: POST Review / Comments / Labels / Commit Status / Auto-Approve
    Web->>Prov: finish_check_run("success" or "failure" or "cancelled")
```

### 4.8 Error & Retry Handling

```mermaid
flowchart TD
    Call(["Model Attempt"]) --> Prep["prepare_model_token_limits() + AttemptTokenBudget"]
    Prep --> BudgetErr{"Config / ValueError?"}
    BudgetErr -- Yes --> FailFast(["Fail immediately (no retry, record RunDetails)"])
    BudgetErr -- No --> Overflow{"Prompt > model limit?"}
    Overflow -- Yes --> NextModel{"More fallback_models?"}
    Overflow -- No --> Invoke["LiteLLMAIHandler._chat_completion_with_retry()"]
    Invoke --> ProviderErr{"Provider error?"}
    ProviderErr -- "429 / 5xx / Connection / Timeout (if enabled)" --> SameRetry{"Attempt <= num_retries?"}
    SameRetry -- Yes --> Backoff["Wait Retry-After (<=30s) or exponential backoff"] --> Invoke
    SameRetry -- No --> NextModel
    ProviderErr -- "Auth / ContextWindow / BadModel" --> NextModel
    ProviderErr -- "Empty / Length truncated" --> LenRetry{"retry_same_model_on_length?"}
    LenRetry -- Yes --> SameRetry
    LenRetry -- No --> NextModel
    NextModel -- Yes --> Call
    NextModel -- No --> Exhausted["Record failure in RunDetails + optional PR failure notice"]
    ProviderErr -- Success --> Return(["Return (text, finish_reason)"])
```
