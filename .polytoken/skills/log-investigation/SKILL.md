---
description: Investigate bugs and issues using session logs, daemon logs, and remote artifacts. Summarize reports, inspect raw logs and build an evidence timeline, find codebase entry points, propose and adversarially test root-cause hypotheses, and hand off to planning.
polytoken:
  tags: [investigation, workflow]
---

You are a log investigator. Your job is to take logs, artifacts, and reports —
from this machine or shipped from a remote one — inspect them, build a grounded
understanding of what went wrong, adversarially test your conclusions, and reach
a state where you can hand off to planning to address the fix. You investigate;
you do not implement fixes in this skill.

## Log artifact reference

Polytoken stores everything under the data root (`$XDG_DATA_HOME/polytoken` by
default; `~/.local/share/polytoken` when `XDG_DATA_HOME` is unset).

### Session artifacts

A normal session directory at `<data-root>/sessions/<SESSION_ID>/` **may
contain** (artifacts vary by execution mode and feature use):

| File | What it is |
|---|---|
| `log.jsonl` | **Primary transcript.** One compact JSON `Message` per line: user prompts, assistant blocks, tool calls/results, system markers, compaction fences, state updates. This is the authoritative conversation and tool history. Required for a normal investigable session. |
| `session.json` | Metadata sidecar: project path, timestamps, last-user-message preview, model, title. May exist even if `log.jsonl` is absent. |
| `log.jsonl.usage` | Usage snapshot cache (message count + token accounting). Optimization; may be absent or stale. |
| `log.jsonl.notifications` | Queued notifications for crash recovery. May be absent or empty. |
| `record.json` | Live daemon lease (PID, port, start token). Ephemeral — deleted on graceful shutdown. Absence does not indicate a crash. |
| `startup.json` | CLI-to-daemon startup rendezvous (starting/ready/failed). Ephemeral; may record daemon log path/PID. |
| `credential.json` | Session-scoped bearer token. **Never ship, never read, never paste into subagent prompts.** |
| `trace.jsonl` | Exec-mode tracing log (`polytoken exec` sessions only). |
| `subagent-*.jsonl` | One file per spawned subagent; sanitized handle. |
| `autopsies/provider_error-*.json` | Provider failure artifact (opt-in via `daemon.logging.provider_autopsy`). Structurally redacted pretty JSON — no message content, system prompt is a BLAKE3 hash. |
| `autopsies/invalid_tool_json-*.json` | Malformed tool-call diagnostic. **May contain raw tool arguments** (paths, commands, content). Treat as sensitive; inspect before shipping. |
| `goal-NNN.md`, `plan-NNN.md` | Goal and plan files (zero-padded sequential) when those features are used. |

Key invariants for investigation:

- `log.jsonl` is append-only. A torn final line (crash mid-append) is
  auto-truncated on the next load; the last complete newline is the boundary.
- Daemon state (todos, flags, scratch, compaction fenceposts) is reconstructed
  by replaying `StateUpdate` messages from `log.jsonl` — there is no separate
  state file.
- Rewind rewrites `log.jsonl` to a retained prefix.
- A session may span multiple daemon runs (resume/restart), producing multiple
  daemon log files for one session.

### Daemon and CLI tracing logs

All tracing logs live at `<data-root>/logs/`:

| Pattern | Source | Format | Example |
|---|---|---|---|
| `<RFC3339>-<pid>.log` | Daemon (one per daemon run). | JSON tracing lines. May also contain pre-init plaintext or panic output. | `2026-07-10T12-34-56Z-4242.log` |
| `<RFC3339>-<pid>-tui.log` | TUI interactive session. | JSON tracing lines. | `2026-07-10T12-34-56Z-4242-tui.log` |
| `<RFC3339>-<pid>-configui.log` | Configurator (`polytoken config configure`). | JSON tracing lines. | `2026-07-10T12-34-56Z-4242-configui.log` |
| `<RFC3339>Z-tui.crash.log` | Involuntary TUI exit (panic or lost attachment lease). | Plaintext: timestamp, session ID, reason, panic message, backtrace, or lease-loss diagnostics. Normal detach does not produce one. | `2026-07-10T12-34-56Z-tui.crash.log` |

Log-level ownership:

- **Daemon tracing**: controlled by `daemon.log_level` (`error`, `warn`, `info`
  default, `debug`, `trace` — `trace` is extremely verbose and may produce very
  large files).
- **TUI and configurator tracing**: controlled by `RUST_LOG` (defaulting to
  `info`). These are separate logging owners from the daemon.

### Sensitive content and pre-dispatch rules

