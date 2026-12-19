# Prompt: build "Agentic STLC Triage - RCA" on ServiceNow (HyperExecute + LambdaTest MCP + GitHub)

## Role and goal
Build a scoped ServiceNow application named **"Agentic STLC Triage - RCA"**. When a Playwright run on LambdaTest HyperExecute fails, the app:

1. Gets the job details from that HyperExecute run.
2. Gets the root cause from the LambdaTest MCP server: the AI RCA from `hyperexecute_get_task_errors` (its `aiRca` block), with `hyperexecute_analyze_job` and related tools as supporting evidence.
3. Finds the code the MCP points at in the GitHub repository, when the MCP reports a file, and shows it next to the root cause.
4. Shows the fix the MCP suggests and gets a developer's approval. If the MCP supplied a code patch (`patch_diff`), it then opens a pull request; otherwise it sends the task back to the developer.

Repository: https://github.com/alif-laam-Meem/playwright-hyperexecute-example01 (default branch `main`)

Build every component fresh inside the new app's scope. Create each credential and connection at the stage that first needs it.

## Hard rules
1. **The root cause comes only from the LambdaTest MCP tools.** The app does no diagnosis of its own: no classifiers, regex RCA, log scraping or LLM prompts that diagnose failures. The root cause comes from two places in `hyperexecute_get_task_errors`: the AI RCA in `aiRca.results[]` (`failureSummary`, `analysis`, `rootCauseStackTrace`, `stepsToFix`, `errorTimeline`, `category`, `parentCategory`), and the per-error fields in `errors[]` (`rca`, `remediation`, `patch_diff`, `additional_suggestions`). When a field is empty or absent, store it as empty and show: "MCP returned no root cause / no remediation for this failure."
2. **Every fact shows where it came from.** Each failure record carries `rca_source` = `mcp_ai_rca` (from `aiRca.results[]`) | `mcp_task_errors` (from `errors[]`) | `mcp_analyze_job` | `none`. Store MCP output word for word in `mcp_*` fields, one MCP field per app field: do not join fields or add labels when storing. Labels belong in the view. Keep what ServiceNow adds, such as code snippets or file paths, separate.
3. **The root cause is matched to code exactly.** Match the file name the MCP reports to a repo path by an exact, case-insensitive match on the last path segment. If there is no single match, record it as `not_found`, `ambiguous` or `no_location`, with no snippet. The AI RCA returns no file name or line number, so its failures are `no_location`. Do not take a location from log text, stack traces or the free-text `stepsToFix[].module`.
4. **GitHub writes happen only after a developer approves** on the remediation record. Fixes go to a new branch and a pull request; `main` is never written to directly.
5. **Secrets stay out of app source, update sets, logs and chat.** When a secret is needed, ask me to enter it directly on the instance.
6. Before each app creation, build, install or GitHub write, tell me what you are about to do.

---

## Prerequisites
Set up each prerequisite at the stage shown in its heading. Verify it, report the result, and then continue.

### PR-1 · ServiceNow platform (stage 0)
| # | Requirement |
|---|---|
| 1.1 | Create the scoped app "Agentic STLC Triage - RCA". Ask me to confirm before creating it. Report its scope, referred to below as `<new_scope>`. |
| 1.2 | Name every system property `<new_scope>.*` and mark it private. Scoped apps read global-scope properties only when the property name carries their own scope prefix, and `gs.setProperty` creates properties in global scope. |
| 1.3 | Store tokens in a Connection & Credential alias. If a Bearer header cannot be wired through the alias, use private `<new_scope>.*` properties instead. |
| 1.4 | Create the properties that hold secrets at runtime, or have me fill them in through the form. Keep them out of Fluent source. |
| 1.5 | After any form restructure, list orphaned `sys_ui_element` rows for manual cleanup. Configuration-type builds do not emit delete records. |
| 1.6 | Confirm that the instance can reach `mcp.lambdatest.com`, `auth.lambdatest.com` and `api.github.com` over HTTPS, with one request to each. |

