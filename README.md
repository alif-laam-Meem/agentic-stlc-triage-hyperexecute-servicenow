# Agentic STLC Triage - RCA: how a failed test run becomes a fix

When a Playwright test run fails on LambdaTest HyperExecute, this ServiceNow app collects the root cause that LambdaTest's AI reports for the failure. It then shows that root cause next to the code, asks a developer to approve the suggested fix, and opens a pull request when LambdaTest supplies a code patch.

**The short version:** GitHub runs the tests. ServiceNow gets the root cause and handles the approval.

```mermaid
flowchart TD
    subgraph START["1 · Start a test run"]
        A1["ServiceNow<br/>dispatches the workflow"]
        A2["Push or PR<br/>to main"]
    end

    subgraph GH["2 · GitHub Actions"]
        B["Workflow runs the<br/>HyperExecute CLI"]
    end

    subgraph HE["3 · LambdaTest HyperExecute"]
        C["Tests run on cloud browsers<br/>label: ServiceNow-Triage-RCA"]
        C2["AI RCA is generated<br/>~2–3 min after the job ends"]
    end

    subgraph SN["4 · ServiceNow"]
        D["Callback received<br/>run recorded"]
        E["Triage the job<br/>through the LambdaTest MCP"]
        W{"AI RCA<br/>ready?"}
        R["Re-check every 1 min<br/>(max 3 min)"]
        F["Developer task<br/>created"]
    end

    subgraph DEV["5 · Developer"]
        G{"Approve?"}
    end

    subgraph OUT["6 · Outcome"]
        H["Fix PR opened<br/>(only if LambdaTest<br/>gave a code patch)"]
        I["Task back to developer<br/>with root cause + evidence"]
        N["PR to main starts<br/>a new test run (step 1)"]
    end

    A1 --> B
    A2 --> B
    B --> C
    C --> C2
    B -- "job result<br/>(job_id, status)" --> D
    D --> E
    C2 -. "AI RCA read<br/>through the MCP" .-> E
    E --> W
    W -- yes --> F
    W -- not yet --> R
    R -- "ready, or 3 min up" --> F
    F --> G
    G -- "yes, patch supplied" --> H
    G -- "no patch, or rejected" --> I
    H -.-> N
    N -. "back to step 1" .-> A2
```

## The flow, step by step

| # | What happens | Where |
|---|---|---|
| 1 | **A test run is started**, in one of three ways (below). | GitHub |
| 2 | The GitHub workflow (`hyperexecute.yml`) runs the HyperExecute CLI. HyperExecute runs the tests and labels the job `ServiceNow-Triage-RCA`. | GitHub → HyperExecute |
| 3 | When the job ends, the workflow sends the result (job ID, status, GitHub run link) to ServiceNow's callback endpoint. | GitHub → ServiceNow |
| 4 | ServiceNow records the run, replies straight away, and starts triage in the background. | ServiceNow |
| 5 | Triage asks the LambdaTest MCP server for the job details, the stage report and the **AI RCA**. It stores the AI RCA word for word and looks for matching code in GitHub. If the AI RCA isn't ready yet, ServiceNow checks that job again **once a minute, for up to 3 minutes**. When the AI RCA arrives, or the 3 minutes are up, it creates a task for a developer. | ServiceNow → LambdaTest MCP |
| 6 | A developer reviews the root cause and approves or rejects. If LambdaTest supplied a code patch, ServiceNow opens a fix PR on a new branch. If not, the task goes back to the developer with the root cause, the suggested steps and the evidence links. | ServiceNow → GitHub |

### Three ways a run starts

1. **ServiceNow starts it.** ServiceNow triggers the GitHub workflow (`workflow_dispatch`), so the result comes back to the ServiceNow record that started it. This is the end-to-end demo.
2. **A push or PR to `main`.** This includes the fix PRs that ServiceNow opens, so a fix starts a new run on its own.
3. **Backup polling.** A scheduled ServiceNow job looks for failed `ServiceNow-Triage-RCA` jobs, in case a callback was lost. It is created switched off.

### Why GitHub starts the runs, not ServiceNow

The LambdaTest MCP tools can only read data: they can't start a HyperExecute run. ServiceNow can't run the HyperExecute CLI either. So GitHub Actions runs the tests, and ServiceNow reads the results.

## Waiting for the AI RCA

LambdaTest generates the AI RCA a few minutes **after** the HyperExecute job ends: about 2 minutes in job #87817 and about 2½ minutes in job #88132. The callback arrives as soon as the job ends, so the first triage usually happens before the RCA exists. ServiceNow handles this by waiting for it.

```
04:38:38  HyperExecute job ends
04:38:45  Callback arrives → ServiceNow records the run and triages straight away
          No AI RCA yet → job marked "waiting" (deadline 04:41:45)
04:39:45  Check 1 → still nothing
04:40:45  Check 2 → still nothing
04:41:00  (LambdaTest generates the AI RCA)
04:41:45  Check 3 → AI RCA found → stored, developer task created, stop
```

- **What ServiceNow checks:** a scheduled job runs every minute. It looks only at jobs that are waiting, and asks LambdaTest for the AI RCA of each one by its job ID. It doesn't scan all HyperExecute jobs.
- **When it stops:** for each job, at the first of these:
  - Every failed test has an AI RCA. It's stored and the developer task is created.
  - LambdaTest reports that the RCA failed. The test is marked "AI RCA failed".
  - 3 minutes have passed. The test is marked "No AI RCA", with the stage report as evidence.
- **What runs in the meantime:** nothing else. The HyperExecute job and the GitHub workflow have already finished; the checks are short calls of a few seconds each.
- **When the developer sees it:** the run appears in ServiceNow immediately. The developer task is created only when the wait is over, so it never changes a few minutes after it appears.
- **Several runs at once:** each job is tracked by its own job ID, so runs are checked independently.

**Risk:** the AI RCA has taken up to about 2½ minutes after the job ended, and the 3 minutes start a few seconds later, at the callback. That's enough for the jobs seen so far, but a slower RCA would arrive after the wait ends and the task would say "No AI RCA". If that happens often, make the wait longer.

**Still to verify:** start one failing run and check the AI RCA immediately and then every minute, to see what LambdaTest reports before it is ready.

## Where to find the details

- [docs/build-prompt.md](docs/build-prompt.md): the full build specification (rules, tables, stages, acceptance criteria)
- Repository under test: https://github.com/alif-laam-Meem/playwright-hyperexecute-example01