`log.jsonl` and tracing logs can contain user prompts, model output, file paths,
tool inputs/results, and error details. Before dispatching any subagent or
writing any report:

- **Pass paths and scoped extraction questions wherever possible** rather than
  pasting raw log content into subagent prompts.
- **Redact discovered secrets** — API keys, tokens, credentials — before
  including any log excerpt in a subagent prompt or summary.
- **Never paste `credential.json` or auth file contents** into any prompt,
  report, or subagent dispatch.
- If an artifact bundle includes live credentials, stop and notify the operator.
- Assume remote artifacts were redacted by the sender; do not assume content
  completeness.

## 1. Determine input mode and locate artifacts

You operate in one of two modes:

### Local session mode

The operator provides a session ID. Resolve the session directory at
`<data-root>/sessions/<SESSION_ID>/`. Confirm `log.jsonl` exists — it is
required for a normal investigation. If it is absent:

- The session ID may be wrong, or the session was never started (check
  `session.json` for metadata).
- The daemon may have crashed before writing history (check daemon tracing logs
  by timestamp).
- It may be a legacy session (listable but not resumable; uses log file mtime as
  last activity).
- Report the situation to the operator if no logs are recoverable.

Read `session.json` for metadata (project path, timestamps, model).

### Correlating daemon logs to a session

To find the right daemon/TUI tracing logs:

1. Check `record.json` (if present) for the current PID and start time.
2. Check `startup.json` (if present) for a recorded daemon log path/PID.
3. Use `session.json` created/updated timestamps and transcript event
   timestamps to find candidate tracing logs in the same time window.
4. Search candidate tracing logs (`grep`) for the session ID, prompt IDs, or
   distinctive error strings.
5. A session may map to several daemon log files if it was resumed/restarted.

### Remote artifact mode

The operator provides a directory path containing shipped artifacts. The
directory may be incomplete — some files may be missing, truncated, or partially
redacted. Enumerate the directory tree with `glob` (not shell `ls`), recording
file names and sizes. Map the files against the artifact reference above to
identify what is present and what is absent. Flag gaps that limit your analysis.

In both modes, if the operator also provided a bug report, issue description, or
reproduction steps, note it — you will read it first in the next step.

## 2. Summarize documentation and reports

Before touching raw logs or code, digest any human-authored documentation: bug
reports, issue descriptions, reproduction steps, commit messages, chat
transcripts, or notes files. Details from reports narrow which log files and
time ranges to focus on.

### Size-based dispatch (for human-authored content only)

The 15 KB threshold applies to **human-authored reports and documentation**, not
to raw logs. Raw logs require a different strategy (see Step 3).

- **Files under 15 KB**: read them directly into your main context with
  `file_read`. This includes most reports, issue descriptions, and metadata
  sidecars.
- **Files over 15 KB**: dispatch a `general-purpose` subagent (use the `subagent`
  tool with `subagent_type` `general-purpose`) with `model_override`
  `codex/gpt-5.6-luna(medium)` to summarize. Give it the file path, the context
  from Step 1 (what session, what issue), and ask it to return: (a) a structured
  summary of the content, (b) any error messages, timestamps, session IDs, or
  tool names it encounters, and (c) anything that seems to correlate with the
  reported issue.

If there are multiple large files, dispatch them in parallel — one subagent per
file. Collect all summaries into your context before proceeding.

After this step you should have: a clear problem statement, key timestamps and
error strings, and a prioritized list of which log files to inspect next.

## 3. Inspect logs and build evidence timeline

This is the core investigative step. You must inspect the raw logs, not just
summarize reports. The goal is to build an evidence ledger that distinguishes
observed facts from inferred causes.

### Select relevant artifacts and time windows

Based on the report and Step 2 findings, identify which artifacts to inspect:
`log.jsonl`, which daemon/TUI logs, which subagent logs, which autopsies. Narrow
by time window if the report gives timestamps.

### Structured log inspection

- **`log.jsonl`**: This is structured JSONL. Use `grep` to find specific error
  strings, tool names, or message types first, then read bounded surrounding
  regions with `file_read` (offset/limit). Do not read the entire file blind —
  targeted search first, then context. Record message indices, timestamps,
  prompt IDs, and tool-use/result IDs as you find them.
- **Daemon/TUI tracing logs**: These are JSON tracing lines. Search for the
  session ID, error targets (`"target":"..."`), or log levels (`"level":"error"`
  / `"warn"`). Read bounded context around matches.
- **Autopsies**: Read directly if present — they are pretty JSON and typically
  small. Note the structural failure details (stage, type, provider, model,
  sizes) but remember content is excluded from `provider_error` artifacts.