### PR-2 · LambdaTest MCP server (stage 1)
| # | Requirement |
|---|---|
| 2.1 | Endpoint: `https://mcp.lambdatest.com/mcp`, using the Streamable HTTP transport. |
| 2.2 | Write the MCP client as a Script Include, `LambdaTestMcpClient`, using `sn_ws.RESTMessageV2` to send JSON-RPC 2.0 over HTTPS POST. |
| 2.3 | Send these headers: `Content-Type: application/json`, `Accept: application/json, text/event-stream`, `MCP-Protocol-Version: 2025-06-18`, `Authorization: Bearer <token>`. |
| 2.4 | Handshake, in this order:<br>1. `initialize`, then capture the `Mcp-Session-Id` response header.<br>2. `notifications/initialized` (a notification, so it has no `id`).<br>3. `tools/call`, sending `Mcp-Session-Id` on every request. |
| 2.5 | Parse responses as SSE (the `data:` lines). Tool results are markdown prose followed by a fenced ```json block; extract the fenced block. |
| 2.6 | Verify: `initialize` and `tools/list` work without a token and list the `hyperexecute_*` tools. `tools/call` needs the OAuth token from PR-3. |

### PR-3 · LambdaTest OAuth (stage 1)
| # | Requirement |
|---|---|
| 3.1 | Authorization server: `auth.lambdatest.com`. Grants: `authorization_code` and `refresh_token`. Use PKCE with S256. |
| 3.2 | Register a client using dynamic client registration at `/oauth2/register`, as a public client (`token_endpoint_auth_method: none`) with redirect URI `http://localhost:8787/callback`. |
| 3.3 | Give me the authorize URL. Include `resource=https://mcp.lambdatest.com/mcp`, a new PKCE challenge and a new `state`. After I approve, my browser lands on `localhost:8787`, which won't load; I copy the `code` from the address bar and paste it to you. Check that `state` matches, then exchange the code right away, because codes expire within minutes. |
| 3.4 | Store the access token, refresh token, client ID and expiry following PR-1.2 and PR-1.3. |
| 3.5 | Access tokens last 3600 s. On a 401, refresh once and retry, for both `initialize` and `tools/call`. Keep the refreshed token in memory for the retry. |
| 3.6 | Verify: `hyperexecute_list_jobs {status:"failed", limit:5}` returns job rows. |

### PR-4 · HyperExecute and MCP tool behaviour (stages 1–2)
| # | Requirement |
|---|---|
| 4.1 | The `hyperexecute_*` MCP tools are read-only. Start test runs through GitHub Actions `workflow_dispatch` (PR-6). |
| 4.2 | The LambdaTest org is shared. Limit processing to this repo's jobs: by the `job_id` received in the callback, or, for polling, by the `jobLabel` `ServiceNow-Triage-RCA`, which is unique to this repo. `hyperExecute.yaml` sets `jobLabel: ['playwright', 'ServiceNow-Triage-RCA', 'Windows', 'autosplit']`. |
| 4.3 | Page through `hyperexecute_list_jobs` results with `cursor`. |
| 4.4 | AI RCA is enabled for HyperExecute in the LambdaTest account. Decide the RCA state from `aiRca`, not from `errors[]` (which is often empty when an RCA exists). The counts are for the whole job, not per test, so use them for failed stages that have no result of their own:<br>• a result in `aiRca.results[]` for the test: store it (`rca_source = mcp_ai_rca`)<br>• no result yet, and the wait has not ended: show "Waiting for AI RCA" (the AI RCA appears about 2–3 minutes after the job ends, usually after the callback; see PR-4.7)<br>• `rcaFailed > 0`: show "AI RCA failed for this test"<br>• no result when the wait ends: show "No AI RCA for this test" with the word-for-word `analyze_job` output |
| 4.5 | `aiRca.results[]` has one entry per failed test (keyed by `testId`, linked to a stage by `stageId` and `taskId`). A retry gets its own entry with its own wording. It has no `filename`, line number or `patch_diff`; `stepsToFix` is prose. In `errors[]`, `filename` is a bare name with no path, and `rca`, `remediation`, `patch_diff` and `additional_suggestions` may be empty strings. The MCP cuts long text fields to 2,000 characters. Handle all of this under hard rules 1 and 3. |
| 4.6 | AI RCA needs a failed test linked to the scenario. A scenario that fails before a browser session starts (for example a spec that does not compile), or whose session never gets marked `failed`, gets no RCA; the dashboard shows "Test ID Not Found". The fixture `fixtures/lambdatest.fixture.ts` sends `setTestStatus` to each session. Record such failures with `rca_source = mcp_analyze_job` or `none`. |
| 4.7 | **Waiting for the AI RCA.** If, at the first triage, any failed test has no AI RCA result (and no `rcaFailed`), set the job to `ai_rca_wait_state = waiting` with `ai_rca_wait_until` = 3 minutes after that triage. The RCA re-check job then calls `hyperexecute_get_task_errors` for that job ID only, once a minute. After each call, store any new results and stop when the first of these happens:<br>• every failed test has a result: `complete`<br>• the remaining tests are counted in `rcaFailed`: `complete`, those tests marked "AI RCA failed"<br>• `ai_rca_wait_until` has passed: `timed_out`, the remaining tests marked "No AI RCA"<br>Jobs are tracked independently by job ID. The HyperExecute job and the GitHub workflow have already finished by then; nothing else runs while ServiceNow waits. |

