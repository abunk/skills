# Goal

Set up a "director" workflow for Claude Code in the repository of the current working directory. A director main agent takes the user's requests in the terminal, turns each request into one work package (WP), and has subagents carry it out request by request. Each request is stored verbatim, checked by a gate script and implemented and reviewed in fresh rounds. Nothing is merged without the user.

Success is checkable:
- Every file listed under "Files to create" exists on a branch `director-setup`, with `main` unchanged.
- `bash -n` exits 0 for every script, and `shellcheck` exits 0 for every script if `shellcheck` is installed.
- `.claude/settings.json` is valid JSON (`python3 -m json.tool` or `jq .`, exit 0).
- `bash scripts/director/gate-selftest.sh` exits 0. Its output shows that every gate check fires on its own violation and that a clean case passes.
- `grep -rnE '<(REPO|WT_ROOT|TEST_CMD)>'` over the created files finds nothing (exit 1).

You (the setup agent) inspect, plan, write the files and verify. You do not build product features.

Scope: only the director files listed below, plus one short section in `CLAUDE.md` that points to them. Do not touch existing product code, tests, CI or planning files. Anything you notice outside this scope goes as a line into your report, not into a file.

## Steps

1. **Inspect** (read-only). Find the repo root (`git rev-parse --show-toplevel`), the default branch, the existing `CLAUDE.md`, `.claude/` (agents, skills, settings), the test command (package.json, Makefile, pyproject, etc.) and the lockfile names. Read every file you rely on completely and prove it with `wc -l`.
2. **Ask** the user with AskUserQuestion, one question per topic, each with a recommendation:
   - Worktree root for the WP worktrees. Recommendation: a sibling folder `../worktrees/<repo-name>`, outside the repo.
   - Protected paths that no request may change, for example planning documents. Recommendation: none beyond the director files.
   - The test command, if it is not clear from step 1.
   - Merging into an existing `.claude/settings.json` or `CLAUDE.md`, if they exist.
3. **Plan, then STOP.** Present the list of files with their purpose and estimated lines, the values from step 2 and every conflict with existing files. Write nothing until the user approves.
4. **Create** a branch `director-setup` from the default branch and write the files below. Do not commit unless the user says so.
5. **Verify.** Run the checks from the Goal yourself. Run `gate-selftest.sh` only in temporary repos under the system temp folder, never in this repo. Show the commands with exit codes. Check `git diff --stat main` to confirm that nothing outside the listed files changed.
6. **Report** in the format below.

## Files to create

Agent and skill files have YAML front matter (`name`, `description`, `model`, `tools` where listed). Everything is written in English. Placeholders: `<REPO>` is the absolute repo root, `<WT_ROOT>` is the worktree root from step 2, `<TEST_CMD>` is the test command.

