# PR-Agent Complete Feature Inventory & Thyms-Code Implementation Tracker

> **Companion Documentation**: [workflow.md](workflow.md) (CLI & execution lifecycles, flowcharts, sequence diagrams) | [pr-agent.md](pr-agent.md) (Technical architecture handbook, module inventory, license provenance, Thyms-Code mapping)

**Audit Baseline**: PR-Agent `v0.49.0` ([pyproject.toml](file:///c:/Users/Rishi/Documents/pr-agent/pyproject.toml#L7)), verified directly from repository source files, settings TOMLs, prompts, scripts, CI workflows, and test suites. Where offline verification is unavailable (e.g., PyPI license classifiers without a synced virtualenv), items are explicitly marked `UNKNOWN`. Nothing in Thyms-Code is marked `IMPLEMENTED`.

---

## Table of Contents

- [Command & Capability Summary Matrix](#command--capability-summary-matrix)
- [1. Pull Request Review (`/review`, `/review_pr`)](#1-pull-request-review-review-review_pr)
- [2. PR Description Generation (`/describe`, `/describe_pr`)](#2-pr-description-generation-describe-describe_pr)
- [3. PR Question Answering (`/ask`, `/ask_question`)](#3-pr-question-answering-ask-ask_question)
- [4. Line-Level PR Q&A (`/ask_line`)](#4-line-level-pr-qa-ask_line)
- [5. Code Suggestions & Improvement (`/improve`, `/improve_code` Deprecated Alias)](#5-code-suggestions--improvement-improve-improve_code-deprecated-alias)
- [6. Deterministic Risk Engine, Structural Reach & Auto-Approval](#6-deterministic-risk-engine-structural-reach--auto-approval)
- [7. Code Explanation, Diagrams & Help Q&A (`/help`, Disabled `/help_docs`)](#7-code-explanation-diagrams--help-qa-help-disabled-help_docs)
- [8. Documentation Generation (`/add_docs`)](#8-documentation-generation-add_docs)
- [9. Changelog Generation (`/update_changelog`)](#9-changelog-generation-update_changelog)
- [10. Label Generation (`/generate_labels`)](#10-label-generation-generate_labels)
- [11. Similar Issue Vector Indexing & Search (`/similar_issue`)](#11-similar-issue-vector-indexing--search-similar_issue)
- [12. Ticket & Issue Compliance Context](#12-ticket--issue-compliance-context)
- [13. Agent Skills (`SKILL.md`), Repo Context (`AGENTS.md`) & CI Artifacts](#13-agent-skills-skillmd-repo-context-agentsmd--ci-artifacts)
- [14. Configuration System, Policy Enforcement & `/config` Command](#14-configuration-system-policy-enforcement--config-command)
- [15. GitHub Integration (App, Action, Polling, Lambda, Check Runs)](#15-github-integration-app-action-polling-lambda-check-runs)
- [16. GitLab, Bitbucket, Azure DevOps, Gitea, Gerrit, CodeCommit, Local & Plain-Diff Providers](#16-gitlab-bitbucket-azure-devops-gitea-gerrit-codecommit-local--plain-diff-providers)
- [17. CLI Commands, Programmatic Entrypoints, Doctor & Output Sinks](#17-cli-commands-programmatic-entrypoints-doctor--output-sinks)
- [18. LLM Provider Abstraction, Model Routing & Cloud Authentication](#18-llm-provider-abstraction-model-routing--cloud-authentication)
- [19. Prompt Templates, Rendering Safety, i18n & YAML Repair](#19-prompt-templates-rendering-safety-i18n--yaml-repair)
- [20. Token Budgeting, Compression Strategy & Multi-Chunk Execution](#20-token-budgeting-compression-strategy--multi-chunk-execution)
- [21. Diff Processing, File Filtering & Code Replacement Validation](#21-diff-processing-file-filtering--code-replacement-validation)
- [22. Comment Identity, Stateful Deduplication & Telemetry](#22-comment-identity-stateful-deduplication--telemetry)
- [23. Security Guardrails, SSRF/ReDoS Controls, Identity & Secret Providers](#23-security-guardrails-ssrfredos-controls-identity--secret-providers)
- [24. MOSAICO A2A 1.0 Agent Server](#24-mosaico-a2a-10-agent-server)
- [25. Testing Utilities, Packaging Guards & Documentation Tooling](#25-testing-utilities-packaging-guards--documentation-tooling)
- [Deprecated, Disabled, Experimental & Cold-Path Summary](#deprecated-disabled-experimental--cold-path-summary)
- [Feature Implementation Tracker for Thyms-Code](#feature-implementation-tracker-for-thyms-code)

---

## Command & Capability Summary Matrix

All PR/issue commands are centrally registered in [`COMMAND_SPECS`](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/agent/command_registry.py#L50-L89) inside [pr_agent/agent/command_registry.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/agent/command_registry.py), while CLI diagnostics live in [`DOCTOR_COMMANDS`](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/doctor.py#L35).

| Command / Alias | Handler Class | Target Scope | Check Run | Comment ID | Plain-Diff MD | JSON Schema | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `review`, `review_pr` | `PRReviewer` | PR | `review` | Yes | Yes | `review` | Active |
| `improve`, `improve_code` | `PRReviewer` | PR | `review` | Yes | Yes | `review` | **Deprecated alias** (runs `/review`, emits notice) |
| `describe`, `describe_pr` | `PRDescription` | PR | `describe` | No | Yes | `describe` | Active |
| `ask`, `ask_question` | `PRQuestions` | PR / File / Diff | None | Yes | Yes | `ask` | Active |
| `ask_line` | `PR_LineQuestions` | PR inline hunk | None | No | No | None | Active (webhook line comments) |
| `update_changelog` | `PRUpdateChangelog` | PR | None | No | No | None | Active |
| `add_docs` | `PRAddDocs` | PR | None | No | No | None | Active |
| `generate_labels` | `PRGenerateLabels` | PR | None | No | No | `labels` | Active |
| `similar_issue` | `PRSimilarIssue` | Issue (GitHub only) | None | No | No | None | Active (optional deps) |
| `config`, `settings` | `PRConfig` | PR | None | No | Yes | None | Active |
| `help` | `PRHelpMessage` | PR / Issue | None | No | Yes | None | Active |
| `doctor` | `run_doctor_checks` | CLI local diagnostics | None | No | N/A | None | Active (CLI-only) |
| `help_docs` | `PRHelpDocs` | Repo / PR / Issue | N/A | N/A | N/A | N/A | **Disabled** (security issue `#2445`) |

---

## 1. Pull Request Review (`/review`, `/review_pr`)

- **Feature name**: AI Pull Request Review (Unified Review + Inline Findings + Committable Code Fixes)
- **Description**: Analyzes a PR's diff, repository context, linked tickets, skills, and prior review state to produce a structured review containing effort score (`1-5`), tests summary, security concerns, key issues, inline committable code suggestions, deterministic risk checks, structural reach metrics, and a merge verdict (`approve` / `request_changes` / `comment`).
- **User problem solved**: Eliminates slow, inconsistent manual first-pass code reviews by surfacing high-signal bugs, security risks, missing tests, and ready-to-apply code patches directly in the PR timeline and diff lines.
- **CLI command or invocation method**: `pr-agent --pr_url <URL> review [flags]`, `pr-agent --pr_url <URL> review_pr`, PR comment `/review` or `/review_pr`, GitHub Actions/App auto-trigger, MOSAICO A2A `review` skill.
- **Source implementation file**: [pr_agent/commands/pr_reviewer.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/commands/pr_reviewer.py), [pr_agent/settings/pr_reviewer_prompts.toml](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/pr_reviewer_prompts.toml), [pr_agent/algo/review_merge.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/review_merge.py), [pr_agent/algo/review_finding_state.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/review_finding_state.py), [pr_agent/algo/inline_comment_dedup.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/inline_comment_dedup.py)
- **Main classes and functions**:
  - `PRReviewer` (`__init__`, `run`, `_prepare_prediction`, `_prepare_chunked_prediction`, `_prepare_pr_review`, `_publish_pr_review`, `_validate_and_prepare_inline_findings`, `_update_persistent_review_comment`, `_auto_approve_logic`, `parse_incremental`, `set_review_labels`, `_prepare_per_commit_diffs`, `_render_review_markdown`)
  - `ChunkReviewCollector` / `merge_chunked_reviews` (`pr_agent/algo/review_merge.py`)
  - `merge_persistent_review_findings` / `collect_dismissed_findings` (`pr_agent/algo/review_finding_state.py`)
  - `dedupe_inline_comments` / `existing_inline_comment_keys` (`pr_agent/algo/inline_comment_dedup.py`)
- **Required inputs**: PR URL (or local branch / plain diff / MOSAICO diff), git provider token/auth, LLM API credentials. Optional: incremental flag `-i` / `IncrementalPR`, `previous_review` state marker, linked tickets, skills context, CI artifact, structural reach JSON.
- **Processing logic**:
  1. Checks `UnchangedDiffGuard` to skip re-reviewing unchanged commit SHAs or patch fingerprints unless forced.
  2. Resolves incremental baseline (`-i`) or per-commit diffs (`per_commit_review`), builds prioritized compressed diff (`pr_generate_compressed_diff`), and loads `AGENTS.md`, `SKILL.md`, tickets, and dismissed/previous findings.
  3. Runs single-pass prediction via `retry_with_fallback_models` or fans out via `ChunkRunner` / `_prepare_chunked_prediction` when patches exceed `AttemptTokenBudget`, updating progress comments via `ChunkProgressReporter`.
  4. Parses YAML response (`load_yaml`), normalizes code suggestions (`suggestion_checks.py`, `code_replacement.py`), evaluates `compute_deterministic_risk_findings` and `compute_merge_verdict`, reconciles persistent findings across commits, deduplicates inline comments, publishes summary comment + inline review comments, sets `review_effort` labels, updates commit status (`publish_merge_recommendation_status`), and optionally runs `_auto_approve_logic`.
- **AI/LLM involvement**: High. Primary system/user prompt pair `[pr_review_prompt]` plus large-PR chunk prompt merging (`pr_reviewer_prompts.toml`). Calls `LiteLLMAIHandler.chat_completion` inside `retry_with_fallback_models(..., model_type=ModelType.REGULAR)`. Supports multi-pass reflection or single unified pass (`pr_reviewer` + folded `[pr_code_suggestions]` fields).
- **Output format**:
  - PR Markdown comment with HTML identity/state comments, tables, collapsible `<details>` blocks, effort badge, security badge, risk checks, and inline diff suggestions (` ```suggestion ` or diff blocks depending on provider).
  - Structured JSON via `--json-output` (`ReviewJsonOutput` / `PRReviewOutput` in [pr_agent/algo/output_models.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/output_models.py)) or stdout/file via `output_sinks.py`.
- **GitHub interaction, if applicable**: Fetches PR metadata, commits, files, GraphQL blobs, check runs (`review` check run), issue comments, review threads; posts summary comment (or edits existing persistent comment), posts batch inline review comments / suggestions, applies effort labels, posts commit status (`pr_agent` merge recommendation), and creates/dismisses PR approvals (`APPROVED` review).
- **Configuration options**: `[pr_reviewer]` section in [configuration.toml](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/configuration.toml#L96-L240) (approx. 55+ keys including `require_score_review`, `require_tests_review`, `require_security_review`, `require_todo_scan`, `require_focused_review`, `num_max_findings`, `inline_code_comments`, `inline_key_issues`, `persistent_comment`, `persistent_finding_state`, `per_commit_review`, `extra_instructions`, `enable_review_labels_security`, `enable_review_labels_effort`, `deterministic_risk_checks`, `merge_recommendation`, `structural_reach_*`) + `[pr_code_suggestions]` options (`suggestions_score_threshold`, `committable_code_suggestions`, `max_number_of_calls`, etc.).
- **Dependencies**: `litellm`, `pyyaml`, `jinja2`, `pydantic`, `tenacity`, git provider SDKs.
- **Error handling**: Falls back across `CONFIG.FALLBACK_MODELS`; catches `IncompleteProviderPullRequestFilesError` and publishes failure notice; repairs malformed YAML with `try_fix_yaml`; validates replacement Python syntax before publishing committable suggestions; falls back to PR-level summary when inline line mapping fails; records errors in `RunDetails` (`run_details.py`).
- **Tests available**: Extensive unit tests under `tests/unittest/` (e.g., `test_pr_reviewer*.py`, `test_review_merge.py`, `test_review_finding_state.py`, `test_inline_comment_dedup.py`, `test_merge_verdict.py`, `test_deterministic_risk.py`, `test_per_commit_review.py`, `test_unchanged_diff.py`, `test_chunk_runner.py`), plus `tests/health_test/main.py`.
- **Limitations**: Non-Python suggestions only check indentation/bounds (no syntax compiler verification); inline suggestions degrade to PR-level or diff blocks on providers without native `suggestion` fences (Gerrit, Bitbucket Server, ADO PR comments); `auto_approve` works only on GitHub and GitLab.
- **Thyms implementation instructions**: Split into TypeScript services inside `packages/review-engine`: (1) Diff normalization + AST/language/risk extractor, (2) Token-budgeted prompt builder & chunk coordinator, (3) Structured LLM caller (JSON/YAML schema enforced), (4) Stateful finding reconciler stored in PostgreSQL (`pr_review_runs`, `pr_findings`) instead of hidden HTML comments, (5) GitHub App publisher posting check runs, review comments, and DB-backed UI updates in React.
- **Estimated implementation complexity**: **Very High** (largest subsystem: ~2,920 lines in `pr_reviewer.py` + 10+ helper modules).

---

## 2. PR Description Generation (`/describe`, `/describe_pr`)

- **Feature name**: Automated PR Title, Summary, Walkthrough & Diagram Generation
- **Description**: Reads PR diff, commit messages, and ticket context to generate a semantic PR type (`Bug fix`, `Tests`, `Enhancement`, `Documentation`, `Other`), concise description, per-file walkthrough table grouped by semantic category/filename, and an optional Mermaid flowchart/sequence diagram.
- **User problem solved**: Prevents empty, vague, or outdated PR descriptions and speeds up human reviewer onboarding on multi-file changes.
- **CLI command or invocation method**: `pr-agent --pr_url <URL> describe`, `pr-agent --pr_url <URL> describe_pr`, PR comment `/describe`. Default first command in `pr_commands` for GitHub App, GitLab, Bitbucket, Gitea, ADO.
- **Source implementation file**: [pr_agent/commands/pr_description.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/commands/pr_description.py), [pr_agent/settings/pr_description_prompts.toml](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/pr_description_prompts.toml), [pr_agent/settings/pr_description_only_files_prompts.toml](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/pr_description_only_files_prompts.toml), [pr_agent/settings/pr_description_only_description_prompts.toml](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/pr_description_only_description_prompts.toml)
- **Main classes and functions**: `PRDescription` (`run`, `_prepare_prediction`, `_prepare_large_pr_prediction`, `_prepare_pr_answer`, `_prepare_labels`, `publish_description_comment`, `_insert_markers`, `sanitize_diagram`, `apply_diagram_direction`, `extend_uncovered_files`).
- **Required inputs**: PR URL / local diff / plain diff / MOSAICO diff, PR commits (`get_commit_messages`), existing PR title & body (`user_description`), optional custom labels from repo.
- **Processing logic**:
  1. Preserves original user-written description outside managed markers (`pr_agent:description` / `user_description`).
  2. For small/medium PRs, runs single prompt `[pr_description_prompt]`; for oversized diffs exceeding `AttemptTokenBudget`, splits files across chunks (`_prepare_large_pr_prediction` using `pr_description_only_files_prompts` per chunk, then synthesizes title/summary/type via `pr_description_only_description_prompts`).
  3. Validates semantic PR types (`PRType`), renders GFM HTML collapsible walkthrough table (when `is_supported("gfm_markdown")`) or plain Markdown fallback, sanitizes Mermaid diagrams (escaping `\"`/brackets, validating `graph`/`flowchart`/`sequenceDiagram`, injecting `diagram_direction`), fills `pr_agent:type|summary|walkthrough|diagram` template markers if `use_description_markers=true`, applies size truncation (`limit_title_characters`, `limit_description_characters`), and publishes PR description/comment + labels.
- **AI/LLM involvement**: High. Regular model call(s) (or chunked calls on large PRs); supports multi-modal diagram rendering via Mermaid code blocks.
- **Output format**: Updated PR title + body (or PR comment if `publish_description_as_comment=true` / provider cannot edit body), interactive help footer (`supports_inline_help_footer`), and JSON schema `PRDescriptionOutput` (`output_models.py`).
- **GitHub interaction, if applicable**: Reads repo labels, commits, PR body; updates PR `title` and `body` via PATCH (`publish_description`), adds PR labels (`publish_labels`), optionally manages `describe` check run, or posts/updates PR comment.
- **Configuration options**: `[pr_description]` in [configuration.toml](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/configuration.toml#L242-L291) (`publish_labels`, `add_original_user_description`, `keep_original_user_title`, `generate_ai_title`, `use_bullet_points`, `extra_instructions`, `enable_pr_type`, `final_update_message`, `enable_semantic_files_types`, `collapsible_file_list`, `inline_file_summary`, `use_description_markers`, `include_generated_by_header`, `enable_large_pr_handling`, `max_ai_calls`, `enable_pr_diagram`, `diagram_direction`, `drop_pr_summary`, `publish_description_as_comment`).
- **Dependencies**: `litellm`, `pyyaml`, `html2text` (`process_description` in `utils.py` parses existing walkthrough tables!), `jinja2`.
- **Error handling**: Falls back to `model_fallback` if token limit exceeded or API fails; guards PR body marker absence (leaves body untouched if `use_description_markers=true` and no markers exist); enforces provider title/body character limits (e.g., GitHub 256-char title, GitLab 1MB body, CodeCommit 10KB body).
- **Tests available**: `tests/unittest/test_pr_description*.py`, `tests/unittest/test_sanitize_diagram.py`, `tests/unittest/test_process_description.py`, `tests/health_test/test_github_smoke.py`, `tests/health_test/main.py`.
- **Limitations**: Large PR chunking caps total LLM calls via `max_ai_calls`; uncovered files receive stub `...` walkthrough rows; non-GFM providers lose semantic file-type collapsible tables.
- **Thyms implementation instructions**: Build a dedicated `DescribePrUseCase` in Thyms worker: extract git diff + commits -> run structured LLM output (`zod` schema in TS instead of YAML repair) -> render deterministic Markdown/Mermaid with strict sanitization -> update GitHub PR body preserving user sections via HTML markers & persist snapshot in Postgres.
- **Estimated implementation complexity**: **High**.

---

## 3. PR Question Answering (`/ask`, `/ask_question`)

- **Feature name**: Pull Request & File-Scoped AI Q&A
- **Description**: Answers free-form developer questions about a PR diff, specific file in the PR, commit history, and (optionally) linked tickets or an attached screenshot/diagram image URL.
- **User problem solved**: Lets authors and reviewers interrogate complex changes or behavior impact without leaving the PR thread or manually reading every hunk.
- **CLI command or invocation method**: `pr-agent --pr_url <URL> ask "<question>"`, `/ask <question>`, `/ask_question <question>`, quoted GitHub comment containing `/ask`, ADO `@mention` extraction, MOSAICO A2A `ask` skill.
- **Source implementation file**: [pr_agent/commands/pr_questions.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/commands/pr_questions.py), [pr_agent/settings/pr_questions_prompts.toml](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/pr_questions_prompts.toml)
- **Main classes and functions**: `PRQuestions` (`__init__`, `run`, `_prepare_prediction`, `_prepare_pr_answer`, `_prepare_file_answer`, `identify_image_in_comment`, `_sanitize_slash_commands`, `parse_args`), `_reformat_quote_ask_command` (`servers/github_common.py`).
- **Required inputs**: Non-empty question text (`encode_user_text_arg` preserves punctuation/quotes across shell tokenization), PR diff (or `file_question_path` context injected from line/file review comments), optional image URL in comment body.
- **Processing logic**:
  1. Parses `question_str` and strips/neutralizes slash commands (`_sanitize_slash_commands`) to avoid infinite webhook loops.
  2. Checks for image URLs in question (`identify_image_in_comment`) and passes `img_path` to `LiteLLMAIHandler` (which validates URL safety & content type).
  3. If triggered on a specific file (`file_question_path` / `file_question_content`), answers against full file content via `[pr_file_questions_prompts]`; otherwise compresses PR diff + optional ticket context (`use_ticket_context`) and queries `[pr_questions_prompts]`.
  4. Formats answer with quoted question header + `convert_to_markdown_v2`, stores in `data.answer` / `data.artifact`, and posts comment/threaded reply.
- **AI/LLM involvement**: High. Single completion call (`ModelType.REGULAR`), multimodal if image URL validated.
- **Output format**: Markdown answer echoing the sanitized question + response; JSON schema `PRQuestionsOutput` (`output_models.py`) under `--json-output`; `data.answer` for MOSAICO.
- **GitHub interaction, if applicable**: Reads issue/review comments (`get_issue_comments`), replies inline/issue comment, reacts with eyes reaction (`add_eyes_reaction`) and outcome reaction.
- **Configuration options**: `[pr_questions]` in [configuration.toml](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/configuration.toml#L293-L300) (`enable_help_text`, `use_ticket_context`). Internal context keys `PR_QUESTIONS.FILE_QUESTION_PATH` and `FILE_QUESTION_CONTENT`.
- **Dependencies**: `litellm`, `jinja2`, `aiohttp` (for image HEAD/GET validation in `litellm_ai_handler.py`).
- **Error handling**: Rejects missing question text gracefully; validates image URLs against SSRF (`url_safety.py`) and returns clean error string if image fetch fails; neutralizes accidental `/command` triggers in quoted questions.
- **Tests available**: `tests/unittest/test_pr_questions*.py`, `test_mosaico*.py`, `test_github_common.py`.
- **Limitations**: Only considers PR diff / single file / ticket summary (does not traverse full arbitrary codebase unless artifacts or repo context provide it); multi-turn memory exists natively in MOSAICO (`_history_for_context`) and `/ask_line`, not top-level `/ask`.
- **Thyms implementation instructions**: Build a `/ask` handler in Node.js API/worker reusing Thyms's PR context loader; store conversation turns in Postgres (`pr_qa_threads`) so React UI and GitHub comments share threaded Q&A history.
- **Estimated implementation complexity**: **Medium**.

---

## 4. Line-Level PR Q&A (`/ask_line`)

- **Feature name**: Interactive Line-Scoped Review Thread Q&A & Auto-Resolution
- **Description**: Handles `/ask` comments posted directly inside diff line review threads (GitHub PR review comments, GitLab MR discussions, Azure DevOps line threads), reconstructing exact hunk context, multi-turn conversation history, and optionally resolving the thread when the question asks to resolve or returns `[THREAD_RESOLVED]`.
- **User problem solved**: Lets developers ask targeted questions on an exact changed line (including follow-ups on an existing bot finding) without manually pasting code snippets.
- **CLI command or invocation method**: Triggered via inline diff comment `/ask ...` (internally rewritten to `/ask_line` with `--pr_line_questions.comment_id=...` / line/hunk metadata by webhook/Action runners) or CLI `ask_line` with line metadata args.
- **Source implementation file**: [pr_agent/commands/pr_line_questions.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/commands/pr_line_questions.py), [pr_agent/settings/pr_line_questions_prompts.toml](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/pr_line_questions_prompts.toml), [pr_agent/servers/github_common.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/servers/github_common.py) (`handle_line_comments`)
- **Main classes and functions**: `PR_LineQuestions` (`run`, `_prepare_prediction`, `_prepare_pr_answer`), `extract_hunk_lines_from_patch`.
- **Required inputs**: Target file path, start/end line numbers, side (`LEFT`/`RIGHT` or base/head), comment/thread ID, question string, optional conversation history from provider (`supports_line_question_history`).
- **Processing logic**:
  1. Webhook (`github_app.py`, `gitlab_webhook.py`, `azuredevops_server_webhook.py`) intercepts inline `/ask` and extracts line range, file, hunk, and prior comments in the thread.
  2. `PR_LineQuestions` extracts surrounding hunk context (`extract_hunk_lines_from_patch`), formats `conversation_history`, and calls LLM using `pr_line_questions_prompts.toml`.
  3. Checks `resolve_threads`: if LLM output contains `[THREAD_RESOLVED]` (or provider supports thread resolution), strips the sentinel token and resolves the thread via GraphQL/REST.
- **AI/LLM involvement**: Medium/High. Uses `[pr_line_questions_prompt]` with full hunk + prior thread transcript.
- **Output format**: Threaded inline reply comment; optional `<!-- pr-agent:line-question-reply -->` marker; strips `[THREAD_RESOLVED]`.
- **GitHub interaction, if applicable**: Reads PR review comment thread (`get_comment_thread` / GraphQL `pullRequest.reviewThreads`), replies inside thread, and resolves GraphQL review thread (`resolveReviewThread`) when authorized & configured.
- **Configuration options**: Dynamic settings populated during dispatch (`pr_line_questions.*` — `file_name`, `start_line`, `end_line`, `side`, `comment_id`, `thread_id`, `resolve_threads`, `enable_comment_markers`). Note these runtime keys are mostly absent from static `configuration.toml` (set by server adapters).
- **Dependencies**: `litellm`, `jinja2`, GitHub GraphQL (via PyGithub requester) / GitLab discussion API / ADO thread API.
- **Error handling**: Returns early cleanly if file/line cannot be matched to the PR diff or comment lacks text.
- **Tests available**: `tests/unittest/test_pr_line_questions*.py`, `test_github_common.py`.
- **Limitations**: Supported only on GitHub, GitLab, and Azure DevOps (`supported_platforms.md`); not usable on Bitbucket Cloud/Server, Gitea, Gerrit, CodeCommit, Local, or Plain-Diff.
- **Thyms implementation instructions**: Handle `pull_request_review_comment` webhooks in Thyms Node API -> enqueue BullMQ/worker job with thread ID + hunk lines -> store thread turns in Postgres -> reply via GitHub Octokit `createReplyForReviewComment` and resolve thread via GraphQL mutation.
- **Estimated implementation complexity**: **Medium**.

---

## 5. Code Suggestions & Improvement (`/improve`, `/improve_code` Deprecated Alias)

- **Feature name**: Committable Code Suggestions (`[pr_code_suggestions]` + Deprecated `/improve` Alias)
- **Description**: Originally a standalone `PRCodeSuggestions` tool generating commit-ready diff suggestions; **in PR-Agent v0.51 / current tree, `PRCodeSuggestions` has been removed and `/improve` & `/improve_code` now alias `PRReviewer`** while emitting a deprecation warning (`improve.alias_notice`: *"/improve has been merged into /review and will be removed in the next version."*). However, the entire `[pr_code_suggestions]` configuration section and suggestion validation/ranking/committable rendering machinery remain actively used by `PRReviewer`.
- **User problem solved**: Turns abstract review feedback into concrete, indentation-accurate, one-click committable code patches.
- **CLI command or invocation method**: Triggered automatically via `/review` (when `inline_code_comments=true`), or via deprecated `/improve` / `/improve_code` (which invokes `PRReviewer` and prepends deprecation notice). Note: `tests/health_test/main.py` still checks `PR Code Suggestions` header — flagged as stale legacy assertion relative to v0.51 fold-in.
- **Source implementation file**: [pr_agent/agent/command_registry.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/agent/command_registry.py#L67-L75), [pr_agent/commands/pr_reviewer.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/commands/pr_reviewer.py), [pr_agent/algo/suggestion_checks.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/suggestion_checks.py), [pr_agent/algo/code_replacement.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/code_replacement.py), [pr_agent/settings/pr_code_suggestions_prompts.toml](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/pr_code_suggestions_prompts.toml) *(retained/legacy prompt file)*.
- **Main classes and functions**:
  - `suggestion_checks.py`: `committable_code_suggestions_enabled` (handles canonical `committable_code_suggestions` AND deprecated typo `commitable_code_suggestions` with warning!), `suggestion_is_actionable`.
  - `code_replacement.py`: `reindent_to_line`, `shift_code_indentation`, `align_code_with_tabs`, `python_replacement_compiles`.
  - `pr_agent.py`: `_IMPROVE_ALIASES` & `alias_notice`.
- **Required inputs**: PR diff files + complete `head_file` lines for indentation anchoring and Python compilation validation.
- **Processing logic**:
  1. LLM outputs `existing_code` and `improved_code` + `relevant_file` + line bounds + `score`.
  2. `find_line_number_of_relevant_line_in_file` locates exact line numbers in hunk/head file (with `difflib.get_close_matches(..., cutoff=0.93)` fallback).
  3. `reindent_to_line` aligns YAML-stripped block indentation to the actual tab/space prefix of the target file line.
  4. `python_replacement_compiles` splices the replacement into `head_file` and calls `compile(..., "exec")` — rejects any Python suggestion that introduces a syntax error!
  5. Renders either GitHub ` ```suggestion ` block (when `committable_code_suggestions=true`) or `diff`/collapsible Markdown, respecting `suggestions_score_threshold`.
- **AI/LLM involvement**: Handled inside `PRReviewer`; note `config.model_reasoning` and `pr_code_suggestions_reflect_prompts.toml` / `demand_code_suggestions_self_review` reflect legacy self-reflection history (`configuration.toml:11` explicitly documents `#model_reasoning` as **unused**).
- **Output format**: Inline GitHub ` ```suggestion ` fence, Bitbucket/ADO `diff` fence, or summary table entries.
- **GitHub interaction, if applicable**: Posts PR review with `path`, `line`, `start_line`, `side="RIGHT"` containing ` ```suggestion ` block for one-click "Commit suggestion".
- **Configuration options**: `[pr_code_suggestions]` in [configuration.toml](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/configuration.toml#L302-L336) (approx. 30+ keys including `commitable_code_suggestions` [deprecated typo], `committable_code_suggestions` [canonical], `suggestions_score_threshold`, `num_code_suggestions_per_chunk`, `max_number_of_calls`, `extra_instructions`, `focus_only_on_problems`, `dual_publishing_score_threshold`, `allow_thumbs_up_down`, `enable_more_suggestions_checkbox`).
- **Dependencies**: Python built-in `compile()` AST syntax check, `difflib`, `git_patch_processing.py`.
- **Error handling**: Rejects out-of-range line spans, syntax-breaking Python replacements, and non-actionable diffs (`suggestion_is_actionable` drops no-op/comment-only replacements).
- **Tests available**: `tests/unittest/test_code_replacement.py`, `test_suggestion_checks.py`, `test_committable_suggestions.py`.
- **Limitations**: Only Python syntax compilation is verified natively; multi-file refactoring across non-adjacent hunks cannot be expressed as single-hunk GitHub suggestions.
- **Thyms implementation instructions**: Adopt PR-Agent's unified `/review` model directly (do NOT build a separate `/improve` command); port `reindent_to_line` and line-mapping into TypeScript, and optionally run TypeScript/ESLint/Python syntax validators on proposed patches before posting GitHub ` ```suggestion ` comments.
- **Estimated implementation complexity**: **Medium** (standalone engine) — **High** when integrated with hunk anchoring.

---

## 6. Deterministic Risk Engine, Structural Reach & Auto-Approval

- **Feature name**: Deterministic Risk Findings, Blast-Radius (Structural Reach), Merge Recommendation & Auto-Approval
- **Description**: A non-LLM rule & graph-consumption layer paired with `/review` that detects high-risk file categories deterministically, ingests precomputed dependency blast-radius JSON (`structural_reach`), computes an objective merge recommendation (`approve` / `request_changes` / `comment`), posts GitHub/GitLab commit statuses, and optionally auto-approves low-risk PRs or revokes prior approvals if new risky commits land.
- **User problem solved**: Solves LLM non-determinism on compliance/security gates (e.g., missed lockfile changes, CI workflow privilege escalations, DB migrations, large blast-radius edits) and enables safe automated merge gating.
- **CLI command or invocation method**: Executed automatically during `/review` when enabled; precomputed reach artifact produced by standalone CLI helper `python scripts/structural_reach_producer.py --repo . --base <SHA> --head <SHA> --out structural-reach.json`.
- **Source implementation file**: [pr_agent/algo/deterministic_risk.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/deterministic_risk.py), [pr_agent/algo/structural_reach.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/structural_reach.py), [pr_agent/algo/merge_verdict.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/merge_verdict.py), [pr_agent/algo/auto_approval.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/auto_approval.py), [scripts/structural_reach_producer.py](file:///c:/Users/Rishi/Documents/pr-agent/scripts/structural_reach_producer.py)
- **Main classes and functions**:
  - `evaluate_deterministic_risks` / `render_risk_checks` (`deterministic_risk.py`)
  - `load_structural_reach` / `render_structural_reach` (`structural_reach.py`)
  - `compute_merge_verdict` / `render_merge_recommendation_checks` (`merge_verdict.py`)
  - `evaluate_auto_approval` (`auto_approval.py`)
- **Required inputs**: Diff files & stats, CI check status (`get_head_ci_status`), branch staleness (`is_head_stale_against_base`), human author check (`are_all_authors_human`), optional `structural_reach.json` file (max 256 KB, workspace-confined).
- **Processing logic**:
  1. `deterministic_risk.py`: Runs deterministic checks on changed file paths & patches (e.g., dependency/lockfile edits, workflow/CI permissions, migrations/schema edits, binary files, secret-named files, huge file counts/churn, incomplete fetch warnings).
  2. `structural_reach.py`: Parses validated JSON (`version`, `reach`, `reach_unit`, `dependents`, `domains`, `cross_domain`) against workspace boundaries (`_ensure_path_within_workspace`), flagging cross-domain impact or exceeding `structural_reach_threshold`.
  3. `merge_verdict.py`: Combines LLM review verdict/effort score + deterministic risk failures + structural reach failures + stale/CI state into canonical `MergeVerdict` (`approve`, `request_changes`, `comment`).
  4. `auto_approval.py`: Only approves if host-only `config.enable_auto_approval=true`, verdict passes, effort <= `auto_approve_max_effort`, human authors verified, head CI passes/not stale, and `GithubProvider.auto_approve` / `GitLabProvider.auto_approve` re-verifies PR head SHA didn't shift mid-call (dismissing immediately if raced!). On push events (`revoke_auto_approval_on_push`), withdraws bot approvals before re-review.
- **AI/LLM involvement**: **None** (100% deterministic rules + tree-sitter static import graph in `structural_reach_producer.py`).
- **Output format**: Markdown checklist tables inside `/review` comment, GitHub Commit Status (`pr-agent/merge-recommendation` context via `publish_merge_recommendation_status`), and GitHub PR Review `EVENT="APPROVE"` carrying hidden `PRApprovalIdentity.AUTO` marker.
- **GitHub interaction, if applicable**: Reads repo check suites/CI status, commit comparison (staleness behind base), commit author bot/human verification, posts commit statuses, submits/dismisses `APPROVED` PR reviews.
- **Configuration options**: Host-only `config.enable_auto_approval`; `[pr_reviewer]` keys `deterministic_risk_checks`, `merge_recommendation`, `structural_reach_input_file`, `structural_reach_threshold`, `auto_approve_max_effort`, etc.
- **Dependencies**: `tree-sitter-language-pack` (optional, only for standalone `scripts/structural_reach_producer.py` CI script, NOT runtime `pr-agent`).
- **Error handling**: Fail-closed guards throughout: if head moves during `auto_approve`, immediately dismisses review; if push timestamp cannot be confirmed, fails closed; structural reach path traversal outside repo workspace raises/skips safely.
- **Tests available**: `tests/unittest/test_deterministic_risk.py`, `test_structural_reach.py`, `test_merge_verdict.py`, `test_auto_approval.py`.
- **Limitations**: `auto_approval` and `head_ci_status` / `head_staleness` / `author_human_check` only supported on GitHub and GitLab (explicitly return `False` in `is_supported` on Bitbucket, ADO, Gitea, Gerrit, CodeCommit, Local, Plain-Diff).
- **Thyms implementation instructions**: This maps **directly** to Thyms-Code's security auditing & AI code review goals! Implement deterministic risk checks and import-graph reach natively in TypeScript (using TypeScript Compiler API / AST / `web-tree-sitter` in worker), persist risk & verdict rows in PostgreSQL, surface rich risk breakdown cards in React UI, and gate GitHub Check Runs / auto-approvals deterministically.
- **Estimated implementation complexity**: **Medium** (rule engine + verdict) to **High** (multi-language AST reach producer).

---

## 7. Code Explanation, Diagrams & Help Q&A (`/help`, Disabled `/help_docs`)

- **Feature name**: Interactive Command Help, Bundled Docs Q&A, Architecture Diagrams & Disabled Repo-Docs Q&A
- **Description**: Provides `/help` (posts interactive command walkthrough table on supported platforms, OR `/help <question>` which retrieves relevant Markdown/mdx snippets from bundled `pr_agent/_help_docs/` and answers usage questions via LLM), PR flowchart/sequence diagrams inside `/describe`, and the **temporarily disabled** `/help_docs` command (`PRHelpDocs`, which clones a target repo and answers user questions over its documentation).
- **User problem solved**: Helps developers understand PR changes visually (diagrams/walkthroughs) and discover PR-Agent configuration/commands inline inside PRs without switching tabs.
- **CLI command or invocation method**: `pr-agent --pr_url <URL> help ["<question>"]`, PR comment `/help` or `/help <question>`. (`help_docs` is commented out in [command_registry.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/agent/command_registry.py#L86-L88)).
- **Source implementation file**: [pr_agent/commands/pr_help_message.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/commands/pr_help_message.py), [pr_agent/commands/pr_help_docs.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/commands/pr_help_docs.py) **(disabled)**, [pr_agent/servers/help.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/servers/help.py), [pr_agent/settings/pr_help_prompts.toml](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/pr_help_prompts.toml), [pr_agent/settings/pr_help_docs_prompts.toml](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/pr_help_docs_prompts.toml), [setup.py](file:///c:/Users/Rishi/Documents/pr-agent/setup.py) (packages `docs/docs/*.md(x)` into `pr_agent/_help_docs/`).
- **Main classes and functions**:
  - `PRHelpMessage` (`run`, `run_help_message`, `_prepare_prediction`, `_iter_help_docs`, `_select_relevant_snippets`, `_get_help_docs_root`)
  - `PRHelpDocs` (`run`, `_clone_repository`, `_gather_docs`, `_prepare_prediction` — currently unreachable via dispatcher)
  - `HelpMessage` (`get_general_commands_text`, `get_review_usage_guide`, `get_describe_usage_guide`, `get_improve_usage_guide`)
- **Required inputs**: Optional `question_str`; packaged `_help_docs` (fallback `docs/docs/`) for `/help <question>`.
- **Processing logic**:
  1. `/help` without question: checks `supports_checkbox_commands()` / `supports_markdown_tables()` and posts formatted command reference table (interactive `- [ ] /describe`, etc., or plain Markdown table on BBDC; unsupported notice on BB Cloud / Gerrit / CodeCommit / Local).
  2. `/help <question>`: loads all `.md`/`.mdx` files in `_help_docs/`, chunks/ranks sections by heading match + token budget (`max_model_tokens`), prompts `pr_help_prompts`, parses YAML (`response` + `relevant_sections`), formats cited doc links (`https://docs.pr-agent.ai/...`).
  3. `/help_docs` *(disabled)*: clones repo into `TemporaryDirectory`, scans `.md`/`.rst`, embeds headings, asks LLM. Disabled since `v0.36.1` due to credential-exposure issue `#2445` (cloning arbitrary/poisoned repo URLs with bot credentials/hooks).
- **AI/LLM involvement**: None for bare `/help`; Medium for `/help <question>` (doc RAG via heading/snippet packing + `ModelType.WEAK` or `REGULAR`).
- **Output format**: Interactive checkbox Markdown table or cited documentation answer comment.
- **GitHub interaction, if applicable**: Posts PR/issue comment; GitHub users can tick checkboxes (note: checkbox clicks trigger `issue_comment` `edited` webhook handled by `github_app.py` to execute checked commands!).
- **Configuration options**: `[pr_help_docs]` in [configuration.toml](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/configuration.toml#L367-L378) (exists even though `/help_docs` is disabled); `pr_help_prompts.toml`.
- **Dependencies**: `importlib.resources` (`pr_agent._help_docs`), `litellm`, `pyyaml`, `GitPython` (for disabled `PRHelpDocs`).
- **Error handling**: Missing `_help_docs` logs clean error; `/help_docs` rejected at `resolve_command()` registry boundary with "Unknown command" style handling.
- **Tests available**: `tests/packaging/test_help_docs_package.py`, `tests/unittest/test_docs_help_corpus.py`, `test_pr_help_message*.py`.
- **Limitations**: Bare `/help` unavailable on Bitbucket Cloud, Gerrit, CodeCommit, Local; `/help <question>` unavailable on Local & Plain-diff; `/help_docs` disabled until safe clone isolation exists.
- **Thyms implementation instructions**: For Thyms, expose an interactive command palette & PR help message in GitHub comments (checkbox triggering), and build any documentation Q&A inside Thyms's React dashboard / API rather than cloning arbitrary repos with shared service tokens.
- **Estimated implementation complexity**: **Low** (`/help` table) — **Medium** (`/help <q>` RAG).

---

## 8. Documentation Generation (`/add_docs`)

- **Feature name**: Automated Code Docstring Generation
- **Description**: Scans changed files in a PR for newly added or modified functions/classes lacking documentation, generates language-idiomatic docstrings (Python Google/NumPy/reST, JSDoc, GoDoc, Rustdoc, JavaDoc, C# XML, etc.), and either commits them as inline PR review suggestions/comments or writes them locally.
- **User problem solved**: Eliminates undocumented new APIs/functions introduced during fast feature development.
- **CLI command or invocation method**: `pr-agent --pr_url <URL> add_docs`, PR comment `/add_docs`.
- **Source implementation file**: [pr_agent/commands/pr_add_docs.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/commands/pr_add_docs.py), [pr_agent/settings/pr_add_docs_prompts.toml](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/pr_add_docs_prompts.toml), [pr_agent/settings/pr_add_docs.toml](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/pr_add_docs.toml)
- **Main classes and functions**: `PRAddDocs` (`run`, `_prepare_prediction`, `_prepare_pr_docs`, `push_inline_docs`, `dedent_code`, `get_docs_for_language`).
- **Required inputs**: PR diff with `head_file` content, language classification (`set_file_languages`), language extension blacklist (`docs_blacklist_extensions`).
- **Processing logic**:
  1. Filters out non-code/blacklisted extensions (`docs_blacklist_extensions`: e.g. `.md`, `.json`, `.toml`, `.lock`, etc.) via `filter_files_by_extensions`.
  2. Maps file extension/language to configured docstyle hint from `pr_add_docs.toml` (`get_docs_for_language`).
  3. Sends compressed diff to LLM (`pr_add_docs_prompts.toml`), parses YAML list of file/line/docstring blocks, dedents/re-indents docstrings against `relevant_line` (`dedent_code`), and publishes inline review comments (`push_inline_docs` with per-item retry/fallback).
- **AI/LLM involvement**: High. Single LLM pass (`ModelType.REGULAR`) producing structured YAML docstring suggestions.
- **Output format**: Inline PR review comments with committable ` ```suggestion ` blocks (where supported) or diff-formatted inline/PR comments.
- **GitHub interaction, if applicable**: Reads PR diff + `head_file` blobs; posts inline PR review comments with committable docstrings (`publish_inline_comments`).
- **Configuration options**: `[pr_add_docs]` in [configuration.toml](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/configuration.toml#L338-L350) (`extra_instructions`, `docs_style`, `file_docstring_format`, `skip_generated_code`, etc.) + `pr_add_docs.toml` (`docs_blacklist_extensions`, language docstyles).
- **Dependencies**: `litellm`, `pyyaml`, `jinja2`, `language_handler.py`.
- **Error handling**: Retries failed batch inline publish item-by-item; skips files whose content failed to fetch or match blacklisted extensions.
- **Tests available**: `tests/unittest/test_pr_add_docs*.py`.
- **Limitations**: Operates strictly on diff-touched components (doesn't backfill untouched repo files); AST verification of doc placement is heuristic line matching.
- **Thyms implementation instructions**: Reimplement cleanly as a worker job using TypeScript + Tree-sitter AST node targeting (`FunctionDeclaration`, `ClassDeclaration`, `MethodDefinition`) so docstrings insert at exact AST line offsets rather than relying on LLM line-number guesses.
- **Estimated implementation complexity**: **Medium**.

---

## 9. Changelog Generation (`/update_changelog`)

- **Feature name**: Automated `CHANGELOG.md` Entry Generation & Guarded Commit
- **Description**: Summarizes PR changes into an idiomatic `CHANGELOG.md` entry (matching existing changelog formatting style), optionally commits the updated file directly to the PR branch with `[skip ci]` and posts a commit review, or publishes the entry as a PR comment.
- **User problem solved**: Keeps release changelogs consistent and up to date without merge conflicts or forgotten entries.
- **CLI command or invocation method**: `pr-agent --pr_url <URL> update_changelog [--pr_update_changelog.push_changelog_changes=true]`, PR comment `/update_changelog`.
- **Source implementation file**: [pr_agent/commands/pr_update_changelog.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/commands/pr_update_changelog.py), [pr_agent/settings/pr_update_changelog_prompts.toml](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/pr_update_changelog_prompts.toml), [pr_agent/algo/code_fence.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/code_fence.py)
- **Main classes and functions**: `PRUpdateChangelog` (`run`, `_prepare_prediction`, `_prepare_pr_changelog`, `_push_changelog_update`, `_update_changelog_file`), `strip_wrapping_code_fence` (`code_fence.py`), `FileContentSnapshot` & `ConcurrentFileUpdateError` (`git_provider.py`).
- **Required inputs**: PR diff, commits, PR title/description, existing `CHANGELOG.md` from head branch (or empty if creating).
- **Processing logic**:
  1. Reads existing `CHANGELOG.md` head snippet (`FileContentSnapshot` with SHA/revision tag) to match style & detect concurrent edits.
  2. Prompts LLM with diff + changelog header/example (`pr_update_changelog_prompts.toml`), strips wrapping Markdown code fences cleanly (`strip_wrapping_code_fence`, preserving trailing inline backticks).
  3. If `push_changelog_changes=true` AND `git_provider.is_supported("push_code")` (blocked when `config.restricted_mode=true` or cross-repo fork on Bitbucket), commits updated `CHANGELOG.md` via `create_or_update_pr_file(..., message="Update CHANGELOG.md [skip ci]")` using optimistic concurrency (`snapshot` SHA check) and optionally creates a commit review (`supports_changelog_update_review`); otherwise posts the changelog block as a PR comment.
- **AI/LLM involvement**: Medium. Single `ModelType.REGULAR` completion producing Markdown bullet lines.
- **Output format**: Git commit to `CHANGELOG.md` + optional commit review, or PR comment (`## CHANGELOG.md update`).
- **GitHub interaction, if applicable**: Reads `CHANGELOG.md` contents/SHA on head branch, updates file via Contents API (`update_file`/`create_file`), optionally posts PR review referencing commit.
- **Configuration options**: `[pr_update_changelog]` in [configuration.toml](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/configuration.toml#L352-L359) (`push_changelog_changes`, `extra_instructions`, `add_pr_link`, `skip_ci_on_push`, `changelog_file_name`, `create_review`). Global guard: `config.restricted_mode`.
- **Dependencies**: `litellm`, `jinja2`, `code_fence.py`.
- **Error handling**: Catches `ConcurrentFileUpdateError` (stale SHA if another commit landed) and falls back cleanly or errors without corrupting `CHANGELOG.md`; `strip_wrapping_code_fence` prevents unclosed fences from corrupting the rest of `CHANGELOG.md`.
- **Tests available**: `tests/unittest/test_pr_update_changelog*.py`, `test_code_fence.py`.
- **Limitations**: Commit push supported natively only on GitHub, GitLab, Bitbucket Cloud (same-repo PRs), and Gitea; Bitbucket Server, ADO, Gerrit, CodeCommit, Local, Plain-Diff degrade to posting comments (`supported_platforms.md`).
- **Thyms implementation instructions**: Reimplement in TypeScript worker (`ChangelogGeneratorService`) with GitHub Contents API optimistic SHA check and optional toggle in Thyms repository settings UI (PostgreSQL).
- **Estimated implementation complexity**: **Medium**.

---

## 10. Label Generation (`/generate_labels`)

- **Feature name**: AI Repository-Aware PR Label Suggestion & Application
- **Description**: Analyzes PR changes against repository custom label definitions (`pr_custom_labels.toml` / `.pr_agent.toml` / existing repo labels) to classify and apply labels to the PR.
- **User problem solved**: Automates triage and categorization across large engineering orgs with strict taxonomy rules.
- **CLI command or invocation method**: `pr-agent --pr_url <URL> generate_labels`, PR comment `/generate_labels`.
- **Source implementation file**: [pr_agent/commands/pr_generate_labels.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/commands/pr_generate_labels.py), [pr_agent/settings/pr_custom_labels_prompts.toml](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/pr_custom_labels_prompts.toml), [pr_agent/settings/custom_labels.toml](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/custom_labels.toml), [pr_agent/settings/pr_custom_labels.toml](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/pr_custom_labels.toml)
- **Main classes and functions**: `PRGenerateLabels` (`run`, `_prepare_prediction`, `_prepare_pr_labels`), `Labels` (`pr_generate_labels.py` Pydantic model), `set_custom_labels`, `filter_generated_labels`, `get_user_labels` (`utils.py`).
- **Required inputs**: PR diff, repo label descriptions (`custom_labels` TOML table or GitHub/GitLab/ADO/Gitea label list).
- **Processing logic**:
  1. Loads `custom_labels` definitions (`[custom_labels]` / `[pr_custom_labels]`), falling back to built-in defaults (`Bug`, `Feature`, `Security`, etc.).
  2. Prompts LLM with diff + allowed label definitions (`pr_custom_labels_prompts.toml`), validates YAML output using Pydantic `Labels` model, filters out unknown/hallucinated labels (`filter_generated_labels`), preserves user-applied labels (`get_user_labels`), and calls `publish_labels` (or posts a PR comment where `get_labels` isn't supported).
- **AI/LLM involvement**: Medium. Single LLM call (`ModelType.REGULAR` / `WEAK`).
- **Output format**: Native PR labels on GitHub/GitLab/ADO/Gitea; Markdown comment on Bitbucket/Gerrit/CodeCommit/Local/Plain-Diff; `--json-output` (`PRLabelsOutput`).
- **GitHub interaction, if applicable**: Reads repo labels & current PR labels; sets combined labels on PR issue object.
- **Configuration options**: `[custom_labels]` (`custom_labels.toml`), `[pr_custom_labels]` (`pr_custom_labels.toml`), `config.enable_custom_labels`.
- **Dependencies**: `pydantic`, `litellm`, `pyyaml`.
- **Error handling**: Pydantic validation fallback on invalid YAML; skips invalid labels safely instead of failing entire run.
- **Tests available**: `tests/unittest/test_pr_generate_labels*.py`, `test_custom_labels.py`.
- **Limitations**: Custom label matching quality depends heavily on clear label descriptions in repo config.
- **Thyms implementation instructions**: Simple TypeScript module in worker using structured JSON output constrained to an `enum` of the repository's fetched GitHub labels.
- **Estimated implementation complexity**: **Low**.

---

## 11. Similar Issue Vector Indexing & Search (`/similar_issue`)

- **Feature name**: Semantic Similar Issue Detection via Vector Embeddings
- **Description**: Indexes a GitHub repository's historical issues (and optionally current PR issue references) into a vector database (Pinecone, LanceDB, or Qdrant) using OpenAI `text-embedding-ada-002`, then retrieves and links the most semantically similar issues when invoked on an issue URL.
- **User problem solved**: Surfaces duplicate bug reports, prior root-cause discussions, and historical fixes directly inside new issues.
- **CLI command or invocation method**: `pr-agent --issue_url https://github.com/org/repo/issues/123 similar_issue`, GitHub issue comment `/similar_issue`.
- **Source implementation file**: [pr_agent/commands/pr_similar_issue.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/commands/pr_similar_issue.py), [pr_agent/settings/configuration.toml](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/configuration.toml#L494-L535)
- **Main classes and functions**: `PRSimilarIssue` (`run`, `get_similar_issues`, `update_index_with_new_issues`), `PineconeVectorStore`, `LanceDBVectorStore`, `QdrantVectorStore`, `openai.embeddings.create` wrapper.
- **Required inputs**: GitHub issue URL (`--issue_url`), `OPENAI.KEY` (hardcoded `text-embedding-ada-002`!), optional `similar-issue` extra dependencies (`pinecone`, `lancedb`, `qdrant-client`, `pandas`), plus vector DB credentials/paths.
- **Processing logic**:
  1. Checks class-level `git_provider_cls.supports_issue_indexing()` — immediately aborts with notice if not GitHub (`GithubProvider` only!).
  2. Connects to configured backend (`pinecone`, `lancedb`, or `qdrant`), computes diff of unindexed repo issues up to `max_issues_to_scan`, chunks/truncates text (`max_tokens_per_issue`), embeds via OpenAI `text-embedding-ada-002`, upserts vectors + metadata (`issue_number`, `status`, `title`, `created_at`).
  3. Embeds target issue and executes top-K cosine similarity search, filtering by threshold & deduping, then posts formatted Markdown table of related issues.
- **AI/LLM involvement**: Embeddings only (`openai` `text-embedding-ada-002`, hardcoded in `pr_similar_issue.py`!). No chat completion call.
- **Output format**: GitHub issue comment listing top similar issues with similarity percentages and open/closed status.
- **GitHub interaction, if applicable**: Lists repo issues (`repo.get_issues`), reads issue bodies & comments, posts issue comment.
- **Configuration options**: `[pr_similar_issue]` (`skip_comments`, `force_update_new_issues`, `max_issues_to_scan`, `vectordb`), `[pinecone]`, `[lancedb]`, `[qdrant]` in [configuration.toml](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/configuration.toml#L494-L535).
- **Dependencies**: Optional dependency group `similar-issue` (`pandas`, `pinecone`, `lancedb`, `qdrant-client`) + `openai` (`text-embedding-ada-002`).
- **Error handling**: Fails gracefully with explicit install/unsupported message if provider isn't GitHub, dependencies are missing, or OpenAI key is unset.
- **Tests available**: `tests/unittest/test_similar_issue_qdrant_collection.py`, `test_pr_similar_issue*.py`.
- **Limitations**: **GitHub-only** (`supports_issue_indexing` returns `False` on all other 9 providers); hardcoded legacy `text-embedding-ada-002` model and direct OpenAI SDK usage (bypasses LiteLLM abstraction); disabled in `.github/workflows/pr-agent-review.yaml`.
- **Thyms implementation instructions**: **Superior architecture in Thyms**: Use **PostgreSQL + `pgvector`** (already using PostgreSQL!) instead of external Pinecone/Qdrant/LanceDB, and modernize embeddings to configurable models (e.g. `text-embedding-3-small`). Trigger indexing incrementally on `issues` webhooks.
- **Estimated implementation complexity**: **Medium** (with `pgvector` in Postgres).

---

## 12. Ticket & Issue Compliance Context

- **Feature name**: Multi-Tracker Ticket Context Extraction & PR Compliance Verification
- **Description**: Automatically extracts linked ticket/issue identifiers from PR bodies, commit messages, and branch names across 6 issue trackers (GitHub Issues + Sub-issues, GitLab Issues, Azure DevOps Work Items, Jira Cloud, Asana, Linear), fetches ticket descriptions/acceptance criteria/labels within token budgets, and feeds them into `/review`, `/describe`, and `/ask`.
- **User problem solved**: Prevents reviewers/AI from evaluating code in a vacuum without knowing the business requirements or bug report being fixed.
- **CLI command or invocation method**: Automatically invoked by `PRReviewer`, `PRDescription`, and `PRQuestions` (when enabled via config flags like `require_ticket_analysis_review` / `use_ticket_context`).
- **Source implementation file**: [pr_agent/commands/ticket_pr_compliance_check.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/commands/ticket_pr_compliance_check.py) (1,677 lines), [pr_agent/settings/configuration.toml](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/configuration.toml#L473-L563) (`[jira]`, `[asana]`, `[linear]`, `[azure_devops]`)
- **Main classes and functions**: `extract_and_cache_pr_tickets`, `check_tickets_relevancy`, `fit_related_tickets_to_prompt_budget`, `_fetch_github_ticket`, `_fetch_gitlab_ticket`, `_fetch_jira_tickets`, `_fetch_asana_tickets`, `_fetch_linear_tickets`, `_fetch_ado_work_items`.
- **Required inputs**: PR body, branch name, commit messages, provider credentials / tracker API keys (`JIRA.*`, `ASANA.*`, `LINEAR.*`), host allowlist (`config.repo_context_sibling_repos` for cross-repo GitHub/GitLab tickets).
- **Processing logic**:
  1. Scans PR body/branch for closing keywords, issue URLs, `#123` refs, Jira keys (`PROJ-123`), Asana GIDs, Linear IDs (`ENG-42`), and ADO work item links (`AB#123` / linked items).
  2. Respects `repo_context_sibling_repos` & actor read permissions on GitHub/GitLab so untrusted PRs cannot exfiltrate private cross-repo issue bodies!
  3. Fetches tickets + GitHub sub-issues via REST/GraphQL, deduplicates, stores in `context["related_tickets"]`, and trims dynamically via `fit_related_tickets_to_prompt_budget` to protect prompt diff space.
  4. `PRReviewer` evaluates ticket compliance (`require_ticket_analysis_review` -> outputs `ticket_compliance_check` score: `Compliant` / `Partially compliant` / `Not compliant` / `Requires clarification`).
- **AI/LLM involvement**: Prompt enrichment across `/review` (evaluates requirement compliance), `/describe`, and `/ask`.
- **Output format**: Formatted `Related Ticket Info` prompt block + `Ticket Compliance` section inside `/review` output (`ticket_markdown_logic` in `utils.py`).
- **GitHub interaction, if applicable**: Reads GitHub Issues, GraphQL `subIssues`, and cross-repo issues (when allowlisted & actor-authorized).
- **Configuration options**: `[pr_reviewer]` (`require_ticket_analysis_review`, `check_pr_additional_content`), `[pr_questions]` (`use_ticket_context`), `[jira]`, `[asana]`, `[linear]`, `[azure_devops]`, `config.repo_context_sibling_repos`.
- **Dependencies**: `requests`/`aiohttp`, `PyGithub`, `python-gitlab`, `azure-devops`, Jira/Asana/Linear API tokens.
- **Error handling**: Network/auth failures per tracker degrade gracefully (log warning, omit failed ticket, do not crash PR review).
- **Tests available**: `tests/unittest/test_ticket_pr_compliance_check*.py`, `tests/health_test/test_github_smoke.py` (tests live GitHub ticket extraction on PR #2940).
- **Limitations**: Jira server/pat variants limited to Jira Cloud REST v2/bearer-or-basic config; cross-repo GitHub/GitLab lookups require explicit `repo_context_sibling_repos` allowlisting.
- **Thyms implementation instructions**: Build a modular `TicketContextAdapter` interface in Thyms (`GitHubIssuesAdapter`, `LinearAdapter`, `JiraAdapter`) triggered on PR ingest in worker; store fetched issue summaries in Postgres (`pr_linked_tickets`) with strict org-tenant permission checks.
- **Estimated implementation complexity**: **Medium–High** (multi-tracker integrations).

---

## 13. Agent Skills (`SKILL.md`), Repo Context (`AGENTS.md`) & CI Artifacts

- **Feature name**: Instruction & Context Augmentation (`SKILL.md`, `AGENTS.md`, Precomputed CI Artifacts)
- **Description**: Three complementary mechanisms for injecting custom coding guidelines and repository architecture context into prompts:
  1. **Agent Skills (`skills_loader.py`)**: Reads `SKILL.md` files (with YAML frontmatter `name`, `description`, optional triggers/command filters) from configured directories/paths and injects a shared skills block (`prompt_fragments.py`) — optimized to share Anthropic prompt cache prefixes across `/review`, `/describe`, and `/ask`.
  2. **Repo Context (`repo_context.py`)**: Reads `AGENTS.md` (default) or configured globs/files/sibling-repo files from the trusted default/target branch, optionally expanding `@path` imports, filtering secrets, and caching per commit SHA.
  3. **CI Artifacts (`artifacts.py` + `scripts/review_context/graph_bundle_ts.py`)**: Reads prebuilt CI output files (e.g., Tree-sitter static call-graph & caller bundles from `graph_bundle_ts.py` or test/lint reports) passed via `ARTIFACT_PATH` / `[artifacts]` restricted inside `GITHUB_WORKSPACE` / repo root, automatically redacting credential patterns before sending to the LLM.
- **User problem solved**: Teaches PR-Agent team-specific architecture conventions, security policies, and whole-repo symbol callers without embedding massive monorepos into every prompt.
- **CLI command or invocation method**: Passive/automatic during command execution; CI bundle generated via `python scripts/review_context/graph_bundle_ts.py --repo ... --base ... --head ... --pr ...`.
- **Source implementation file**: [pr_agent/algo/skills_loader.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/skills_loader.py), [pr_agent/algo/repo_context.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/repo_context.py), [pr_agent/algo/artifacts.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/artifacts.py), [pr_agent/algo/prompt_fragments.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/prompt_fragments.py), [scripts/review_context/graph_bundle_ts.py](file:///c:/Users/Rishi/Documents/pr-agent/scripts/review_context/graph_bundle_ts.py)
- **Main classes and functions**:
  - `get_skills_context` / `parse_skill_frontmatter` (`skills_loader.py`)
  - `get_repo_context` / `_fetch_repo_context_entries` / `_expand_imports` (`repo_context.py`)
  - `inject_artifact_context` / `validate_artifact_path` (`artifacts.py`)
  - `render_skills_prefix` (`prompt_fragments.py`)
- **Required inputs**: `SKILL.md` paths (`[skills]`), repo files (`config.repo_context_files`), artifact file (`[artifacts]` / `ARTIFACT_PATH` + `ARTIFACT_INSTRUCTIONS`).
- **Processing logic**:
  1. `skills_loader.py`: Resolves local skill dirs safely, parses YAML frontmatter, filters to skills enabled for current command, caps total size/count, renders `<skills>` prefix.
  2. `repo_context.py`: Reads files strictly from `default_branch` (by default) or PR `target_branch` (never untrusted PR head!), resolves globs (capped at `repo_context_max_glob_matches`), checks host-only `repo_context_sibling_repos` & actor read access for sibling repos, truncates cleanly to `repo_context_max_lines` (default 500), caches in process TTL cache keyed on commit SHA.
  3. `artifacts.py`: Verifies regular file inside allowed root (rejects symlinks outside root, `/proc`, oversized files), redacts API keys/tokens via `redact_credentials`, and injects only into commands listed in `artifacts.target_commands` (note legacy `target_tools` fallback!).
  4. `graph_bundle_ts.py`: Hostile-input-hardened Tree-sitter 30-language builder (`tree-sitter-language-pack`), skips secret files (`.env*`, `*.pem`, `*.key`), reads git blobs with `core.hooksPath=/dev/null` and `protocol.allow=never`, caps output at ~12k tokens.
- **AI/LLM involvement**: Prompt context enrichment; `LiteLLMAIHandler._split_system_prompt_for_skills_cache` adds an Anthropic `ephemeral` cache breakpoint right after `render_skills_prefix` (`#4007`).
- **Output format**: Structured XML/Markdown sections injected into `system` or `user` prompts (`repo_context`, `skills_context`, `artifact_context`).
- **GitHub interaction, if applicable**: Reads repo contents at default/base commit SHA; cross-repo reads check actor authorization via GitHub API. `.github/workflows/pr-agent-review.yaml` demonstrates isolated 3-job unprivileged parser pipeline (`prepare_review` -> `review_context` -> `pr_agent_job`).
- **Configuration options**: `[config]` (`repo_context_files`, `repo_context_from_default_branch`, `repo_context_max_lines`, `repo_context_expand_imports`, `repo_context_max_glob_matches`, `repo_context_sibling_repos`, `repo_context_sibling_namespaces`, `repo_context_max_sibling_files`), `[skills]` (`enabled`, `paths`, etc.), `[artifacts]` (`path`, `instructions`, `max_chars`, `target_commands`, deprecated `target_tools`).
- **Dependencies**: `pyyaml` (frontmatter), `git_provider`, optional `tree-sitter` / `tree-sitter-language-pack==1.22.1` for standalone `graph_bundle_ts.py`.
- **Error handling**: Missing skill/repo/artifact files warn and degrade gracefully to empty context without aborting reviews; security violations (symlink escape, unapproved sibling repo, oversized file) fail closed.
- **Tests available**: `tests/unittest/test_skills_loader*.py`, `test_repo_context*.py`, `test_artifacts*.py`, `test_review_context_workflow.py`, `scripts/review_context/test_hardening.py`.
- **Limitations**: Sibling repo fetching is strictly gated to host-only configuration (repo `.pr_agent.toml` cannot whitelist sibling repos).
- **Thyms implementation instructions**: Load `AGENTS.md` / `SKILL.md` strictly from trusted default branch in Thyms worker; run Tree-sitter context bundling inside an isolated ephemeral sandbox/container with zero secrets; store repo rules in Postgres alongside file-based `AGENTS.md`.
- **Estimated implementation complexity**: **High** (especially hardened Tree-sitter context bundler).

---

## 14. Configuration System, Policy Enforcement & `/config` Command

- **Feature name**: Multi-Layer Dynaconf Configuration, Security Boundary, Request Policy & `/config` Inspection
- **Description**: Layered configuration engine merging 20 bundled TOML files (`configuration.toml`, prompts, ignores, labels, i18n), environment variables (`SECTION__KEY`), host `--extra_config_url` TOMLs, org-wide `global_settings_repo`, GitLab subgroup settings, repo-root `.pr_agent.toml`, monorepo per-directory `.pr_agent.toml`, CLI/comment `--section.key=value` flags, and `/config` live inspection — enforced by strict privilege allowlists/blocklists and pre-command request policies.
- **User problem solved**: Gives platform operators multi-tenant security control (locking down secrets/models/host rules) while letting individual teams and monorepo subdirectories customize review behavior.
- **CLI command or invocation method**: `pr-agent --pr_url <URL> config` (or `/config`, `/settings`), CLI flags `--section.key=val`, `--extra_config_url`, `--config-branch`.
- **Source implementation file**: [pr_agent/config_loader.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/config_loader.py), [pr_agent/config_security.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/config_security.py), [pr_agent/custom_merge_loader.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/custom_merge_loader.py), [pr_agent/git_providers/utils.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/git_providers/utils.py), [pr_agent/agent/request_policy.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/agent/request_policy.py), [pr_agent/commands/pr_config.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/commands/pr_config.py), [pr_agent/algo/cli_args.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/cli_args.py)
- **Main classes and functions**:
  - `get_settings`, `safe_request_cycle_context`, `apply_secrets_manager_config` (`config_loader.py`)
  - `is_repo_host_only_key`, `should_skip_config_key`, `REPO_HOST_ONLY_KEYS_BY_SECTION`, `CLI_HOST_ONLY_KEYS_BY_SECTION`, `REPO_PER_DIRECTORY_OVERRIDABLE_SECTIONS` (`config_security.py`)
  - `validate_file_security` (`custom_merge_loader.py` — 100 MB limit, max depth 50, bans `includes`/`preload`/`dynaconf_merge`/`loaders`/`settings_module`/`envvar_prefix`)
  - `apply_host_settings`, `apply_repo_settings`, `_get_per_directory_settings` (`git_providers/utils.py`)
  - `enforce_request_policy`, `RequestOutcome.SKIPPED` (`request_policy.py`)
  - `PRConfig` (`commands/pr_config.py`), `CliArgs.validate_user_args` (`algo/cli_args.py`)
- **Required inputs**: TOML files, env vars, optional target PR repo `.pr_agent.toml` on default/configured branch (`config_branch`).
- **Processing logic**:
  1. Startup loads 20 TOMLs via `custom_merge_loader` + `env_loader` (`AUTO_CAST_FOR_DYNACONF=false`).
  2. Each request deep-copies `global_settings` into `starlette_context.context["settings"]` for concurrency isolation.
  3. `apply_repo_settings`: loads host `extra_config_url` (with `PR_AGENT_EXTRA_CONFIG_AUTH_HEADER`), restores authenticated provider mode, loads org global/subgroup settings + repo `.pr_agent.toml` filtering out `REPO_HOST_ONLY_KEYS_BY_SECTION`, loads monorepo per-directory `.pr_agent.toml` files (shallowest first, bounded by `per_directory_settings_max_files=20`, overridable sections only), re-applies env overrides so env vars win.
  4. `enforce_request_policy`: checks title/sender/repo/branch/label ignore/include regex rules (`UserRegexBudget`) — returns `RequestOutcome.SKIPPED` cleanly without failing the webhook/CLI.
  5. `PRConfig` renders active config excluding `config.skip_keys` and secret/credential keys (`*key*`, `*token*`, `*secret*`, etc.).
- **AI/LLM involvement**: None (`/config` is pure deterministic dump).
- **Output format**: `/config` posts formatted YAML inside a collapsible `<details>` block (or Markdown file/stdout in local/plain-diff modes); invalid repo `.pr_agent.toml` posts redacted configuration error comments (`handle_configurations_errors`).
- **GitHub interaction, if applicable**: Reads `.pr_agent.toml` from default branch or `--config-branch`, reads tree for monorepo configs, reads org repo (`global_settings_repo`).
- **Configuration options**: Every section in `configuration.toml` (658 lines), especially `[config]` keys (`use_repo_settings_file`, `use_global_settings_file`, `use_group_settings_file`, `global_settings_repo`, `enable_per_directory_settings`, `extra_config_url`, `ignore_pr_*`, `include_pr_labels`, `skip_keys`, `bot_display_name`).
- **Dependencies**: `dynaconf`, Python `tomllib`, `starlette-context`, `pyyaml`.
- **Error handling**: Rollback to `previous_settings` on malformed host/repo TOMLs; syntax errors in repo `.pr_agent.toml` are redacted (strips secrets) and surfaced on the PR (`handle_configurations_errors`) without crashing other valid config layers; untrusted CLI/comment attempts to mutate `CLI_HOST_ONLY_KEYS_BY_SECTION` are rejected via `CliArgs.validate_user_args`.
- **Tests available**: `tests/unittest/test_config_security*.py`, `test_custom_merge_loader*.py`, `test_apply_repo_settings*.py`, `test_per_directory_settings*.py`, `test_request_policy.py`, `test_config_reference.py`, `test_pr_config.py`.
- **Limitations**: Shallow section key merge replaces list/dict values instead of deep-merging arrays (`AGENTS.md`); `load_dotenv=False` means `.env` files are intentionally ignored unless loaded externally.
- **Thyms implementation instructions**: In Thyms-Code, replace Dynaconf + runtime TOML tempfiles with: (1) typed Zod config schema in shared TypeScript package, (2) PostgreSQL org/repo settings tables + read-only repo `.thyms.toml` (or `.pr_agent.toml` compatibility parser) filtered through a strict Zod schema stripping host-only keys, and (3) Postgres-stored ignore/include policy rules evaluated before enqueuing worker jobs.
- **Estimated implementation complexity**: **High** (many security boundaries & precedence rules).

---

## 15. GitHub Integration (App, Action, Polling, Lambda, Check Runs)

- **Feature name**: GitHub Full-Lifecycle Integration
- **Description**: Supports 5 distinct GitHub operational modes via `GithubProvider` and server runners: (1) GitHub App webhook server (`github_app.py`), (2) GitHub Action Docker runner (`github_action_runner.py` + `action.yaml`), (3) AWS Lambda async handoff webhook (`github_lambda_webhook.py` + `lambda_handoff.py`), (4) GitHub Notifications Polling Bot (`github_polling.py`), and (5) CLI PAT / App Installation mode (`GithubProvider`).
- **User problem solved**: Enables seamless zero-config deployment whether teams self-host webhooks, run serverless Lambdas, trigger inside CI Actions, or poll mentions behind strict corporate firewalls (no inbound webhook port required!).
- **CLI command or invocation method**: `gunicorn ... pr_agent.servers.github_app:app`, `python pr_agent/servers/github_polling.py`, GitHub Action `uses: the-pr-agent/pr-agent@main`, or CLI `GITHUB__USER_TOKEN=... pr-agent --pr_url ...`.
- **Source implementation file**: [pr_agent/git_providers/github_provider.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/git_providers/github_provider.py), [pr_agent/servers/github_app.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/servers/github_app.py), [pr_agent/servers/github_common.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/servers/github_common.py), [pr_agent/servers/github_action_runner.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/servers/github_action_runner.py), [pr_agent/servers/github_polling.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/servers/github_polling.py), [pr_agent/servers/github_lambda_webhook.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/servers/github_lambda_webhook.py), [action.yaml](file:///c:/Users/Rishi/Documents/pr-agent/action.yaml)
- **Main classes and functions**: `GithubProvider` (3,407 lines — `Auth.AppInstallationAuth` / `Auth.Token`, GraphQL batch blob fetcher, `start_check_run`/`finish_check_run`, `publish_merge_recommendation_status`, `react_to_outcome`, `auto_approve`, `revoke_auto_approval`), `handle_github_webhooks`, `handle_comments_on_pr`, `handle_new_pr_opened`, `handle_push_trigger_for_new_commits`, `handle_pull_request_review_submitted`, `handle_closed_pr`.
- **Required inputs**: PAT (`GITHUB.USER_TOKEN`) OR GitHub App (`GITHUB.APP_ID`, `GITHUB.PRIVATE_KEY`, `GITHUB.WEBHOOK_SECRET`), optional `GITHUB.BASE_URL` (GHES support).
- **Processing logic**:
  - `github_app.py`: Verifies `x-hub-signature-256` HMAC (refuses unconfigured webhook secrets with 403!), hands off on Lambda or schedules FastAPI `BackgroundTasks`, deduplicates `X-GitHub-Delivery` + push-trigger backlog (`push_trigger_slot`), creates/updates GitHub Check Runs, tracks interactive checkbox clicks in edited bot comments, revokes bot auto-approvals on push (`revoke_auto_approval_on_push`), ignores merge-from-base pushes (`pushed_base_branch_merge`).
  - `github_polling.py`: Polls `GET /notifications` with `If-Modified-Since`, filters against host allowlist `github.polling_repositories`, spawns isolated subprocess/worker per notification comment `@mention` or command, marks thread read only after clean handling.
  - `GithubProvider`: Batches GraphQL blob reads (`_GRAPHQL_BLOB_BATCH = 25`) when `>= 3` files are needed, guards truncated GitHub file lists (`IncompletePullRequestFilesError`), implements PyGithub 2.x pacing/retries, and detects own check runs via app slug vs `github-actions` run ID.
- **AI/LLM involvement**: Transport/orchestration layer only; delegates AI calls to command handlers.
- **Output format**: Comments, inline review comments, PR body updates, check runs, commit statuses, reactions, labels, commits.
- **GitHub interaction, if applicable**: Extensive PyGithub REST + raw GraphQL API calls.
- **Configuration options**: `[github]`, `[github_app]`, `[github_action_config]` in [configuration.toml](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/configuration.toml#L380-L435).
- **Dependencies**: `PyGithub==2.10.0`, `PyJWT==2.15.1`, `cryptography==50.0.0`, `aiohttp` (polling), `mangum` + `boto3` (Lambda).
- **Error handling**: Transient 5xx PR lookup backoff (`_PR_LOOKUP_RETRY_DELAYS = (1, 2, 4)`), rate-limit detection (`_is_github_rate_limit_error`), incomplete PR file abort + PR notice (`publish_incomplete_files_comment`), Check Run cleanup on cancellation (`conclusion="cancelled"`).
- **Tests available**: `tests/unittest/test_github_*.py`, `test_lambda_handoff.py`, `tests/e2e_tests/test_github_app.py`, `tests/health_test/test_github_smoke.py`.
- **Limitations**: GitHub API caps PR commits list at 250 entries (handled by falling back to `get_commit(pr.head.sha)` for head); Push events scan only most recent 300 events for push timestamps.
- **Thyms implementation instructions**: Since Thyms already has a GitHub App integration, reuse Thyms's existing Octokit/GitHub App webhook receiver & BullMQ background worker! Port PR-Agent's security & UX patterns into Thyms: GraphQL batch file loading, incomplete file pagination guard, check runs per command, push-trigger deduplication/debounce in Redis/Postgres, and auto-approval revocation on `synchronize`.
- **Estimated implementation complexity**: **High** (already partially covered by Thyms's existing GitHub App).

---

## 16. GitLab, Bitbucket, Azure DevOps, Gitea, Gerrit, CodeCommit, Local & Plain-Diff Providers

- **Feature name**: Multi-Platform Git Provider Adapters & Webhook Servers
- **Description**: Abstracts PR/MR reading, commenting, inline suggestions, file fetching, labels, and repo settings behind [`GitProvider`](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/git_providers/git_provider.py#L387) across 9 non-GitHub platforms:
  - **GitLab** ([gitlab_provider.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/git_providers/gitlab_provider.py), [gitlab_webhook.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/servers/gitlab_webhook.py), [gitlab_lambda_webhook.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/servers/gitlab_lambda_webhook.py)): OAuth/Private tokens, GraphQL batch blob queries, submodule gitlink diff expansion (`expand_submodule_diffs`), outdated own inline thread cleanup, subgroup settings, MR approvals/revocation, Lambda handoff.
  - **Bitbucket Cloud** ([bitbucket_provider.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/git_providers/bitbucket_provider.py), [bitbucket_app.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/servers/bitbucket_app.py), [atlassian-connect.json](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/servers/atlassian-connect.json)): Connect App JWT lifecycle (`/installed`, `/uninstalled`, `/webhook`), AWS/GCS SecretProvider for per-tenant `shared_secret`, Basic/Bearer auth, line-level comments (`diff` fences).
  - **Bitbucket Server / Data Center** ([bitbucket_server_provider.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/git_providers/bitbucket_server_provider.py), [bitbucket_server_webhook.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/servers/bitbucket_server_webhook.py)): Bearer/basic auth, `supports_markdown_tables()=True` (without `gfm_markdown`), webhook signature validation.
  - **Azure DevOps (Cloud & Server)** ([azuredevops_provider.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/git_providers/azuredevops_provider.py), [azuredevops_server_webhook.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/servers/azuredevops_server_webhook.py)): PAT/Basic Auth/Managed Identity (`azure-identity`), iteration-based diff changes, UTF-16 code-unit offset calculation for inline comments, work items integration, `@<identity>` & HTML `<a data-vss-mention>` parsing, thread auto-close (`wontFix`/`byDesign` dismissal inference).
  - **Gitea** ([gitea_provider.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/git_providers/gitea_provider.py), [gitea_app.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/servers/gitea_app.py)): `giteapy` client + raw diff validation, webhook HMAC verification.
  - **Gerrit** ([gerrit_provider.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/git_providers/gerrit_provider.py), [gerrit_server.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/servers/gerrit_server.py)): Shallow git clone/fetch (`--depth 1`/`2`, `GIT_CONFIG_COUNT` header auth, `gerrit.command_timeout_seconds`), HTTP/SSH review publishing via `requests`/SSH.
  - **AWS CodeCommit** ([codecommit_provider.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/git_providers/codecommit_provider.py), [codecommit_client.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/git_providers/codecommit_client.py)): Boto3 CodeCommit API wrapper, strict 10,240-char comment truncation, PR-level/file-level comment formatting (no CLI webhook server).
  - **Local Git** ([local_git_provider.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/git_providers/local_git_provider.py)): Compares current branch (`HEAD`) vs `<target_branch_name>` using `GitPython` (requires clean working tree!), writes `review.md` / `description.md` / `improve.md`.
  - **Plain-Diff** ([plain_diff_provider.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/git_providers/plain_diff_provider.py)): Reads unified diff from `--stdin` or `--diff-file`, optionally enriches `head_file` from `.git` repo root (skipping symlinks/escapes) + reconstructs `base_file` (`reconstruct_base_file_checked`), outputs Markdown to stdout/`--output` and JSON to `--json-output`.
- **User problem solved**: Lets teams switch Git hosts or run offline local reviews without changing review logic or prompts.
- **CLI command or invocation method**: `--config.git_provider=<id>` (`github`, `gitlab`, `bitbucket`, `bitbucket_server`, `azure`, `codecommit`, `local`, `gerrit`, `gitea`, `plain-diff`), or server target in `docker/Dockerfile`.
- **Source implementation file**: `pr_agent/git_providers/*.py`, `pr_agent/servers/*.py`.
- **Main classes and functions**: `GitProvider`, `_LazyGitProviderRegistry`, `register_git_provider`, `get_git_provider_with_context`, `get_git_provider_for_command`, plus the 9 concrete provider classes above.
- **Required inputs**: Provider-specific URL (`--pr_url` or target branch or diff stdin/file) and credentials in settings/env.
- **Processing logic**: Provider capability negotiation via `provider.is_supported(capability)` and `supports_*()` methods ensures commands degrade cleanly without hardcoding provider names.
- **AI/LLM involvement**: None inside providers (pure VCS/platform adapter layer).
- **Output format**: Native API comments/reviews/statuses, or local files/stdout.
- **GitHub interaction, if applicable**: N/A (sibling providers).
- **Configuration options**: `[gitlab]`, `[gitea]`, `[bitbucket]`, `[bitbucket_app]`, `[local]`, `[gerrit]`, `[bitbucket_server]`, `[azure_devops]`, `[azure_devops_server]`, `config.git_provider`, `config.http_request_timeout`.
- **Dependencies**: Optional extras in `pyproject.toml` (`github`, `gitlab`, `bitbucket`, `azure`, `codecommit`, `gitea`, `all`, `lambda`). Missing extras trigger helpful `ImportError` installation hints via `_LazyGitProviderRegistry`.
- **Error handling**: `GitLabDiffNotReadyError` backs off `(2, 5, 10)s` for async GitLab MR diff generation; Gerrit enforces subprocess timeouts; Plain-Diff strips control characters (`_OUTPUT_CONTROL_CHARS`) and enforces path traversal checks.
- **Tests available**: Dedicated unit tests per provider (`test_gitlab_*.py`, `test_bitbucket_*.py`, `test_azure_devops_*.py`, `test_codecommit_*.py`, `test_gerrit_*.py`, `test_gitea_*.py`, `test_local_git_provider.py`, `test_plain_diff*.py`), plus 4 platform E2E scripts in `tests/e2e_tests/`.
- **Limitations**: CodeCommit has no webhook server; Gerrit requires local `git` + SSH/HTTP access; Local provider refuses dirty working trees; capabilities vary per platform matrix (`supported_platforms.md`).
- **Thyms implementation instructions**: Keep Thyms focused on its existing GitHub App first; model `VcsProviderAdapter` cleanly in TypeScript using PR-Agent's capability-flag pattern (`supportsInlineSuggestions`, `supportsCheckRuns`, `supportsGfmMarkdown`, `maxCommentChars`), and implement a `PlainDiffAdapter` for local CLI/CI testing and fast unit/E2E evaluation without GitHub tokens.
- **Estimated implementation complexity**: **Low** per capability stub; **High** to match all 10 providers.

---

## 17. CLI Commands, Programmatic Entrypoints, Doctor & Output Sinks

- **Feature name**: CLI Runner, Pip API, Preflight `doctor` Checks & Structured File/JSON Output Sinks
- **Description**: Provides the `pr-agent` console CLI (`pr_agent/cli.py`), minimal Python helper (`pr_agent/cli_pip.py`), environment/LLM/output diagnostics (`pr_agent/doctor.py`), `--output` Markdown & `--json-output` structured JSON artifact sinks (`pr_agent/algo/output_sinks.py`, `output_models.py`, `review_json_output.py`), and `--version` reporting.
- **User problem solved**: Gives developers and CI scripts deterministic exit codes, structured machine-readable JSON outputs, offline stdin diff review, and preflight credential diagnostics.
- **CLI command or invocation method**:
  - `pr-agent [--version] [--pr_url URL | --issue_url URL | --stdin | --diff-file PATH] [--output PATH] [--json-output PATH] [--config-branch BRANCH] [--extra_config_url URL] <command> [command args...]`
  - `pr-agent doctor [--ping]`
  - Python: `from pr_agent import cli_pip` or `cli.run_command(pr_url, command)`
- **Source implementation file**: [pr_agent/cli.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/cli.py), [pr_agent/cli_pip.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/cli_pip.py), [pr_agent/doctor.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/doctor.py), [pr_agent/algo/output_sinks.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/output_sinks.py), [pr_agent/algo/output_models.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/output_models.py), [pr_agent/algo/review_json_output.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/review_json_output.py)
- **Main classes and functions**: `set_parser`, `run`, `run_command`, `run_doctor_checks`, `missing_provider_key_env_vars`, `write_command_outputs`, `PRReviewOutput`, `PRDescriptionOutput`, `PRQuestionsOutput`, `PRLabelsOutput`.
- **Required inputs**: `--pr_url`, `--issue_url`, `--stdin`, or `--diff-file` (for normal commands), or none for `doctor` / `--version`.
- **Processing logic**:
  1. `doctor`: inspects active model & provider (`_active_provider`), checks required env/settings keys + common env typos (`PROVIDER_AUTH_CORRECTIONS`, e.g., `OPENAI_API_KEY` vs `OPENAI__KEY`), optionally executes live single non-retried LLM ping (`--ping`), and verifies `--output` / `--json-output` writable destinations. Exits `0` (pass) or `1` (fail).
  2. Normal command: validates `--stdin`/`--diff-file` mutual exclusivity (`--pr_url`/`--issue_url` disallowed with plain-diff), validates `--output`/`--json-output` support against `COMMAND_SPECS`, encodes plain-diff context titles cleanly, configures isolated `_cli_settings_scope`, runs `PRAgent().handle_request`, drains LiteLLM async callbacks (`drain_litellm_callbacks`), writes hosted `--output`/`--json-output` if requested (`write_command_outputs`), and exits `1` on failure or `RequestOutcome.SKIPPED` when JSON output was required.
- **AI/LLM involvement**: `--ping` issues minimal completion test (`probe_completion`); JSON output serializes parsed/validated structured command state without extra LLM calls.
- **Output format**: Console logs, Markdown files (`--output`), versioned Pydantic JSON schemas (`schema_version`, provider identity, usage tokens/cost, run details via `output_models.py`).
- **GitHub interaction, if applicable**: Optional `--pr_url` / `--issue_url` target resolution.
- **Configuration options**: `[push_outputs]` (`configuration.toml:556-563`), `CONFIG.CONFIG_BRANCH`, `CONFIG.EXTRA_CONFIG_URL`.
- **Dependencies**: `argparse`, `pydantic`, `asyncio`.
- **Error handling**: Prints actionable configuration/usage diagnostics before returning exit code `1`; drains background callbacks cleanly on termination; guards against reading non-regular files or overflowing diffs in `--diff-file` / `--stdin`.
- **Tests available**: `tests/unittest/test_cli.py`, `test_doctor.py`, `test_output_models.py`, `test_output_sinks.py`, `test_review_json_output.py`.
- **Limitations**: `cli_pip.py` hardcodes `config.git_provider="github"` and requires manual edits to target other providers. `--json-output` is supported only for `review`, `improve`, `describe`, `ask`, and `generate_labels`.
- **Thyms implementation instructions**: Build a clean TypeScript CLI wrapper (`packages/cli` or `npm run cli`) mirroring `doctor` (pre-flight Postgres/Redis/GitHub App/LLM ping check) and `--diff-file` / `--json-output` for local developer workflows & CI evaluation harnesses.
- **Estimated implementation complexity**: **Low–Medium**.

---

## 18. LLM Provider Abstraction, Model Routing & Cloud Authentication

- **Feature name**: Multi-Provider LiteLLM Engine, Model Routing Rules, Cloud Auth & Retries
- **Description**: Routes requests through `LiteLLMAIHandler` (4,227 lines) across OpenAI, Anthropic, Azure OpenAI/AI, Google Vertex/Gemini, AWS Bedrock (+ Bedrock Mantle), OpenRouter, Databricks, Cloudflare AI Gateway, WatsonX, Ollama, and custom Terra/OpenAI-compatible gateways — with declarative task-based `[model_routing]`, cloud OIDC/WIF/IAM authentication snapshots, fallback model lists, prompt caching, adaptive/extended thinking, and OpenRouter live context resolution.
- **User problem solved**: Eliminates vendor lock-in while solving complex enterprise auth (AWS IMDS/IAM, GCP WIF, Azure Entra OIDC, Bedrock Guardrails) and cost/rate-limit resilience.
- **CLI command or invocation method**: Driven via `CONFIG.MODEL`, `CONFIG.FALLBACK_MODELS`, `CONFIG.MODEL_WEAK`, `[model_routing.*]`, `[bedrock]`, `[openrouter]`, `[litellm]`.
- **Source implementation file**: [pr_agent/algo/ai_handlers/base_ai_handler.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/ai_handlers/base_ai_handler.py), [pr_agent/algo/ai_handlers/litellm_ai_handler.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/ai_handlers/litellm_ai_handler.py), [pr_agent/algo/ai_handlers/cloud_auth.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/ai_handlers/cloud_auth.py), [pr_agent/algo/ai_handlers/litellm_helpers.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/ai_handlers/litellm_helpers.py), [pr_agent/algo/ai_handlers/openrouter_model_info.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/ai_handlers/openrouter_model_info.py), [pr_agent/algo/model_routing.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/model_routing.py), [pr_agent/algo/__init__.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/__init__.py), plus cold paths [openai_ai_handler.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/ai_handlers/openai_ai_handler.py) and [langchain_ai_handler.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/ai_handlers/langchain_ai_handler.py).
- **Main classes and functions**:
  - `BaseAiHandler`, `LiteLLMAIHandler` (`chat_completion`, `_chat_completion_with_retry`, `prepare_model_token_limits`, `get_model_token_limits`, `build_request_messages`, `_configure_claude_adaptive_thinking`, `_configure_claude_extended_thinking`, `_split_system_prompt_for_skills_cache`, `_acompletion`, `probe_completion`)
  - `cloud_auth.py` (Azure OIDC exchange, Vertex WIF/ADC/executable/impersonation guards, Bedrock Mantle SigV4 signer, SDK header snapshot/scrubbing so auth headers never leak into logs)
  - `model_routing.py` (`resolve_routed_model`, condition evaluation across file count, diff lines, languages, extensions)
  - **Cold paths**: `OpenAIHandler` and `LangChainOpenAIHandler` cannot be selected by configuration — only injectable programmatically via `PRAgent(ai_handler=...)`.
- **Required inputs**: Prompt pair (`system`, `user`), `model`, provider keys/cloud credentials.
- **Processing logic**:
  1. `pr_processing.py::retry_with_fallback_models` resolves candidate models `[primary_or_routed, *fallback_models]`, executes `prepare_model_token_limits(model)` (async OpenRouter `/models` lookup if needed), constructs immutable `AttemptTokenBudget`, renders prompt, calls `chat_completion`.
  2. `LiteLLMAIHandler` snapshots request-local provider credentials at init, enforces Bedrock Converse guardrail routing check, adapts GPT-5/GPT-6 parameter quirks (`max_completion_tokens`, dropping unsupported `temperature`), configures Claude extended vs adaptive thinking or Grok `reasoning_effort`, injects Anthropic prompt-cache breakpoints, validates image URLs safely (`_image_url_error`), executes Tenacity `@retry` for transient errors (`_should_retry_same_model`, respecting `Retry-After` up to 30s), streams when model requires streaming (`STREAMING_REQUIRED_MODELS`), and records exact token usage + LiteLLM `completion_cost`.
- **AI/LLM involvement**: Core LLM execution engine.
- **Output format**: `(response_text, finish_reason)` tuple + populated telemetry/cost/token counters in `RunDetails`.
- **GitHub interaction, if applicable**: None directly.
- **Configuration options**: `[config]` (`model`, `fallback_models`, `model_weak`, `ai_timeout`, `num_retries`, `retry_same_model_on_timeout`, `retry_same_model_on_length`, `reasoning_effort`, `enable_claude_extended_thinking`, `enable_claude_adaptive_thinking`, `claude_adaptive_thinking_models_override`, `custom_reasoning_model`, `max_model_tokens`, `custom_model_max_tokens`, `max_output_tokens`, `temperature`, `seed`), `[litellm]`, `[bedrock]`, `[openrouter]`, `[model_routing.*]`, `[openai]`, `[anthropic]`, `[google_ai_studio]`, `[vertexai]`, `[azure]`, `[aws]`.
- **Dependencies**: `litellm==1.110.1`, `openai==2.54.0`, `anthropic==2.6.0`, `tenacity==8.2.3`, `tiktoken==0.14.0`, `boto3`, `google-auth`, `azure-identity`, `langfuse==4.18.0`, `aiohttp`.
- **Error handling**: Two-tier resilience: (1) Same-model Tenacity exponential/Retry-After backoff for HTTP 429/5xx/timeouts; (2) Outer fallback model loop (`FallbackEligibleError`, context overflow, auth failure on one provider -> tries next model in `fallback_models`). Configuration errors (`ValueError`) fail fast without retrying.
- **Tests available**: Extensive suite (`test_litellm_*.py`, `test_cloud_auth*.py`, `test_openrouter*.py`, `test_model_routing*.py`, `test_bedrock*.py`, `test_claude_thinking*.py`).
- **Limitations**: `model_reasoning` config key is deprecated/unused; `OpenAIHandler`/`LangChainOpenAIHandler` lack cost tracking, prompt caching, and cloud auth isolation; relies heavily on LiteLLM's internal router & cost map (`LITELLM_LOCAL_MODEL_COST_MAP=True` recommended).
- **Thyms implementation instructions**: Use Vercel AI SDK (`ai` package) or native `@anthropic-ai/sdk` + `openai` + Google `@google/genai` behind a slim Thyms `LlmRouterService` in Node.js, implementing PR-Agent's **2-tier retry + fallback model queue**, **per-attempt token budget**, and **prompt-caching system prefix splitting** directly in TypeScript (avoiding Python `litellm` bloat unless complex Bedrock/Vertex WIF auth requires a thin Python sidecar).
- **Estimated implementation complexity**: **Very High** (for full 10+ enterprise cloud auth bridges); **Medium** (for OpenAI/Anthropic/Gemini/OpenRouter in TypeScript).

---

## 19. Prompt Templates, Rendering Safety, i18n & YAML Repair

- **Feature name**: Sandboxed Jinja2 Prompts, Protected System Instructions, i18n & Multi-Stage YAML Recovery
- **Description**: Centralizes all command prompts as TOML files registered in `config_loader.py`, renders them through `jinja2.sandbox.SandboxedEnvironment(undefined=StrictUndefined)`, appends host-locked `config.system_instructions`, localizes UI text via `algo/i18n.py`, neutralizes accidental `@mentions` in AI comments (`algo/mentions/`), and parses imperfect LLM YAML responses via a 9-tier heuristic recovery pipeline.
- **User problem solved**: Prevents prompt-template injection bugs, missing variable silent failures, unwanted user email/Slack pings from bot output (`@mention` neutralization), and brittle crashes when LLMs emit malformed YAML indentation or trailing commentary.
- **CLI command or invocation method**: Internal core infrastructure used by all commands.
- **Source implementation file**: `pr_agent/settings/pr_*_prompts*.toml`, `pr_agent/settings/prompt_fragments.toml`, [pr_agent/algo/prompt_fragments.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/prompt_fragments.py), [pr_agent/algo/instruction_context.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/instruction_context.py), [pr_agent/algo/i18n.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/i18n.py), [pr_agent/settings/i18n/en.toml](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/i18n/en.toml), [pr_agent/algo/utils.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/utils.py#L1030-L1610) (`load_yaml`, `try_fix_yaml`), [pr_agent/algo/mentions/neutralize.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/mentions/neutralize.py)
- **Main classes and functions**: `TokenHandler.prompt`, `render_diff_hunk_format`, `render_skills_prefix`, `append_protected_system_instructions`, `t()` (`i18n.py`), `load_yaml` / `try_fix_yaml` (`utils.py`), `neutralize_github_mentions` / `neutralize_gitlab_mentions` (`mentions/neutralize.py`).
- **Required inputs**: Template strings, `vars` dict, raw LLM response string, locale (`config.response_language`).
- **Processing logic**:
  1. **Rendering**: `SandboxedEnvironment(StrictUndefined)` catches typos in prompt vars immediately; appends protected host `system_instructions`; inserts localized phrases via `t(key)`.
  2. **YAML Parsing**: `_load_yaml_initial` safely prefers LibYAML (`CSafeLoader`) when safe (bypasses tabs, deep nesting >256, non-initial BOMs, unseparated block scalar comments), else Python `SafeLoader`. On failure, extracts embedded ```` ```yaml ```` blocks in prose (`_extract_labelled_yaml_block`), then executes `try_fix_yaml` (stripping trailing LLM sign-offs, normalizing control chars & smart quotes, fixing `|2+` block scalar indentation, wrapping multi-line prose, repairing broken colons/quotes, latin-1 repair).
  3. **Mention Neutralization**: CommonMark block/container scanner (`mentions/blocks.py`, `containers.py`, `links/autolinks.py`, `links/brackets.py`) inserts U+200B zero-width space after `@` outside code spans/fences/HTML/autolinks so user handles inside PR summaries don't ping people!
- **AI/LLM involvement**: Formats inputs for LLM and deterministically repairs outputs from LLM.
- **Output format**: Parsed Python `dict`/`list`, neutralized Markdown (`convert_to_markdown_v2`), localized headers/notices.
- **GitHub interaction, if applicable**: Mention neutralization prevents accidental `@user` notifications when posting comments on GitHub/GitLab.
- **Configuration options**: `config.response_language`, `config.system_instructions`, `config.custom_comment_footer`, command-specific `extra_instructions`.
- **Dependencies**: `Jinja2==3.1.6`, `PyYAML==6.0.3`, `html2text==2025.4.15`.
- **Error handling**: `try_fix_yaml` returns `None` (normalized to `{}` unless `preserve_null=True`) cleanly instead of raising; diagnostic logging respects `suppress_diagnostics` / `turn_off_message_logging`.
- **Tests available**: `test_load_yaml*.py`, `test_mentions*.py`, `test_i18n.py`, `test_instruction_context.py`, `test_prompt_fragments.py`, `test_code_fence.py`.
- **Limitations**: YAML parsing heuristics remain necessary only because prompts still ask models for YAML rather than native JSON Schema structured outputs (`response_format`).
- **Thyms implementation instructions**: **Modernize in Thyms!** Instead of YAML prompts + 500-line `try_fix_yaml` heuristics, use **native JSON Schema Structured Outputs (`zod` + OpenAI/Anthropic tool/schema mode)** in TypeScript! Do port PR-Agent's **CommonMark mention neutralization** (`@` -> `@\u200b`) and **Strict template rendering + host-locked system instruction suffix** directly.
- **Estimated implementation complexity**: **Low–Medium** (if modernized to JSON Schema; **High** to port legacy YAML repair).

---

## 20. Token Budgeting, Compression Strategy & Multi-Chunk Execution

- **Feature name**: Per-Attempt Token Budgeting, Language-Sorted Compression & Async Chunk Fan-Out
- **Description**: Dynamically fits PR diffs, files, tickets, and repo context into each candidate model's exact context window (`AttemptTokenBudget`), applies multi-stage progressive compression (`pr_generate_compressed_diff`) prioritizing main languages and changed hunks, and automatically splits giant PRs into parallel/sequential chunks (`ChunkRunner`) with live PR progress comments (`ChunkProgressReporter`).
- **User problem solved**: Enables accurate reviews on huge PRs (100+ files or massive lockfile/generated changes) without silent truncation or `ContextWindowExceededError` failures.
- **CLI command or invocation method**: Automatic across `/review`, `/describe`, `/ask`, `/add_docs`, `/generate_labels`, `/update_changelog`.
- **Source implementation file**: [pr_agent/algo/token_budget.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/token_budget.py), [pr_agent/algo/token_handler.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/token_handler.py), [pr_agent/algo/pr_processing.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/pr_processing.py), [pr_agent/algo/chunk_runner.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/chunk_runner.py), [pr_agent/commands/progress_comment.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/commands/progress_comment.py)
- **Main classes and functions**:
  - `AttemptTokenBudget` (`max_input_tokens`, `fit_optional_text`, `fit_prompt_variable`), `get_max_tokens`, `get_max_input_tokens`, `clip_tokens` (`token_budget.py`)
  - `TokenHandler` (`count_tokens`, `limit_tokens`, `calc_claude_tokens` — `tiktoken` `cl100k_base` + `model_token_count_estimate_factor=0.3` safety factor + `image_input_token_allowance=4096`)
  - `pr_generate_compressed_diff`, `get_pr_diff`, `get_pr_multi_files_diff`, `retry_with_fallback_models` (`pr_processing.py`)
  - `ChunkRunner` / `run_chunks` (`chunk_runner.py`), `ChunkProgressReporter` (`progress_comment.py`)
- **Required inputs**: List of `FilePatchInfo`, candidate model name(s), rendered prompt overhead, `large_pr_handling` / `max_ai_calls` caps.
- **Processing logic**:
  1. `AttemptTokenBudget` computes `max_input_tokens = min(window, max_model_tokens) - output_reserve - image_allowance`, protecting retry-shared state across model fallbacks (never mutating shared `vars` in place).
  2. `sort_files_by_main_languages` ranks files by repo's dominant languages (`get_languages()`).
  3. `pr_generate_compressed_diff` packs files greedily, shifting oversized PRs through degradation tiers: extended diff hunks -> standard hunks -> deleted-only / filename-only summary -> splitting into multiple chunks (`get_pr_multi_files_diff`).
  4. `ChunkRunner` enforces bounded concurrency across chunks, reporting `Chunk X/Y complete` via `ChunkProgressReporter` (`edit_comment`), and merges partial review findings (`review_merge.py`) or chunked file summaries (`pr_description.py`).
- **AI/LLM involvement**: Governs exact token allocation for every LLM call.
- **Output format**: Prompt patch blocks (`## File: 'path'\n@@ ... @@`) with deleted/omitted file summaries (`omitted_files_info`), plus temporary progress comments.
- **GitHub interaction, if applicable**: Edits temporary progress comment (`Waiting...` -> `Chunk 1/3 complete`) and deletes temporary comment upon completion (`remove_initial_comment`).
- **Configuration options**: `[config]` (`max_description_tokens`, `max_commits_tokens`, `max_model_tokens`, `custom_model_max_tokens`, `max_output_tokens`, `model_token_count_estimate_factor`, `image_input_token_allowance`, `max_extra_lines_before_dynamic_context`, `allow_dynamic_context`, `large_pr_handling`), `[pr_reviewer.max_ai_calls]`, `[pr_description.max_ai_calls]`.
- **Dependencies**: `tiktoken==0.14.0`, `asyncio`.
- **Error handling**: If even minimum prompt exceeds candidate model limit, raises `FallbackEligibleError` so `retry_with_fallback_models` immediately tries larger-context fallback models without wasting an HTTP call!
- **Tests available**: `tests/unittest/test_token_budget.py`, `test_pr_processing*.py`, `test_chunk_runner.py`, `test_progress_comment.py`, `test_retry_with_fallback_models.py`.
- **Limitations**: Uses `cl100k_base` heuristic for non-OpenAI tokenizers (compensated via configurable `0.3` margin).
- **Thyms implementation instructions**: Essential core engine for Thyms! Port `AttemptTokenBudget`, language-sorted file prioritization, progressive hunk degradation, and multi-chunk fan-out natively in TypeScript (`packages/context-budgeter`), storing chunk progress in PostgreSQL/WebSocket for live progress in Thyms's React UI + GitHub comment edits.
- **Estimated implementation complexity**: **High**.

---

## 21. Diff Processing, File Filtering & Code Replacement Validation

- **Feature name**: Unified Diff Parsing, Base Reconstruction, Dynamic Context Extension, Filtering & Re-indentation
- **Description**: Normalizes platform diffs and raw patches (`diff_parsing.py`, `git_patch_processing.py`), reconstructs missing base files deterministically (`reconstruct_base_file_checked`), dynamically extends diff hunks upward to enclosing functions/classes (`extend_patch`), filters out lockfiles/generated/ignored files (`file_filter.py`, `language_handler.py`), and validates/re-indents AI code suggestions (`code_replacement.py`).
- **User problem solved**: Raw git diffs often lack enclosing function signatures, include huge binary/lock/generated files that waste tokens, or contain escaped Unicode filenames that break naive parsers.
- **CLI command or invocation method**: Automatic internal pipeline during `get_diff_files()`, `get_pr_diff()`, and inline suggestion publishing.
- **Source implementation file**: [pr_agent/git_providers/diff_parsing.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/git_providers/diff_parsing.py), [pr_agent/algo/git_patch_processing.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/git_patch_processing.py), [pr_agent/algo/file_filter.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/file_filter.py), [pr_agent/algo/language_handler.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/language_handler.py), [pr_agent/algo/code_replacement.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/code_replacement.py), [pr_agent/settings/ignore.toml](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/ignore.toml), [pr_agent/settings/generated_code_ignore.toml](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/generated_code_ignore.toml), [pr_agent/settings/language_extensions.toml](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/language_extensions.toml)
- **Main classes and functions**:
  - `parse_unified_diff`, `reconstruct_base_file_checked`, `to_hunk_only_patch` (`diff_parsing.py`)
  - `extend_patch`, `process_patch_lines`, `extract_hunk_headers`, `split_diff_lines`, `quote_diff_filename` (`git_patch_processing.py`)
  - `filter_ignored`, `filter_ignored_with_status`, `filter_generated_code` (`file_filter.py`)
  - `filter_bad_extensions`, `partition_files_by_language_filter`, `sort_files_by_main_languages`, `build_language_file_matcher`, `AUTO_GENERATED_FILES_EXACT` (`language_handler.py`)
  - `reindent_to_line`, `python_replacement_compiles` (`code_replacement.py`)
- **Required inputs**: Unified diff text + optional base/head file contents + `[ignore]` & `language_extensions` TOMLs.
- **Processing logic**:
  1. `file_filter.py`: Removes files matching `ignore.glob`, `ignore.regex` (under `UserRegexBudget` ReDoS timer), `AUTO_GENERATED_FILES_EXACT` lockfiles, `.min.js`/`.map` suffixes, generated-code headers (`generated_code_ignore.toml`), and `bad_extensions`. Returns `ignore_complete` flag so omitted binary/ignored counts stay honest.
  2. `git_patch_processing.py`: Converts standard diffs with 3 lines of context into extended patches (`allow_dynamic_context=true`, expanding `max_extra_lines_before_dynamic_context=10` upward until finding class/def/function/etc., plus configurable `patch_extra_lines_before`/`after`), skipping configured doc extensions (`patch_extension_skip_types=[".md", ".txt"]`) and formatting line numbers (`__new hunk__` / `__old hunk__`) to stop LLM line hallucinations.
  3. `code_replacement.py`: Infers space-unit step, adjusts continuation alignment for `(`, `[` blocks, shifts indentation to match target file line, and compiles Python AST.
- **AI/LLM involvement**: Zero AI; prepares clean input for LLMs and validates outputs post-LLM.
- **Output format**: Annotated `FilePatchInfo` dataclasses + line-numbered hunk strings.
- **GitHub interaction, if applicable**: Reads base/head blob contents cleanly via `GithubProvider` (including GraphQL batching).
- **Configuration options**: `[ignore]` (`glob`, `regex`), `[bad_extensions]` (`default`, `extra`), `[config]` (`use_extra_bad_extensions`, `patch_extension_skip_types`, `allow_dynamic_context`, `max_extra_lines_before_dynamic_context`, `patch_extra_lines_before`, `patch_extra_lines_after`), `[generated_code]`.
- **Dependencies**: `unidiff==1.0.1`, `regex==2026.11.7`.
- **Error handling**: CRLF-safe hunk parsing (`_normalize_metadata_line_endings`), UTF-16/UTF-8/Latin-1 byte decoding (`decode_if_bytes`), `content_fetch_failed` marker keeps unfetchable files visible as unreviewed warnings instead of dropping silently.
- **Tests available**: `test_diff_parsing.py`, `test_extend_patch.py`, `test_file_filter.py`, `test_language_handler.py`, `test_code_replacement.py`, `test_generated_code_ignore.py`.
- **Limitations**: Dynamic context expansion uses indentation/keyword heuristics rather than a full multi-language AST parser; unidiff skips binary files without diff hunks.
- **Thyms implementation instructions**: Reimplement natively in TypeScript inside `packages/diff-engine` (replacing `unidiff` with a pure-TS unified diff parser + Tree-sitter enclosing-scope lookup for superior dynamic context!). Port `ignore.toml` + `language_extensions.toml` directly as JSON/TS constants.
- **Estimated implementation complexity**: **Medium–High**.

---

## 22. Comment Identity, Stateful Deduplication & Telemetry

- **Feature name**: Hidden Comment State Markers, Inline Deduplication, Structured Run Telemetry & Logging
- **Description**: Manages PR-Agent's stateless persistence model via HTML comment identity tags (`comment_identity.py`), incremental commit anchors, persistent finding state & human dismissal matching (`review_finding_state.py`), inline comment deduplication across reruns (`inline_comment_dedup.py`), unchanged-diff skip markers (`unchanged_diff.py`), OpenTelemetry tracing/metrics + multiprocess Prometheus `/metrics` (`pr_agent/telemetry/`), and Loguru structured logging (`pr_agent/log/`).
- **User problem solved**: Lets PR-Agent remain stateful across PR commits (knowing what findings were dismissed, avoiding spammy duplicate comments, and editing existing summary comments in place) without requiring a relational database, while exposing full production observability.
- **CLI command or invocation method**: Automatic across all PR comments and servers; Prometheus metrics exposed at `GET /metrics` when `OTEL.IS_ENABLED=true` & `OTEL.EXPORTER_TYPE="prometheus"`.
- **Source implementation file**: [pr_agent/algo/comment_identity.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/comment_identity.py), [pr_agent/algo/review_finding_state.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/review_finding_state.py), [pr_agent/algo/inline_comment_dedup.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/inline_comment_dedup.py), [pr_agent/algo/unchanged_diff.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/unchanged_diff.py), [pr_agent/algo/run_details.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/run_details.py), [pr_agent/algo/run_output.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/run_output.py), `pr_agent/telemetry/*.py`, [pr_agent/log/__init__.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/log/__init__.py)
- **Main classes and functions**:
  - `PRReviewCommentIdentity`, `PRApprovalIdentity`, `comment_matches_identity`, `find_previous_review_comment` (`comment_identity.py`)
  - `merge_persistent_review_findings`, `split_review_state_marker`, `FindingStateEntry` (`review_finding_state.py`)
  - `TelemetryConfig`, `get_tracer`, `get_meter`, `PrometheusMetricExporter`, `attach_metrics_endpoint`, `ensure_prometheus_multiproc_dir`, `flush_telemetry` (`telemetry/`)
  - `setup_logger`, `LoggingFormat`, `_redact_botocore` (`log/__init__.py`)
- **Required inputs**: Existing PR comments/review threads, OpenTelemetry `[otel]` settings, log level/format.
- **Processing logic**:
  1. Serializes finding state (`active`/`resolved`/`dismissed` IDs, line hashes, commit SHAs) inside invisible HTML comments appended inside `persistent_comment`.
  2. Before publishing inline comments, scans existing threads (`inline_comment_dedup.py`) by `(file, line_range, normalized_header_or_body)` to suppress duplicates.
  3. Telemetry: creates process-local `TracerProvider`/`MeterProvider` (never mutates host app global OTel!), exports OTLP (HTTP or optional gRPC), Console, or multiprocess-safe Prometheus (`CollectorRegistry` + Gunicorn `when_ready` `0o700` dir verification), and flushes spans before serverless/Lambda exits (`flush_telemetry`).
  4. Logging: Loguru `CONSOLE` or `JSON` sink + optional `ANALYTICS_FOLDER` analytics log + redaction filter stripping botocore credential leaks.
- **AI/LLM involvement**: Telemetry records token counts (`pr_agent.tokens`), AI call counts (`pr_agent.ai_calls`), and command executions (`pr_agent.commands`).
- **Output format**: Invisible HTML markers inside Markdown comments, JSON/console logs, Prometheus exposition text, OTLP protobuf/HTTP spans & metrics, `RunDetails` footer in PR comments.
- **GitHub interaction, if applicable**: Reads & edits own PR issue/review comments (`is_comment_authored_by_pr_agent`), resolves/tracks review thread dismissals (`_iter_review_threads`).
- **Configuration options**: `[otel]` (`is_enabled`, `exporter_type`, `otlp_endpoint`, `otlp_headers`, `otlp_timeout`, `otlp_protocol`, `service_name`, `environment`, `prometheus_multiproc_dir`), `pr_reviewer.persistent_comment`, `pr_reviewer.persistent_finding_state`, `config.verbosity_level`, `config.log_level`.
- **Dependencies**: `opentelemetry-api`, `opentelemetry-sdk`, `opentelemetry-exporter-otlp-proto-http` (optional `otel-grpc`), `prometheus-client==0.26.0`, `loguru==0.8.0`.
- **Error handling**: Missing OTel packages warn cleanly and degrade to `NoOpTracer`/`NoOpMeter`; Prometheus rejects symlinks or wrong-UID state dirs (`RuntimeError`); `flush_telemetry` swallows errors inside `finally` blocks so telemetry never masks command verdicts.
- **Tests available**: `tests/unittest/test_telemetry*.py`, `test_prometheus*.py`, `test_comment_identity.py`, `test_review_finding_state.py`, `test_inline_comment_dedup.py`, `test_unchanged_diff.py`, `test_log*.py`.
- **Limitations**: Storing JSON state inside hidden HTML PR comments is constrained by provider comment size caps (65 KB GitHub, 31 KB Bitbucket Cloud, 10 KB CodeCommit) and can be tampered with by repo write users.
- **Thyms implementation instructions**: **Major upgrade opportunity in Thyms!** Thyms has **PostgreSQL**, so store findings, dismissal states, commit SHAs, inline deduplication hashes, and run costs directly in normalized PostgreSQL tables (`review_runs`, `review_findings`, `finding_events`), keeping lightweight HTML markers in GitHub comments only as cross-references for deep links back to the Thyms React dashboard!
- **Estimated implementation complexity**: **Medium** (simpler in Thyms thanks to PostgreSQL).

---

## 23. Security Guardrails, SSRF/ReDoS Controls, Identity & Secret Providers

- **Feature name**: Enterprise Security Hardening, Auth Verification, SSRF/ReDoS Protection & Cloud Secrets
- **Description**: Multi-layered defense-in-depth suite isolating untrusted PR inputs, comment arguments, external URLs, regexes, webhook payloads, cloud credentials, and tenant eligibility:
  - Config isolation (`config_security.py`, `custom_merge_loader.py`)
  - SSRF redirect validator (`url_safety.py`: HTTPS/HTTP check, private/loopback/link-local IP rejection per hop via DNS resolution)
  - ReDoS-safe user regexes (`user_regex.py`: length/complexity cap + wall-clock `UserRegexBudget` execution via `regex` module timeout)
  - Credential redaction (`redact_credentials` in `git_provider.py`, `_redact_credential_assignment`)
  - Body size cap (`RequestBodyLimitMiddleware`: 5 MiB default JSON/webhook streaming cap -> HTTP 413)
  - Webhook verification: HMAC-SHA256 (GitHub/Gitea/Bitbucket Server), GitLab token / secret lookup, Atlassian Connect JWT (`bitbucket_app.py`), HTTP Basic (`azuredevops_server_webhook.py`, `gerrit_server.py`)
  - `SecretProvider` (`aws_secrets_manager_provider.py`, `google_cloud_storage_secret_provider.py`, fork-safe PID cache under Gunicorn)
  - `IdentityProvider` (`DefaultIdentityProvider` -> extensible hook returning `Eligibility.ELIGIBLE` / `TRIAL` / `NOT_ELIGIBLE`)
- **User problem solved**: Protects self-hosted multi-tenant deployments from prompt/config injection, SSRF probing internal cloud metadata (`169.254.169.254`), catastrophic regex DoS (`ignore.regex`), webhook spoofing, and OOM payloads.
- **CLI command or invocation method**: Automatically enforced across CLI and all HTTP webhook/MOSAICO servers.
- **Source implementation file**: [pr_agent/config_security.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/config_security.py), [pr_agent/custom_merge_loader.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/custom_merge_loader.py), [pr_agent/algo/url_safety.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/url_safety.py), [pr_agent/algo/user_regex.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/user_regex.py), [pr_agent/servers/request_body_limit.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/servers/request_body_limit.py), `pr_agent/identity_providers/*.py`, `pr_agent/secret_providers/*.py`
- **Main classes and functions**: `url_is_safe`, `with_safe_redirects`, `compile_user_regex`, `UserRegexBudget`, `RequestBodyLimitMiddleware`, `SecretProvider`, `AWSSecretsManagerProvider`, `GoogleCloudStorageSecretProvider`, `IdentityProvider`, `DefaultIdentityProvider`.
- **Required inputs**: External URLs, user patterns, webhook HTTP headers/bodies, optional `[aws_secrets_manager]` / `[google_cloud_storage]` / `config.identity_provider`.
- **Processing logic**: Every untrusted boundary validates before acting: request body size before `request.json()`, HMAC signature before background queue/Lambda handoff, `enforce_request_policy` & `user_regex` time budget before fetching full diffs, `url_safety` on every HTTP redirect hop before image or public `.diff` downloads, `config_security` during `.pr_agent.toml` & CLI arg parsing.
- **AI/LLM involvement**: Protects LLM inputs (`redact_credentials` cleans artifacts/context; protected `system_instructions` cannot be overwritten by PR repo settings or comment flags).
- **Output format**: HTTP 401/403/413 rejections, sanitized error logs, security warnings.
- **GitHub interaction, if applicable**: Webhook HMAC validation (`X-Hub-Signature-256`), comment actor authorization checks (`set_command_actor` on sibling repos).
- **Configuration options**: `config.max_webhook_request_body_bytes`, `config.secret_provider`, `config.identity_provider`, `config.restricted_mode`, `[aws_secrets_manager]`, `[google_cloud_storage]`.
- **Dependencies**: `regex`, `aiohttp`, `boto3`, `google-cloud-storage`, `PyJWT`, `cryptography`, stdlib `ipaddress`/`hmac`/`secrets`.
- **Error handling**: Fail-closed everywhere on security checks (unconfigured webhook secret = 403, redirect to private IP = blocked, malformed TOML = rejected, invalid OIDC = error).
- **Tests available**: `test_url_safety.py`, `test_user_regex.py`, `test_request_body_limit.py`, `test_config_security*.py`, `test_secret_providers.py`, `test_webhook_auth*.py`.
- **Limitations**: `DefaultIdentityProvider` is a stub returning `Eligibility.ELIGIBLE` (SaaS billing/entitlement hooks were external in commercial Qodo Merge); `extra_config_url` uses `urllib.request.urlopen` (only host-controlled trusted URLs, whereas public `.diff`/image fetches go through `url_safety`).
- **Thyms implementation instructions**: Port `url_safety` (SSRF IP-check per redirect), `user_regex` limits/re2 (`re2` npm package or safe timeout), 5 MiB request body middleware, and host-vs-repo config allowlists natively into Thyms's Express/Fastify API and worker. Implement Thyms multi-tenant billing/org quota checks directly in PostgreSQL (`IdentityProvider` equivalent).
- **Estimated implementation complexity**: **Medium**.

---

## 24. MOSAICO A2A 1.0 Agent Server

- **Feature name**: MOSAICO Agent-to-Agent (A2A 1.0) Solution Agent Server
- **Description**: Standalone Starlette + `a2a-sdk` 1.0 server exposing PR-Agent (`review`, `improve`, `describe`, `ask`) as an A2A-compliant network agent (`/.well-known/agent-card.json`, JSON-RPC `/`, `GET /health`), supporting Bearer token principal auth, bounded per-owner in-memory task storage with multi-turn follow-up context recovery, natural-language intent/negation routing, SSRF-safe public `.diff` fetching, raw supplied diff parsing (`DiffInputProvider`), and Langfuse W3C Trace Context span linking.
- **User problem solved**: Lets orchestrator meta-agents invoke PR-Agent remotely over standard A2A 1.0 JSON-RPC with pasted git diffs or public PR URLs and receive structured Markdown artifacts cleanly without needing repo tokens or webhook setup.
- **CLI command or invocation method**: `python pr_agent/mosaico/server.py` (port `9000` default, or Docker target `mosaico_agent`).
- **Source implementation file**: `pr_agent/mosaico/*.py` ([server.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/mosaico/server.py), [auth.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/mosaico/auth.py), [card.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/mosaico/card.py), [dispatch.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/mosaico/dispatch.py), [diff_provider.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/mosaico/diff_provider.py), [executor.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/mosaico/executor.py), [env_bridge.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/mosaico/env_bridge.py), [observability.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/mosaico/observability.py), [provider_registration.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/mosaico/provider_registration.py), [task_store.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/mosaico/task_store.py)), `docker/mosaico/`
- **Main classes and functions**: `PRAgentExecutor`, `MosaicoTaskStore`, `MosaicoAuthenticationBackend`, `MosaicoRequestHandler`, `DiffInputProvider` (`mosaico_diff`), `parse_unified_diff`, `route_and_run_result`, `apply_mosaico_env`, `health_check`, `build_agent_card`, `langfuse_span`.
- **Required inputs**: A2A JSON-RPC `message/send` containing PR URL or unified diff (fenced or raw) + optional Bearer token, `API_KEY`/`API_BASE`/`MODEL_NAME` (mapped via `env_bridge.py`).
- **Processing logic**:
  1. `MosaicoAuthenticationBackend` validates Bearer tokens (`@json` map or dict, constant-time compare, `/.well-known/agent-card.json` remains public GET/HEAD).
  2. `PRAgentExecutor` isolates `starlette_context` settings deepcopy, recovers multi-turn context (`_history_for_context`) across tasks under same `(owner, context_id)`, links Langfuse W3C trace span (`observability.py`).
  3. `dispatch.py::route_and_run_result`: scans up to 64 KB (`ROUTING_SCAN_MAX_CHARS`), detects negated verbs (`"do not review"`) and questions (`_reads_as_question` outside patch bodies), routes to (a) public `.diff` HTTPS fetch with 4 MB cap & SSRF guard, (b) supplied diff parsed via `DiffInputProvider`, or (c) context-missing guidance.
  4. Runs `PRAgent.handle_request` with `--config.publish_output=false` and captures Markdown `data.artifact` / `data.answer` into A2A `TaskArtifactUpdateEvent` before calling `complete()` or `failed()`.
- **AI/LLM involvement**: Delegates to `review`, `describe`, `ask`; `/health` runs a direct single `probe_completion`.
- **Output format**: A2A 1.0 Task artifacts (`text/markdown`), `/health` JSON (`{"is_healthy": ..., "status": ...}`), AgentCard JSON.
- **GitHub interaction, if applicable**: Public unauthenticated `.diff` HTTP download only (`pr_url + ".diff"`), no writeback or GitHub token usage.
- **Configuration options**: `[mosaico]` in [configuration.toml](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/configuration.toml) + env vars `API_BASE`, `API_KEY`, `MODEL_NAME`, `MODEL_MAX_TOKENS`, `LANGFUSE_HOST`, `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY`, `HOST`, `PORT`, `AGENT_CARD_HOST`, `AGENT_CARD_PORT`.
- **Dependencies**: Optional extra `mosaico` (`a2a-sdk==1.3.0`, `langfuse==4.18.0`, `aiohttp`).
- **Error handling**: Enforces A2A SDK ordering rule (always emit `TaskArtifactUpdateEvent` before `failed()`/`complete()`), owner-scoped `CancelTask` authorization, never raises out of `route_and_run_result`.
- **Tests available**: Covered in `tests/unittest/test_mosaico*.py`.
- **Limitations**: Non-streaming only (`capabilities.streaming=False`); private PR URLs fail unless diff is pasted; in-memory `MosaicoTaskStore` does not survive restarts.
- **Thyms implementation instructions**: Skip in MVP unless Thyms needs to act as an A2A 1.0 external agent endpoint; if needed later, implement an A2A HTTP wrapper in Thyms Node.js API backed by PostgreSQL task persistence rather than Python in-memory storage.
- **Estimated implementation complexity**: **Medium–High** (only if A2A protocol exposure is desired).

---

## 25. Testing Utilities, Packaging Guards & Documentation Tooling

- **Feature name**: Pytest Unit/E2E/Smoke/Packaging Suites & Doc/Config Sync Generators
- **Description**: Comprehensive verification ecosystem spanning 457 unit test files (`tests/unittest/`), 6 live provider E2E tests (`tests/e2e_tests/`), deterministic GitHub smoke test (`tests/health_test/test_github_smoke.py` using `StubDescribeHandler`), manual health test (`tests/health_test/main.py`), wheel/sdist `_help_docs` packaging verification (`tests/packaging/test_help_docs_package.py`), generated config docs parity checker (`scripts/generate_config_reference.py`), and built-HTML documentation link + anchor verifier (`scripts/check_docs_urls.py`).
- **User problem solved**: Prevents documentation drift, broken hardcoded help links in bot comments, leaked unreachable/cold code, missing packaged assets, and regressions across 10 Git providers without spending LLM tokens on every commit.
- **CLI command or invocation method**:
  - `PYTHONPATH=. uv run pytest tests/unittest`
  - `uv run pytest -q tests/packaging/test_help_docs_package.py`
  - `python scripts/generate_config_reference.py [output_path]`
  - `python scripts/check_docs_urls.py [--build-dir docs/build]`
  - `uv run ruff check --fix <files>` / `uvx pre-commit run --files <files>`
- **Source implementation file**: `tests/unittest/*` (457 files), `tests/e2e_tests/*` (6 files), `tests/health_test/{main.py,test_github_smoke.py}`, `tests/packaging/test_help_docs_package.py`, [scripts/generate_config_reference.py](file:///c:/Users/Rishi/Documents/pr-agent/scripts/generate_config_reference.py), [scripts/check_docs_urls.py](file:///c:/Users/Rishi/Documents/pr-agent/scripts/check_docs_urls.py), `.github/workflows/*.yaml`
- **Main classes and functions**: `StubDescribeHandler`, `test_github_describe_smoke`, `collect_referenced_urls`, `generate_config_reference.py` (`SECTION_DOCS`, active key counter tested by `test_config_reference.py`).
- **Required inputs**: Repo root `PYTHONPATH=.`; `GITHUB.USER_TOKEN` for live smoke test; provider tokens & `LLM` keys for E2E tests; Node 22 Docusaurus build (`docs/build`) for `check_docs_urls.py`.
- **Processing logic**:
  - `test_config_reference.py`: parses `configuration.toml`, verifies every active key is generated verbatim into `docs/docs/usage-guide/configuration_reference.md`, and checks hard-coded active key count & `SECTION_DOCS` link targets.
  - `test_unreachable_code.py`, `test_docs_nav_parity.py`, `test_docs_help_corpus.py`, `test_command_descriptions.py`, `test_ci_docs_only_docker.py`: enforce CI docs/code invariants automatically even on docs-only PRs.
  - `build-and-test.yaml`: tests Docker `test` & `github_app` images plus native Python 3.12/3.13/3.14 matrix and dedicated hardening job for `scripts/review_context/test_hardening.py`.
- **AI/LLM involvement**: Stubbed deterministically in unit tests and `test_github_smoke.py`; live LLM calls in `health_test/main.py` and `e2e_tests/`.
- **Output format**: Pytest results, `coverage.xml` -> Codecov, generated Markdown reference, Ruff lint diagnostics.
- **GitHub interaction, if applicable**: Smoke test reads public PR `#2940`; E2E tests open live branches & PRs on test repos and poll 5 minutes for live bot comments.
- **Configuration options**: `[tool.pytest.ini_options]` (`asyncio_mode = "auto"`, `testpaths = ["tests/unittest"]`), `[tool.ruff]` in [pyproject.toml](file:///c:/Users/Rishi/Documents/pr-agent/pyproject.toml#L156-L209).
- **Dependencies**: `pytest==9.2.0`, `pytest-asyncio`, `pytest-cov`, `ruff==0.17.5`.
- **Error handling**: Missing optional binaries (`jq`/`bash` in minimal Docker) skip shell workflow cases explicitly with reason; stale assertions flagged in `main.py` (`improve` header).
- **Tests available**: Self-testing meta-tests included in `tests/unittest/`.
- **Limitations**: `tests/health_test/main.py` asserts `## PR Code Suggestions` for `/improve`, which became an alias of `/review` after v0.50.0.
- **Thyms implementation instructions**: Adopt PR-Agent's **StubAIHandler smoke test** pattern (`tests/health_test/test_github_smoke.py`), **config-schema docs generator**, and **plain-diff fixture testing** in Thyms's Vitest/Jest workspace so full GitHub PR pipelines test end-to-end with zero LLM spend.
- **Estimated implementation complexity**: **Low–Medium**.

---

## Deprecated, Disabled, Experimental & Cold-Path Summary

Auditing the source code rather than relying solely on the README revealed several paths that are deprecated, disabled, unused, or unreachable via configuration:

| Item | State | Exact Evidence in Code | Notes |
| --- | --- | --- | --- |
| `/improve`, `/improve_code` | **Deprecated alias** | [pr_agent/agent/command_registry.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/agent/command_registry.py#L67-L75), [pr_agent/agent/pr_agent.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/agent/pr_agent.py#L525-L527) | Legacy `PRCodeSuggestions` class removed; `/improve` invokes `PRReviewer` and prepends `t("improve.alias_notice")` announcing removal next version. `tests/health_test/main.py:52` still checks legacy header. |
| `/help_docs` (`PRHelpDocs`) | **Temporarily Disabled** | [pr_agent/agent/command_registry.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/agent/command_registry.py#L86-L88), [README.md](file:///c:/Users/Rishi/Documents/pr-agent/README.md#L166) | Code exists in [pr_help_docs.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/commands/pr_help_docs.py), but commented out of `COMMAND_SPECS` pending security fix for `#2445` (cloning untrusted repos). `[pr_help_docs]` still sits in `configuration.toml`. |
| `config.model_reasoning` | **Unused / Deprecated** | [pr_agent/settings/configuration.toml](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/configuration.toml#L11) | Commented out with `# unused: it served /improve's self-reflection, and /improve now runs /review`. `get_model("model_reasoning")` still exists in `utils.py:84` as legacy helper. |
| `pr_code_suggestions.commitable_code_suggestions` | **Deprecated typo** | [pr_agent/algo/suggestion_checks.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/suggestion_checks.py#L14-L46), [configuration.toml](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/settings/configuration.toml#L317) | Single-`t` spelling emits deprecation warning; canonical `committable_code_suggestions` preferred until v1.0. |
| `artifacts.target_tools` | **Deprecated key** | [pr_agent/algo/artifacts.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/artifacts.py), [scripts/review_context/README.md](file:///c:/Users/Rishi/Documents/pr-agent/scripts/review_context/README.md#L40-L41) | Replaced by `artifacts.target_commands`; old key still supported for backward compatibility. |
| `OpenAIHandler` & `LangChainOpenAIHandler` | **Cold Paths** | [openai_ai_handler.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/ai_handlers/openai_ai_handler.py#L72-L75), [langchain_ai_handler.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/algo/ai_handlers/langchain_ai_handler.py#L157-L160) | Never selected by settings (`LiteLLMAIHandler` is universal); reachable only via explicit dependency injection `PRAgent(ai_handler=...)`. |
| `DefaultIdentityProvider` | **Minimal Stub** | [default_identity_provider.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/identity_providers/default_identity_provider.py) | Always returns `Eligibility.ELIGIBLE`; entitlement backend lives outside OSS repo. |
| `scripts/review_context/graph_bundle_ts.py` & `scripts/structural_reach_producer.py` | **Experimental / Starting Point** | [scripts/review_context/README.md](file:///c:/Users/Rishi/Documents/pr-agent/scripts/review_context/README.md#L3-L9), [scripts/structural_reach_producer.py](file:///c:/Users/Rishi/Documents/pr-agent/scripts/structural_reach_producer.py#L3) | Explicitly documented as *"A starting point, not a finished tool"*; scored on Python, smoke-tested on Go/TypeScript. Not installed as runtime `pr-agent` deps. |
| `pr_similar_issue` | **Legacy / GitHub-Only** | [pr_similar_issue.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/commands/pr_similar_issue.py), [github_provider.py](file:///c:/Users/Rishi/Documents/pr-agent/pr_agent/git_providers/github_provider.py#L301) | Uses legacy `text-embedding-ada-002` + direct `openai` client; works only on GitHub; disabled in repo's own workflow. |

---

## Feature Implementation Tracker for Thyms-Code

> **Status Legend**: `NOT STARTED` | `STUDIED` | `READY TO IMPLEMENT` | `IMPLEMENTED` | `VERIFIED`
> Nothing is marked `IMPLEMENTED` in Thyms-Code per audit rules. Target modules follow Thyms-Code's workspace structure (Node.js API, Background Worker, Shared/Core TS packages, PostgreSQL, React + Vite UI, GitHub App).

| ID | Feature | Source files | Thyms target module | Implementation steps | Dependencies | Status |
| --- | --- | --- | --- | --- | --- | --- |
| F-01 | Unified PR Review (`/review`) | `pr_agent/commands/pr_reviewer.py`, `algo/review_merge.py`, `algo/review_finding_state.py`, `settings/pr_reviewer_prompts.toml` | `packages/review-engine`, `apps/worker` | 1. Port review JSON Schema (`zod`) replacing YAML.<br>2. Build diff/context assembler & prompt builder.<br>3. Persist findings & state transitions in PostgreSQL.<br>4. Post GitHub review + summary comment & sync React UI. | GitHub App, LLM Adapter, Diff Engine, Token Budgeter, PostgreSQL | READY TO IMPLEMENT |
| F-02 | PR Description (`/describe`) | `pr_agent/commands/pr_description.py`, `settings/pr_description*_prompts.toml` | `packages/review-engine`, `apps/worker` | 1. Define `PrDescriptionSchema` (`zod`).<br>2. Implement chunked file summarization for oversized PRs.<br>3. Add Mermaid syntax sanitizer & HTML marker preservation.<br>4. Update PR body / labels via Octokit. | GitHub App, LLM Adapter, Diff Engine, Token Budgeter | READY TO IMPLEMENT |
| F-03 | PR Q&A (`/ask`) | `pr_agent/commands/pr_questions.py`, `settings/pr_questions_prompts.toml` | `apps/api`, `apps/worker`, `apps/web` | 1. Handle `/ask` webhook & dashboard chat input.<br>2. Add SSRF-safe image URL check for multimodal queries.<br>3. Store Q&A threads in Postgres & reply to PR comment. | GitHub App, LLM Adapter, SSRF Guard, PostgreSQL | READY TO IMPLEMENT |
| F-04 | Line-Level Q&A (`/ask_line`) | `pr_agent/commands/pr_line_questions.py`, `servers/github_common.py` | `apps/api`, `apps/worker` | 1. Extract diff hunk + review thread history on `pull_request_review_comment`.<br>2. Query LLM with thread transcript.<br>3. Post threaded reply & resolve GraphQL thread when `[THREAD_RESOLVED]`. | GitHub App (REST + GraphQL), LLM Adapter, Diff Engine | READY TO IMPLEMENT |
| F-05 | Committable Code Suggestions (`[pr_code_suggestions]`) | `pr_agent/algo/code_replacement.py`, `algo/suggestion_checks.py` | `packages/diff-engine`, `packages/review-engine` | 1. Port hunk line finder + fuzzy matcher.<br>2. Port tab/space re-indentation matcher.<br>3. Add syntax pre-check (TS/JS/Python AST) before emitting ` ```suggestion `.<br>4. Deduplicate inline comments against DB/existing threads. | Diff Engine, Syntax Validator, PostgreSQL | READY TO IMPLEMENT |
| F-06 | Deterministic Risk & Structural Reach | `pr_agent/algo/deterministic_risk.py`, `algo/structural_reach.py`, `algo/merge_verdict.py`, `scripts/structural_reach_producer.py` | `packages/security-audit`, `apps/worker`, `apps/web` | 1. Implement path/glob risk rules (lockfiles, CI, migrations, secrets).<br>2. Add Tree-sitter/TS import graph blast-radius analyzer.<br>3. Compute `MergeVerdict` + Commit Status.<br>4. Render risk dashboard in React UI. | `web-tree-sitter` / TS Compiler API, PostgreSQL, GitHub App | READY TO IMPLEMENT |
| F-07 | Auto-Approval & Race-Safe Revocation | `pr_agent/algo/auto_approval.py`, `git_providers/github_provider.py` | `apps/worker`, `apps/api` | 1. Gate on host policy + effort cap + CI pass + non-stale head + human author.<br>2. Submit `APPROVE` review and verify head SHA didn't move.<br>3. Auto-dismiss bot approval on `synchronize` webhook before re-review. | GitHub App, F-06 (`MergeVerdict`), PostgreSQL | STUDIED |
| F-08 | Interactive `/help` & Usage Guides | `pr_agent/commands/pr_help_message.py`, `servers/help.py` | `apps/worker`, `apps/web` | 1. Build command reference Markdown table with interactive checkboxes.<br>2. Handle `issue_comment.edited` checkbox ticks cleanly.<br>3. Add React UI /docs Q&A view if needed (skip disabled `/help_docs`). | GitHub App | READY TO IMPLEMENT |
| F-09 | Docstring Generator (`/add_docs`) | `pr_agent/commands/pr_add_docs.py`, `settings/pr_add_docs.toml` | `packages/review-engine`, `apps/worker` | 1. Map extensions & ignore doc/config files.<br>2. Identify undocumented changed symbols via AST/hunks.<br>3. Publish committable docstring suggestions inline. | LLM Adapter, Diff Engine, GitHub App | STUDIED |
| F-10 | Changelog Updater (`/update_changelog`) | `pr_agent/commands/pr_update_changelog.py`, `algo/code_fence.py` | `apps/worker` | 1. Fetch `CHANGELOG.md` + blob SHA at PR head.<br>2. Generate Markdown bullet entry & strip wrapper fences.<br>3. Commit via Contents API with optimistic SHA check (`[skip ci]`) or post comment. | GitHub App, LLM Adapter | STUDIED |
| F-11 | Label Generator (`/generate_labels`) | `pr_agent/commands/pr_generate_labels.py`, `settings/custom_labels.toml` | `apps/worker`, `apps/web` | 1. Fetch repo labels & Postgres custom rules.<br>2. Constrain LLM JSON schema enum to allowed labels.<br>3. Apply labels cleanly while keeping human labels. | GitHub App, LLM Adapter | READY TO IMPLEMENT |
| F-12 | Similar Issues Search (`/similar_issue`) | `pr_agent/commands/pr_similar_issue.py` | `packages/vector-search`, `apps/worker`, `apps/web` | 1. Enable `pgvector` extension in PostgreSQL.<br>2. Embed issues on `issues` webhook with modern embedding model.<br>3. Query cosine similarity via SQL and comment top matches. | PostgreSQL (`pgvector`), Embeddings API, GitHub App | STUDIED |
| F-13 | Ticket & Issue Context Sync | `pr_agent/commands/ticket_pr_compliance_check.py` | `packages/ticket-sync`, `apps/worker`, `apps/web` | 1. Extract issue/Jira/Linear refs from PR title/body/branch.<br>2. Enforce tenant/repo allowlist checks before fetching.<br>3. Token-cap and persist linked tickets in Postgres for `/review` compliance. | GitHub App, Jira/Linear OAuth/API, PostgreSQL | STUDIED |
| F-14 | Agent Skills & Trusted Repo Context | `pr_agent/algo/skills_loader.py`, `algo/repo_context.py`, `algo/artifacts.py`, `scripts/review_context/graph_bundle_ts.py` | `packages/context-engine`, `apps/worker` | 1. Load `AGENTS.md` / `SKILL.md` strictly from default branch.<br>2. Enforce line/glob limits & credential redaction.<br>3. Optionally isolate Tree-sitter context builder in sandboxed worker. | GitHub App, Regex Redactor, Postgres Cache | READY TO IMPLEMENT |
| F-15 | Layered Config & Security Boundaries | `pr_agent/config_loader.py`, `config_security.py`, `custom_merge_loader.py`, `git_providers/utils.py`, `commands/pr_config.py` | `packages/config`, `apps/api`, `apps/web` | 1. Define strict Zod config schema separating Host-only vs Repo vs Monorepo-dir keys.<br>2. Parse repo `.thyms.toml`/`.pr_agent.toml` safely (size/depth caps).<br>3. Expose GUI config editor in React + Postgres persistence. | Zod, PostgreSQL, React UI | READY TO IMPLEMENT |
| F-16 | Request Policy Filter (`ignore/include`) | `pr_agent/agent/request_policy.py`, `algo/user_regex.py` | `packages/policy`, `apps/api` | 1. Compile org/repo regexes with ReDoS safety limits (`re2`/timeout).<br>2. Evaluate draft/bot/title/branch/label exclusions before worker enqueue.<br>3. Log `SKIPPED` audit events in Postgres. | `re2` / safe regex, PostgreSQL | READY TO IMPLEMENT |
| F-17 | GitHub App Check Runs, Reactions & Push Slots | `pr_agent/servers/github_app.py`, `github_common.py`, `git_providers/github_provider.py`, `lambda_handoff.py` | `apps/api`, `apps/worker` | 1. Wire BullMQ delivery dedupe & push debounce per PR.<br>2. Emit GitHub Check Run (`in_progress` -> `success`/`failure`/`cancelled`).<br>3. Batch GraphQL file blob reads & guard incomplete PR file lists. | GitHub App (Octokit), Redis/BullMQ, PostgreSQL | READY TO IMPLEMENT |
| F-18 | Plain-Diff / Local CLI & JSON Schema Outputs | `pr_agent/cli.py`, `doctor.py`, `git_providers/plain_diff_provider.py`, `algo/output_models.py`, `output_sinks.py` | `apps/cli`, `packages/diff-engine` | 1. Build TS CLI accepting `--stdin` / `--diff-file` + `--json-output`.<br>2. Implement `doctor` preflight command checking Postgres, Redis, GitHub App & LLM keys.<br>3. Support zero-GitHub E2E testing. | Diff Engine, Shared Zod Schemas | READY TO IMPLEMENT |
| F-19 | Multi-LLM Router & 2-Tier Fallbacks | `pr_agent/algo/ai_handlers/litellm_ai_handler.py`, `model_routing.py`, `cloud_auth.py` | `packages/llm-router`, `apps/worker` | 1. Implement TS provider abstraction (OpenAI, Anthropic, Gemini, OpenRouter, Bedrock/Azure SDKs).<br>2. Add Tenacity-style Retry-After backoff + Fallback model chain.<br>3. Add conditional routing rules & Anthropic prompt cache breakpoints. | `@anthropic-ai/sdk`, `openai`, `@google/genai`, LLM Router | READY TO IMPLEMENT |
| F-20 | Token Budgeter & Chunked Fan-Out | `pr_agent/algo/token_budget.py`, `token_handler.py`, `pr_processing.py`, `chunk_runner.py`, `commands/progress_comment.py` | `packages/context-budgeter`, `apps/worker` | 1. Port immutable `AttemptTokenBudget` per model attempt.<br>2. Port language-priority greedy diff compression.<br>3. Orchestrate bounded async chunks via BullMQ child jobs & update progress in UI/GitHub. | Token Counter (`tiktoken`/`js-tiktoken`), BullMQ, Diff Engine | READY TO IMPLEMENT |
| F-21 | Prompt Safety, Mention Guard & i18n | `pr_agent/algo/prompt_fragments.py`, `instruction_context.py`, `algo/mentions/*`, `algo/i18n.py` | `packages/prompts`, `packages/markdown-utils` | 1. Store strict typed prompt templates + host-locked system instructions.<br>2. Port CommonMark `@mention` zero-width neutralizer.<br>3. Add locale dictionary for localized review summaries. | Markdown/AST Scanner | READY TO IMPLEMENT |
| F-22 | SSRF, ReDoS & Secret Redaction Security Suite | `pr_agent/algo/url_safety.py`, `user_regex.py`, `servers/request_body_limit.py`, `git_provider.py::redact_credentials` | `packages/security-utils`, `apps/api` | 1. Port multi-hop DNS IP check against private/loopback CIDRs.<br>2. Enforce 5 MiB request body limit & HMAC webhook checks.<br>3. Redact token/credential regexes before LLM calls & log writes. | Node `dns/promises` + IP CIDR parser, `re2` | READY TO IMPLEMENT |
| F-23 | OpenTelemetry & Prometheus Metrics | `pr_agent/telemetry/*`, `pr_agent/log/__init__.py` | `packages/observability`, `apps/api`, `apps/worker` | 1. Instrument spans & counters (`commands`, `tokens`, `ai_calls`, latency) with `@opentelemetry/api`.<br>2. Expose `/metrics` for Prometheus scraping.<br>3. Bind structured Pino/Winston JSON logger with secret scrubbing. | OpenTelemetry JS SDK, `prom-client`, Pino | STUDIED |
| F-24 | Multi-Platform Providers (`GitLab`, `Bitbucket`, `ADO`, `Gitea`, `Gerrit`, `CodeCommit`) | `pr_agent/git_providers/*`, `pr_agent/servers/*` | `packages/vcs-adapters` (future) | 1. Define `VcsProvider` interface mirroring `is_supported` capability matrix.<br>2. Keep GitHub App primary; add GitLab/ADO/Bitbucket adapters iteratively when roadmap demands. | Provider REST/SDK clients | NOT STARTED |
| F-25 | MOSAICO A2A 1.0 Network Agent | `pr_agent/mosaico/*` | `apps/a2a-gateway` (optional) | 1. Evaluate need for A2A protocol exposure.<br>2. If needed, wrap `packages/review-engine` in Starlette/TS A2A JSON-RPC server with Postgres task store. | A2A SDK, Diff Engine | NOT STARTED |
| F-26 | Smoke & Regression Harness | `tests/health_test/test_github_smoke.py`, `tests/unittest/*`, `scripts/generate_config_reference.py` | `tests/` (Vitest) | 1. Implement `StubLlmHandler` fixture testing full PR pipeline with 0 API calls.<br>2. Auto-generate config reference docs from Zod schemas in CI.<br>3. Validate outbound doc URLs in CI. | Vitest, Zod | READY TO IMPLEMENT |