### PR-5 · GitHub token (stage 4)
| # | Requirement |
|---|---|
| 5.1 | A fine-grained personal access token, which I create at github.com/settings/personal-access-tokens/new. Resource owner: `alif-laam-Meem`. Repository access: only `playwright-hyperexecute-example01`. Expiry: short. |
| 5.2 | Permissions: Contents RW, Pull requests RW, Actions RW, Workflows RW, Metadata R. Nothing else. |
| 5.3 | I enter the token directly on the instance, in `<new_scope>.github_token` or the credential alias. |
| 5.4 | Verify: `GET /repos/alif-laam-Meem/playwright-hyperexecute-example01` returns 200. Report `permissions` and the rate limit. `alif-laam-Meem` is a personal account, so the token needs no organization approval. |
| 5.5 | Read the repository through the GitHub Trees and Contents APIs. |

### PR-6 · GitHub Actions workflow and repo secrets (stage 6)
| # | Requirement |
|---|---|
| 6.1 | Workflow file: a new `.github/workflows/hyperexecute.yml`. The repo's existing `.github/workflows/playwright.yml` runs the tests with a local browser on `ubuntu-latest` and does not use HyperExecute; leave it unchanged. The new workflow has `workflow_dispatch` with input `sn_run_sys_id`, runs the HyperExecute CLI, reads `jobId=` from the CLI log, and POSTs `{sn_run_sys_id, job_id, status, gh_run_id, gh_run_url, commit, trigger}` to ServiceNow. |
| 6.2 | Callback URL: `https://$SN_INSTANCE.service-now.com/api/<new_scope>/hyperexecute/callback`. |
| 6.3 | The workflow step that runs HyperExecute must:<br>• use `hyperExecute.yaml`, the repo's only HyperExecute config<br>• only check out this repository<br>• pass `LT_USERNAME` and `LT_ACCESS_KEY` to the CLI as `--user` and `--key`<br>• keep the `ServiceNow-Triage-RCA` label in `jobLabel` (PR-4.2)<br>Show me the full diff, commit it on a branch, and merge it through a PR. |
| 6.4 | Repo secrets, which I set: `LT_USERNAME`, `LT_ACCESS_KEY`, `SN_INSTANCE` (the instance name only), and `SN_USER` and `SN_PASSWORD` (the PR-7 integration user). Verify they exist with `GET /actions/secrets`, which returns names only. |
| 6.5 | Pushes and PRs to `main` also trigger the new workflow, so opening a fix PR starts a HyperExecute run. The existing `playwright.yml` also runs on them. |

### PR-7 · Inbound callback (stage 6)
| # | Requirement |
|---|---|
| 7.1 | A dedicated, non-admin integration user that holds only the `<new_scope>.integration` role. I set its password. |
| 7.2 | A Scripted REST API, `POST /hyperexecute/callback`, using basic auth and requiring that role. Run triage asynchronously, so the workflow step gets a response right away. |

### PR-8 · App under test
- There is no app in the repo. The tests run against public sites: `https://playwright.dev/` and `https://www.amazon.com/`. Playwright has no `webServer` and HyperExecute has no tunnel.
- Tests: `tests/*.spec.ts` (`example`, `test-1`, `test-1-pom`, `test-2`, `test-2-pom`), with the page object `pages/amazon-home.page.ts`. The MCP may report either a spec or the page object as `filename`; PR-5 resolves both.
- `fixtures/lambdatest.fixture.ts` replaces `page` with a LambdaTest cloud browser (Chrome latest, Windows 11, with video, console and network logs) when `LT_CLOUD=true`, and reports each test's pass or fail to its session.
- `hyperExecute.yaml` settings: `runson: win`, Node 22, `autosplit`, `concurrency: 5` (up to 5 machines and 5 LambdaTest sessions at once), `testDiscovery` via `node scripts/discover-tests.js`, `retryOnFailure: false`, `env` `CI=true` and `LT_CLOUD=true`. With `CI=true`, `playwright.config.ts` retries each failed test twice with one worker.
- The Amazon tests can be unstable (bot checks, layout changes), so they are a likely source of real failures.