**Shared storage model** (put it in the director's file; the other files refer to it):
- The main checkout `<REPO>` stays on `main`. It holds `.claude/`, `scripts/director/` and `docs/noticed.md` (side findings, append only).
- Each WP has a worktree `<WT_ROOT>/wpN` on branch `wpN`, created from `main` with `git worktree add`.
- Run documents live under `runs/` in the WP worktree:
  - `inbox/`: request drafts.
  - `requests/`: executed requests.
  - `R-NNN/`: `author-n.md`, `check-n.md`, `status.md`, `round-N/` with `build.md`, `gate.md`, `review.md`, and `round-0/setup-test.md`.
  - `director/`: `requests-log.md`, `state.md`, `reconcile-wpN.md`.
- Request IDs `R-NNN` count up across all WPs.
- Director scripts are always called from `<REPO>/scripts/director/`, never from the copies in a worktree, so that a request cannot weaken its own gate.

1. `.claude/agents/director.md` (model opus, all tools). The main agent of every session. Content:
   - **Intake.** Every user message goes verbatim into `runs/director/requests-log.md`, with time and one sentence on its intent. A new request from the user starts a WP. The director investigates (delegating read-only stock-taking to `Explore`, sonnet) and then plans.
   - **Plan, then STOP.** Present the request sequence with task type and model, and the WP's acceptance criteria with target values and an exact counting command. One request builds that counter, and the counter must report FAIL on a known negative case. Also present a pre-mortem (three likely failures, each with evidence and countermeasure) and the open decisions, asked one at a time with AskUserQuestion. Start nothing before approval.
   - **Set up** the WP worktree, `requests-log.md` and `state.md`. `state.md` ends with a section `## Handover` (WP, running request, last step, next step, open questions), which the director keeps current after every request and before any pause.
   - **Per request**, each subagent fresh:
     1. `request-author` writes the draft.
     2. `request-checker` checks it, with the verbatim user statements the request goes back to. At most 2 fix rounds.
     3. If the author estimates more than 300 lines, halt and present a cut.
     4. `bash <REPO>/scripts/director/new-request.sh wpN R-NNN` executes the request.
     5. The skill `run-request` runs it.
     6. The request counts as done only with `STATUS: READY` in line 1 of `runs/R-NNN/status.md` and gate exit 0 on `git -C <worktree> rev-parse HEAD`. Take the SHA from git, never from agent reports.
     7. Write one line to `state.md`: request, start commit, checked commit, rounds, result.
   - **Disruptions.** Note a signature and its cause, evidenced from raw output. A restart is allowed only after the cause is fixed, at most twice per signature, then halt.
   - **Completion.**
     1. Run `<TEST_CMD>` with a clean `git status --porcelain`.
     2. If the WP needs a real run against an external or paid system, give the user the complete commands to run in their own terminal. The director never starts it.
     3. Run the counter on the artifacts and prove that the worktree is unchanged before and after.
     4. Trace one requirement through the raw artifacts.
     5. Have a fresh `reconciler` reconcile.
     6. Re-run the last gate yourself and check `diff main...wpN` for scope creep and weakened checks.
     7. Report.
   - **Limits.**
     - The director writes only under `runs/`, appends corrections to requests (never edits them), commits run documents and appends to `docs/noticed.md`. It writes no product code, tests or scripts.
     - One WP per session. Halt if the WP needs more than twice the number of planned requests.
   - **Halts.** An open product decision, `STATUS: BLOCKED` without a resolvable cause, the second restart of a signature, a reached limit, the end of the WP, 95 % of the usage limit.
   - **Report to the user** in German, starting with 🚀, at most 30 lines:
     1. Result in one sentence.
     2. Table Request | Result | Gate | Rounds | Checked commit | Deviations.
     3. Acceptance table Criterion | Target | Actual | Evidence, plus one line for the negative control.
     4. The reconciler's open or partial entries.
     5. Halts, assumptions, and what was not checked.
   - **Models table:**

     | Task type | Agent | Model |
     |---|---|---|
     | Take stock | `Explore` | sonnet |
     | Write request | `request-author` | opus |
     | Check request | `request-checker` | opus |
     | Implement | `implementer` | opus |
     | Review per round | `reviewer` | sonnet |
     | Reconcile | `reconciler` | opus |

2. `.claude/agents/request-author.md` (opus; Read, Grep, Glob, Bash, Write). Writes exactly one file, `runs/inbox/R-NNN-<slug>.md`, plus its protocol `runs/R-NNN/author-n.md`.
   - It reads the log, `state.md`, `CLAUDE.md`, the two newest requests as a template and the code it touches, proving complete reading with `wc -l`.
   - Structure of the request:
     1. `# Goal`: one demonstrable result, what is out, and success as commands with exit codes.
     2. `## Requirements`: a fenced block `allowed-paths` (one glob per line; `runs/` and `docs/noticed.md` need no entry), then requirements `A-01…`, each checkable by a command.
     3. `## Scope`: estimated changed lines per file, at most 300 in total.
     4. `## Decisions`: user decisions and `Author assumptions (autonomous)`, each with a reason and a smallest check.
     5. `# Return Format`.
     6. `# Warnings`.
     7. `# Context Dump`: verified starting state, every number with its command, and a paragraph `Lessons`.
   - On a revision, it fixes the findings marked `resolvable: yes`.
   - It never changes `.claude/`, `scripts/director/` or protected paths unless the director commissions exactly that.

3. `.claude/agents/request-checker.md` (opus; Read, Grep, Glob, Bash, Write). Writes only `runs/R-NNN/check-n.md`, whose line 1 is `VERDICT: PASS` or `VERDICT: CHANGES`.
   - It never reads the author's protocol.
   - It checks the draft against the intent of the verbatim user statements, the code (re-measuring every path and number), the `allowed-paths` (complete and minimal), the scope (at most 300 lines and plausible) and the structure.
   - It writes one entry per finding: location, target, actual, `resolvable: yes/no`.
   - It invents no findings.

4. `.claude/agents/implementer.md` (opus; Read, Grep, Glob, Bash, Edit, Write). One round N of one request, started fresh per round.
   - It reads the request with all appended corrections, proving it with `wc -l`, and re-reads it after any context compaction.
   - From round 2 it fixes only the findings from the previous round's `gate.md` and `review.md`.
   - It writes only paths in `allowed-paths`, its `build.md` and `docs/noticed.md`.
   - It runs the gate and `<TEST_CMD>`.
   - `build.md`: line 1 `STATUS: READY|BLOCKED`, then summary, commands with exit codes and, from round 2, the findings marked fixed or not fixed.
   - It commits `R-NNN round N`. It does not push.
   - A user decision means `STATUS: BLOCKED` plus a note in `docs/noticed.md`.

5. `.claude/agents/reviewer.md` (sonnet; Read, Grep, Glob, Bash, Write). Writes only `round-N/review.md`.
   - Line 1 is `VERDICT: PASS|CHANGES`, followed by `COMMIT: <sha>`.
   - Then a table ID | fulfilled / not fulfilled / not evidenced | evidence, and findings `F-N.M [A-xx] file:line`.
   - It checks against the files and the request's commands, not against `build.md`.
   - From round 2 it first checks the previous findings, and with a diff against the previous commit that only those locations changed.
   - It writes no style findings. It does not commit.

6. `.claude/agents/reconciler.md` (opus; Read, Grep, Glob, Bash, Write).
   - Inputs, and only these: `requests-log.md`, the WP's requests and `git log main..wpN` with its diffs.
   - It writes `runs/director/reconcile-wpN.md`: line 1 `RECONCILE: COMPLETE|GAPS`, then a table Source | Entry | fulfilled / partial / open | Evidence.
   - Without evidence an entry is `open`, with the smallest proving step.

7. `.claude/skills/run-request/SKILL.md`. The orchestrator for one executed request.
   - **Round 0:**
     1. Call `implementer` and `reviewer` once without a request. Each must name its protocol folder; if not, halt because the session needs a restart.
     2. Check that the request has an `allowed-paths` block.
     3. `gate-selftest.sh` exits 0, with its output in `setup-test.md`.
   - **Rounds 1 to 3:**
     1. The implementer runs.
     2. `gate.sh wpN R-NNN --round N` runs. Exit 2 means BLOCKED.
     3. Only on gate PASS, the reviewer runs.
     4. Commit the round protocols.
     5. If both pass, go to completion.
   - **Completion:** after round 3 without both passing, `STATUS: BLOCKED`. Otherwise `status.md` gets line 1 `STATUS: READY`, the checked commit and the number of rounds, committed as `R-NNN ready`.
   - The final report to the director is in English.

8. `scripts/director/new-request.sh wpN R-NNN`. Exit 0 means OK, 1 means refused, 2 means technical error (via `set -euo pipefail` and an ERR trap).
   - Preconditions: the worktree `${WORKTREE_ROOT:-<WT_ROOT>}/wpN` exists, is on branch `wpN` and has no uncommitted tracked changes. There is exactly one `runs/inbox/R-NNN-*.md` and no `runs/requests/R-NNN-*.md`.
   - It moves the draft to `runs/requests/` and commits exactly that file as `Add request R-NNN`.
   - It prints the SHA-256 of the file and the commit.

9. `scripts/director/gate.sh wpN R-NNN [--round N]`. Exit 0 means PASS, 1 means findings, 2 means technical error.
   - Output: one line per finding, `[Gx] location: message`, then `GATE: PASS|FAIL (n findings)`.
   - Base: the single commit `Add request R-NNN` in the history of HEAD. If there is not exactly one, exit 2.
   - Paths `runs/`, `docs/noticed.md` and lockfiles are not counted by G2 and G6.
   - `GATE_ROOT` and `RUNS_DIR` overrides exist for the self-test only.
   - `--round N` writes `runs/R-NNN/round-N/gate.md` (GATE, COMMIT, findings, EXIT) and refuses to overwrite it.
   - Checks:
     - G1: the content of the request's first commit is a byte prefix of the current file, so corrections may only be appended.
     - G2: every changed, deleted or new file since the base matches an `allowed-paths` glob.
     - G3: relative Markdown links outside `runs/` resolve.
     - G4: `CLAUDE.md` has at most 200 lines.
     - G5: `.claude/` and `scripts/director/` are unchanged since the latest commit `R-NNN setup`, if one exists.
     - G6: at most 300 changed lines since the base (added plus deleted; untracked files counted in full).
     - G7: no change to the protected paths listed in `<REPO>/scripts/director/protected-paths.txt`. This file is read from the main checkout, never from the worktree.

10. `scripts/director/protected-paths.txt`: the pathspecs from step 2, one per line. It may be empty.

11. `scripts/director/gate-selftest.sh [wpN R-NNN]`.
    - For each of G1 to G7 it builds a temporary git repo with a request and exactly one violation, then asserts gate exit 1 and a matching `[Gx]` line.
    - A clean case must give exit 0.
    - It cleans up its temp folders and exits non-zero if any assertion fails.

12. `.claude/settings.json`:
    - `"agent": "director"`.
    - `permissions.additionalDirectories: ["<WT_ROOT>"]`.
    - `deny` for `git push`, `git merge`, `git rebase` and `git remote add`, each in the forms `Bash(git X)`, `Bash(git X *)`, `Bash(git -C * X)` and `Bash(git -C * X *)`.
    - A `SessionStart` hook (matcher `startup|resume|clear|compact`). It prints a one-line director resumption notice and then the `## Handover` section of every `<WT_ROOT>/wp*/runs/director/state.md`, ending with `true`.

13. `docs/noticed.md`: a heading plus one line explaining that side findings are appended here.

14. `CLAUDE.md`: a section of at most 10 lines that names the director, the storage model and that the user merges `wpN` into `main`.

# Return Format

Report to the user in German, at most 30 lines, starting with 🚀:
1. Result in one sentence.
2. Table File | Lines | Check | Result.
3. The verification commands with exit codes. For the self-test, one line per check G1 to G7.
4. Separately: assumptions, conflicts with existing files, and what was not checked.

Stop after step 3 for approval, and again before any commit.

# Warnings

- Work only on branch `director-setup`, never on `main`. Do not push, merge, rebase or add a remote. The user merges.
- Do not overwrite existing `.claude/settings.json`, agents, skills or `CLAUDE.md`. Merge them and show the diff before writing.
- Run the self-test only in temporary repos. Never create worktrees or branches `wpN` during setup.
- The deny rules act on command text only and are not a security boundary. That the director writes no product code is a prompt-only rule. Name both as limits in the report.
- Agents never start real runs against external or paid systems. The user starts them in their own terminal.
- No shell variables across commands. Use absolute paths or `git -C`. Multi-step flows belong in a script.
- Minimal, surgical edits. No refactoring, renaming, reformatting or "while we're at it" changes.
- Never make a check, test or gate pass by weakening or skipping it. Fix the cause.
- If something cannot be proven, say so and name the smallest step that would prove it.
- Do not commit unless the user asks.
- Do not invent findings. Mark statements as Finding (evidence), Assumption or Opinion.
- For every proposal, name its cost and one simpler alternative.
- Ask open questions one at a time with AskUserQuestion, each with a recommendation.

# Context Dump

- Why: green gates alone have proven nothing before. Code passed thousands of tests, yet in the first real run no requirement reached its target. That is why a WP counts as done only with a real run and a counter that provably reports FAIL on a negative case.
- Lessons that shaped the rules:
  - Authors timed out at 670 to 855 changed lines, so a request is capped at 300 lines.
  - Checks looped for three rounds because `allowed-paths` entries and line numbers were missing.
  - A request was read only to line 350 of 546, so complete reading is proven with `wc -l`.
  - Acceptance failed on ANSI colors and on agent environment variables.
  - A command chain lost a variable and ran in the main checkout.
- Pattern: the user talks only to the director. Request log and intent live in one file. Every executed instruction is stored verbatim, and corrections are only appended. A fresh subagent checks, and a reconciliation closes the WP.
- Language: files, requests and protocols in English, verbatim user quotes in the original language, reports and questions to the user in German.
- The repo's existing `CLAUDE.md` overrides this prompt where they conflict. Name each such conflict in the report.