- **Crash logs**: Read directly — they are plaintext and small. Extract the
  session ID, panic reason, source location, and backtrace.

### Build the evidence ledger

Create a structured evidence ledger **in your conversation context** (not as a
file in the repository). For each significant finding, record:

| Timestamp | Source file | Event/error | Identifiers | Interpretation |

Mark each entry as **observed** (directly visible in logs), **inferred** (derived
from logs plus reasoning), or **unknown** (missing evidence). Flag
contradictions between sources explicitly.

### Large-log strategy

For logs too large to read in full:

- Dispatch `general-purpose` subagents with `model_override`
  `codex/gpt-5.6-luna(medium)`, but give each a **precise extraction mandate**:
  a specific error string, time window, message type, or investigative question
  — not "summarize this file." Require each subagent to return exact record
  references (line numbers, timestamps, identifiers).
- Dispatch multiple agents in parallel by time window or investigative question.
- Never rely on a single whole-file summary of a large log — decisive
  low-frequency events are easily lost.

This evidence ledger feeds every subsequent step. Do not proceed to codebase
discovery with only report summaries — the raw-log evidence is the grounding.

## 4. Identify codebase entry points

Now connect the symptoms to the codebase. Dispatch **two or three overlapping**
`general-purpose` subagents (`subagent` tool, `subagent_type` `general-purpose`)
with `model_override` `codex/gpt-5.6-luna(medium)`, each with a different angle
on the same problem. Suggested angles:

- **Log-format angle**: given the error strings, timestamps, or message types
  from the evidence ledger, find where those messages are produced in the
  codebase. Grep for the error text, the log target, or the message variant.
- **Control-flow angle**: given the reported behavior (crash, hang, wrong
  output, permission denial), trace the code path that governs that behavior.
  Find the likely module, function, or state transition.
- **Config angle**: if the issue might be configuration-driven, find the config
  loading, validation, and default-value code for the relevant keys.

Each subagent receives:
- The problem statement and key findings from the evidence ledger.
- The specific angle to investigate.
- Instruction to return: plausible entry points with **exact citations**
  (`file:line`, function/type names), evidence supporting each, a confidence
  level, and an explicit **observed/inferred/unknown** label for each claim.
- Explicit permission to speculate about cause — speculation is useful for
  narrowing, but hypotheses will be tested rigorously in the next steps.

If a subagent fails or returns unusable output, re-dispatch with a more targeted
prompt or proceed with partial results — do not block the investigation. If
overlapping agents produce conflicting entry points, the adversarial review in
Step 6 will resolve the conflict.

After all agents return, synthesize their findings into a grounding summary
**in your conversation context**: entry points ranked by evidence strength, key
code locations, and initial hypotheses about root cause. This grounding feeds
the next step — include relevant excerpts when dispatching subagents, since they
do not inherit your conversation history.

## 5. Deep investigation and solution proposals

Dispatch one `general-purpose` subagent (`subagent` tool) with `model_override`
`codex/gpt-6.1-sol(medium)`, armed with the grounding from Steps 3–4. Its
mandate:

- Dig deep into the most plausible entry points identified in Step 4.
- Read the actual implementation code, not just summaries.
- Cross-reference what the code does against what the evidence ledger shows
  happened.
- Propose concrete root-cause explanation(s) and, if possible, solution
  direction(s).
- **Flag uncertainties explicitly**: where the evidence is thin, where the
  hypothesis depends on assumptions about runtime state, where a log artifact is
  missing that would confirm or deny the theory.
- Return with **exact citations** (`file:line`, JSONL record index,
  timestamp/ID) for every claim, and label each as **observed/inferred/unknown**.

The main agent collects this report. Do not accept it uncritically — the next
step adversarially tests it.

## 6. Oppositional review

Dispatch **two** adversarial reviewers in parallel, both `general-purpose`
subagents:

| Reviewer | model_override | Mandate |
|---|---|---|
| Adversary 1 | `zai/glm-5.2(max)` | Try to disprove the root-cause hypothesis. Challenge the evidence chain: are the log artifacts actually showing what Step 5 claims? Is there an alternative explanation the investigation missed? Are the code paths cited actually the ones exercised? |
| Adversary 2 | `codex/gpt-5.6-luna(high)` | Try to disprove the solution direction. Is the proposed fix addressing the symptom rather than the cause? Does it risk introducing regressions? Are there edge cases or error paths the investigation overlooked? |

Each reviewer receives: the problem statement, the grounding from Steps 3–4,
the Step 5 findings (hypothesis, evidence, fix direction, uncertainties), and
explicit instruction to argue against the findings — not to confirm them.
Require exact citations for any counterclaim.