---

## MCP tools, in order
| Step | Tool | Purpose |
|---|---|---|
| Discover | `hyperexecute_list_jobs {status:"failed"}` | Fallback polling, filtered per PR-4.2. |
| Job details | `hyperexecute_get_job {jobId}` | Status, framework, tasks, OS, duration, remark, scenario counts. |
| Stage report | `hyperexecute_analyze_job {jobId}` | Failure report for each failed stage: `logErrorLines`, `logContent`, stage IDs. Root cause only for stages with no AI RCA result and no `errors[]` entry (`rca_source = mcp_analyze_job`). |
| Root cause (AI RCA) | `hyperexecute_get_task_errors {jobId}` | `failedStages[]`: `taskId, stageId, name, status, iteration, errorCount`<br>`aiRca`: counts `failedTests, withRca, withoutRca, inProgress, rcaFailed`, and `results[]`: `testId, stageId, taskId, category, parentCategory, createdAt, failureSummary, analysis[], rootCauseStackTrace, rootCauseFailureStackTrace, stepsToFix[] {issue, module, suggestedFix}, errorTimeline[] {summary, stepName, timestamp, sourceLog, stackTrace}`<br>`errors[]`: `stageId, stageName, taskId, errorType, lang, filename, lineNumber, error, before, after, rca, remediation, patch_diff, additional_suggestions, stacktraceFileLink, id` |
| Evidence links | `hyperexecute_get_task_logs`, `hyperexecute_get_stage_logs`, `hyperexecute_list_stage_tests`, `automation_get_console_logs`, `automation_get_network_logs`, `automation_get_session_video`, `analytics_list_flaky_tests` | Show these as links only, without interpretation. |

## What to build (in `<new_scope>`)
**Tables**
- `stlc_run`: `gh_run_id`, `gh_run_url`, `commit`, `trigger`, `job_id`, `status`, `received_at`
- `stlc_job`: `job_id` (unique), `job_number`, `label`, `status`, `framework`, `duration`, `remark`, scenario totals (total, passed, failed), AI RCA counts (`ai_rca_failed_tests`, `ai_rca_with_rca`, `ai_rca_without_rca`, `ai_rca_in_progress`, `ai_rca_failed`), AI RCA wait (`ai_rca_wait_state`: `waiting`, `complete`, `timed_out`; `ai_rca_wait_until`; `ai_rca_checks`, the number of re-checks made), `raw_json`, `analyzed_at`
- `stlc_failure`:
  - rows, each from exactly one MCP entry:
    - one row per `aiRca.results[]` entry, keyed by `test_id` (`rca_source = mcp_ai_rca`)
    - one row per `errors[]` entry, keyed by `mcp_error_id` (`rca_source = mcp_task_errors`), whether or not its stage has an AI RCA result. Never copy `errors[]` fields into an AI RCA row: an `errors[]` entry has no `testId`, so it cannot be tied to one test.
    - one row for each failed stage that has neither (`rca_source = mcp_analyze_job` or `none`), keyed by `analyze:<stageId>`
    - rows on the same stage are related only by `stage_id`
  - identity and source: `test_id`, `stage_id`, `stage_name`, `task_id`, `iteration`, `rca_source`, `ai_rca_state` (`present`, `in_progress`, `failed`, `none`)
  - word-for-word AI RCA fields (from `aiRca.results[]`): `mcp_ai_category`, `mcp_ai_parent_category`, `mcp_ai_created_at`, `mcp_ai_failure_summary`, `mcp_ai_analysis` (JSON array), `mcp_ai_root_cause_stacktrace`, `mcp_ai_root_cause_failure_stacktrace`, `mcp_ai_steps_to_fix` (JSON array), `mcp_ai_error_timeline` (JSON array), `mcp_ai_raw` (the whole result, unchanged)
  - word-for-word per-error fields (from `errors[]`): `mcp_error_type`, `mcp_lang`, `mcp_filename`, `mcp_line_number`, `mcp_error_text`, `mcp_code_before`, `mcp_code_after`, `mcp_rca`, `mcp_remediation`, `mcp_patch_diff`, `mcp_additional_suggestions`, `mcp_stacktrace_link`, `mcp_error_id`
  - `analyze_job_excerpt`
  - field sizes: text fields at least 4,000 characters; `mcp_ai_raw`, `mcp_ai_error_timeline` and `raw_json` at least 65,000. Nothing is cut on the ServiceNow side.
  - code correlation: `source_path`, `source_match`, `source_snippet`, `source_note`
  - evidence links