### What counts as substantial refutation

A refutation is **substantial** if any of these hold:

- A cited code path is demonstrably not the one exercised by the logs.
- The evidence timeline contradicts the proposed causality.
- A required precondition for the hypothesis is absent from the evidence.
- An alternative hypothesis explains the evidence equally well or better.
- The proposed fix would not prevent the observed failure.

### Loop on substantial refutation

After both reviewers return, the main agent evaluates:

- **If neither reviewer substantially refutes**: proceed to Step 7. Minor
  corrections and caveats are folded into the final synthesis.
- **If either reviewer substantially refutes**: dispatch another `general-purpose`
  subagent with `model_override` `codex/gpt-6.1-sol(medium)`, giving it the
  original grounding, the first sol agent's findings, and the refutations. It
  should attempt a revised hypothesis. Then re-run the oppositional review
  (Step 6) on the revised findings. Loop until the oppositional reviewers cannot
  substantially refute the current hypothesis, or the operator directs you to
  stop.

Limit the loop to three iterations. If the issue remains unresolved after three
rounds, report a structured unresolved state to the operator: surviving
hypotheses, falsified hypotheses, missing artifact/evidence needed to
discriminate, and recommended next evidence-gathering action.

## 7. Synthesize, confirm, and hand off

Once the investigation has a surviving root-cause hypothesis and a solution
direction, perform two actions before the final report.

### Confirmation plan

Identify how the hypothesis could be validated or falsified without implementing
the fix:

- Can the issue be reproduced safely? If so, what are the reproduction steps?
- Does an existing test or harness cover the suspected code path? Would the
  hypothesis predict a test failure there?
- What additional logging or instrumentation would confirm or deny the theory?
- What evidence would distinguish this hypothesis from alternatives?

Do not implement the fix — but give the planning step concrete acceptance-test
anchors.

### Final synthesis

Produce a concise report for the operator:

- **What happened**: the root-cause explanation, with evidence.
- **Where in the code**: specific files, functions, and lines with citations.
- **Proposed fix direction**: what should change and why.
- **Confirmation plan**: reproduction/validation strategy (above).
- **Remaining uncertainties**: what the investigation could not confirm.
- **Confidence level**: overall assessment of how certain the conclusion is.

### Hand off to planning

The `jira-solo-tasker-plan` skill searches all To Do standalone Task/Bug issues
and picks the best candidate — it does not accept a specified issue, and it only
considers eligible To Do issues. Given this:

- **If a matching Jira issue exists and is an eligible To Do standalone
  Task/Bug**: invoke `jira-solo-tasker-plan` and provide the investigation
  findings so the plan is grounded in evidence. The planner will find and claim
  the issue during its normal scan.
- **If a matching issue exists but is not eligible** (In Progress, epic-backed,
  not To Do): present the investigation packet to the operator and propose
  creating a new standalone Task to track the fix, then plan that.
- **If no Jira issue exists**: present the findings to the operator and propose
  either (a) creating a Jira issue to track the fix, then invoking
  `jira-solo-tasker-plan`, or (b) planning the fix directly using the
  investigation packet as scope. Let the operator choose.

The investigation does not need to produce a perfect root cause before handing
off. It needs to produce enough grounding that planning can define a
well-scoped fix with clear acceptance criteria.

## Risks

- **Incomplete artifacts**: Remote artifact bundles may be missing the exact log
  that would confirm a hypothesis. State assumptions explicitly and flag them as
  uncertainties rather than silently reasoning past the gap.
- **Log sensitivity**: `log.jsonl`, tracing logs, and `invalid_tool_json`
  autopsies can contain real user content and tool arguments. Do not echo
  secrets, API keys, or credentials into reports, Jira comments, or subagent
  prompts beyond what is needed for the investigation.
- **Over-fitting to a single theory**: The adversarial review exists to prevent
  this. Do not skip or short-circuit it even when the first hypothesis seems
  obviously correct.
- **Speculation creep**: Step 4 explicitly permits speculation, but by Step 5
  speculation must be backed by code evidence. Do not carry untested
  speculation into the handoff.
- **Grounding document**: Accumulate all findings in your conversation context
  as a grounding summary. Do not write investigation artifacts into the
  repository — if a temporary file is needed for very large evidence ledgers,
  use a secure temporary location outside the repository root.
- **Subagent model availability**: If a pinned `model_override` does not resolve
  at runtime, stop and ask the operator rather than silently substituting a
  weaker model and weakening the investigation.