- `stlc_remediation`, extending `task`: created only when the job's AI RCA wait is over (`ai_rca_wait_state` = `complete` or `timed_out`), so a developer never gets a task that changes minutes later. Run, job and failure records are created straight away. One per AI RCA row, including each retry of the same test: a stage with several AI RCA results gets several tasks, even when their categories differ (job #88257 gave 6 results for one stage across 3 categories). Each task shows the other AI RCA results on its stage. One per `errors[]` row only when its stage has no AI RCA result or the row has a non-empty `mcp_patch_diff` (otherwise the `errors[]` row is evidence only, so a stage with an AI RCA does not get extra tasks); one per `analyze:` row. Fields: failure reference, `proposed_patch` (taken only from `mcp_patch_diff`; never from `mcp_remediation` or `mcp_ai_steps_to_fix`, which are prose), `approval_state`, `approved_by`, `approved_at`, `branch`, `pr_url`

**Script Includes**
- `LambdaTestMcpClient` (PR-2, PR-3): `connect`, `callTool`, `callToolWithRetry`, `refreshToken`, the SSE parser, and fenced-JSON extraction.
- `GitHubClient` (PR-5):
  - `getTree(ref)`, cached for the transaction
  - `resolvePath(basename)`, exact match only
  - `getLineWindow(path, ref, line, radius)`, returning numbered lines with the target line marked `>>`
  - `dispatchWorkflow`, `createBranch`, `putFile`, `createPullRequest`
- `StlcTriage`:
  - `triageJob(jobId)`: calls `get_job`, then `analyze_job`, then `get_task_errors`; stores the `aiRca` counts on the job, creates one failure per AI RCA result and per failed stage without one, matches each failure to code, then creates remediation records (one per AI RCA row; one per `errors[]` row only when its stage has no AI RCA result or its `mcp_patch_diff` is not empty; one per `analyze:` row). If any failed test has no AI RCA result yet, it starts the AI RCA wait (PR-4.7) and leaves remediation records to the re-check job.
  - `recheckAiRca()`: for each job with `ai_rca_wait_state = waiting`, calls `get_task_errors` once, stores new AI RCA results, applies the stop rules in PR-4.7, and creates the remediation records when the wait is over.
  - `pollFailures(force)`

**Scripted REST API:** `POST /hyperexecute/callback` (PR-7).

**Approval flow**
1. A developer approves or rejects the `stlc_remediation` record.
2. If the developer approves and the MCP supplied a patch (`mcp_patch_diff` is not empty):
   - create branch `fix/stlc-<number>` from `main`
   - commit the change with `putFile`
   - open a PR whose body contains the MCP root cause word for word, the code evidence, and links to the job and session video
3. If the MCP supplied no patch, send the task back to the developer with the root cause (including `stepsToFix`), the code evidence and the evidence links. Nothing is written to GitHub. With the AI RCA output seen so far (no `patch_diff`), this is the normal path.
4. Optional: after the PR merges, call `dispatchWorkflow` to rerun the tests and link the new run to the remediation.

**Scheduled jobs**
- AI RCA re-check: runs `recheckAiRca` every 1 minute. Create it active. It runs as a non-admin user and does nothing when no job is waiting.
- Fallback polling: runs `pollFailures`, in case a callback is lost. Create it inactive.

## Detailed RCA view for each failure
```
--- JOB (hyperexecute_get_job) ---
#<number> · <jobId> · <status> · <framework> · <duration> · remark: "<remark>"
--- ROOT CAUSE (authored by LambdaTest MCP — verbatim) ---
source: <rca_source> · test: <test_id> · AI RCA: <ai_rca_state>
AI RCA (aiRca.results[]):
  category: <mcp_ai_category> / <mcp_ai_parent_category> · created: <mcp_ai_created_at>
  failure summary: <mcp_ai_failure_summary or "MCP returned no root cause">
  analysis: <each mcp_ai_analysis item>
  root cause stack trace: <mcp_ai_root_cause_stacktrace>
  steps to fix: <each mcp_ai_steps_to_fix item as module / issue / suggestedFix, or "MCP returned no remediation">
  error timeline: <each mcp_ai_error_timeline item as timestamp · sourceLog · stepName · summary · stackTrace>
Per-error fields (errors[]) — only on rows with rca_source = mcp_task_errors:
  errorType / lang / filename:lineNumber
  error: <error text>
  rca: <mcp_rca or "MCP returned no root cause">
  remediation: <mcp_remediation or "MCP returned no remediation">
On AI RCA rows instead: other errors on this stage: <count, linking to the errors[] rows with the same stage_id>
  other AI RCA results on this stage: <count, each as test_id · category / parent category, linking to its row and task>
patch_diff: <mcp_patch_diff or "none">
analyze_job report: <stage, passRate, logErrorLines>
--- CODE EVIDENCE (GitHub alif-laam-Meem/playwright-hyperexecute-example01@<commit>) ---
match: <source_match> · path: <source_path>
<numbered snippet, target line marked >>>
--- EVIDENCE LINKS ---
session video · console logs · network logs · HyperExecute job URL
```

## Build order
Report after each stage. Set up each stage's prerequisites at that stage.

| Stage | Prerequisites | Deliverable and proof |
|---|---|---|
| 0 | PR-1 | The app exists and its scope is reported. One request to each of the three hosts succeeds. |
| 1 | PR-2, PR-3, PR-4.1–4.3 | `LambdaTestMcpClient` works: the handshake succeeds, the OAuth client is registered, tokens are stored, and `list_jobs` returns failed jobs. Show that refresh works on `initialize`. |
| 2 | PR-4.4–4.5 | `get_job` and `analyze_job` run on a real failed job from this repo (PR-4.2); show the raw output. Also run `get_task_errors` and report the `aiRca` counts. |
| 3 | — | The tables exist and `get_task_errors` results are stored. Show one `stlc_failure` row with `rca_source = mcp_ai_rca` and its `mcp_ai_*` fields, and the `aiRca` counts on its `stlc_job`. |
| 4 | PR-5 | `GitHubClient` works. Show one `resolved` match on a real spec file and one `not_found`. |
| 5 | — | Remediation records, the AI RCA wait and the detailed RCA view work. Show them on a real failure, including a job that went from `waiting` to `complete` or `timed_out` and the number of re-checks. |
| 6 | PR-6, PR-7 | The integration user, the callback API and the workflow change are in place; I approve the change and it merges through a PR. |
| 7 | — | The approval flow works. Show the no-patch path on a real AI RCA failure: the task goes back to the developer and nothing is written to GitHub. Show the PR path only if the MCP supplies a `patch_diff`; otherwise report that it could not be shown. |
| 8 | — | End to end: dispatch the workflow, see the HyperExecute failure, receive the callback, store the MCP root cause, match it to code, create the task, get my approval, and open the PR if the MCP supplied a patch (otherwise show the task sent back to the developer). Report each step with its record numbers and URLs. |

## Acceptance criteria
- Every root-cause text field traces word for word to one MCP field, and `rca_source` is always set.
- Each AI RCA result is stored on its own failure record, keyed by `test_id`, with `rca_source = mcp_ai_rca`.
- Each `errors[]` entry is stored on its own failure record with `rca_source = mcp_task_errors`; no record mixes fields from two MCP entries.
- A stage with an AI RCA result gets no extra remediation task for its `errors[]` rows unless one carries a `patch_diff`.
- An empty `errors[]` never shows "AI RCA not enabled" when `aiRca` has a result for the test.
- `proposed_patch` comes only from `mcp_patch_diff`.
- When the AI RCA is not ready at the first triage, ServiceNow re-checks that job once a minute for at most 3 minutes, and creates developer tasks only when the wait is over.
- Empty MCP fields stay empty and are labelled as empty.
- Code snippets appear only when `source_match = resolved`.
- GitHub writes happen only after approval, on a new branch, through a PR.
- The pipeline keeps working after the access token expires: refresh works on both `initialize` and `tools/call`.
- The callback and the scheduled jobs run correctly as non-admin users.
- No token values appear in source, update sets, logs or chat.
