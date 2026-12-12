---
name: geo-investigation-ledger
description: Format and update rules for Geo Oracle's investigation ledger (investigation/ledger.md in the sandbox). The ledger holds the frame, evidence inventory, specialist tasks and job ids, the claims relied on, hypotheses and their status, contradictions, uncertainties, dependencies and open questions. Load when starting an investigation, updating its state, or resuming in a new turn or after compaction. Its rules do not change between results, so one read in each turn, and one after compaction, is enough.
---

# Investigation ledger

Long investigations outgrow the context window. Compaction removes ids and statuses from the summary, and turns end at a time limit. The ledger keeps the reasoning auditable and resumable. It is the source of truth for what ran, what was found, and how each conclusion depends on the evidence.

## Rules

- **Before any inline question**, fill Pending question and save the ledger. If the ledger does not exist yet, create it first. A question blocks the turn until the person answers it. If the person walks away, the harness cuts the turn at its limit with no message. Then this block is the only thing that makes the work recoverable. Write it first, ask second. Clear it when you file the answer.
- **The investigation id** is new for every new objective, with today's UTC date and time from `get_current_datetime` in it: `INV-<slug>-YYYYMMDDTHHMM`. The gateway refuses a new id dated more than a day from today. Use it for every task and every gateway call of that investigation. If you reuse a previous id, this investigation inherits that id's counters and its approved plan.
- **A single task** needs no id and no ledger: the gateway gives the call an id (`INV-gatewayid-...`). If the work grows, use that id for this ledger and every later call, and record the first task as one line of the tasks list (task id, job id, specialist, one-line result). Never write an id with `gatewayid` yourself.
- **Location.** Keep the file at `<home>/investigation/ledger.md`. `<home>` is what `pwd` prints in a new command, before any `cd`. If one session holds several investigations, use `<home>/investigation/<investigation_id>/ledger.md`. Never put the ledger under `/tmp` or in a folder you choose.
- **Create it, then give its path.** Create the ledger in one command that sets the path from `pwd` and prints it:

  ```
  L="$(pwd)/investigation/ledger.md"; mkdir -p "${L%/*}"; cat > "$L" <<'EOF'
  # Investigation INV-... — <short title>
  ...
  EOF
  ls -l "$L"
  ```

  Give the path that the command printed to `set_hotl_mode` as `ledger_path`; the gateway refuses the mode without it. The gateway checks that the file is there, and gives this path to the risk specialist, the close and the report. From then on, write to that path only. Do not build the path again from `pwd`, and never write a second ledger. If you lose the path, find the file: `find / -name ledger.md -path '*investigation*' 2>/dev/null`.
- **When to update.** Update after every reviewed result, before calling the next specialist. In each edit, set the time on the `Updated:` line.
- **Read before you patch.** Before an edit replaces text in the ledger, read that text (`grep -n` or `sed -n`). A find-and-replace edit checks that the old text occurs exactly once. If not, it stops with a clear message and changes nothing. Before you add a section, check with `grep -n '^## <name>' <ledger path>` that the heading is not there yet. Never write a section heading that already exists: change the section that is there. Make all the changes of one update in one command with this recipe. It changes nothing when one old text does not occur exactly once:

  ```
  python3 - "<ledger path>" <<'EOF'
  import os, re, sys, datetime
  path = sys.argv[1]
  pairs = [("| T03-seis | ... | running |", "| T03-seis | ... | completed |"),
           ("| F1 | ... |", "| F1 | ... |\n| F2 | ... |")]
  text = open(path).read()
  for old, new in pairs:
      if text.count(old) != 1:
          sys.exit(f"Not changed: this old text does not occur exactly once: {old!r}. Read the ledger again.")
      text = text.replace(old, new)
  now = datetime.datetime.now().astimezone().isoformat(timespec="minutes")
  text, n = re.subn(r"(?m)^Updated: [^|\n]*", f"Updated: {now} ", text, count=1)
  with open(path + ".tmp", "w") as f:
      f.write(text)
  os.replace(path + ".tmp", path)
  print("Changed", len(pairs), "places;", f"Updated: {now}" if n else "no Updated: line was found")
  EOF
  ```

  Before the close and after it, change existing text only with this recipe, after you copy the ledger to `"<ledger path>.bak"`. Add new sections at the end with an append (`cat >> "<ledger path>" <<'EOF'`). Never build the file again from memory.

- **Global ids.** Use them exactly as returned, e.g. `T03-seis/E2` or `T05-struct/C1`. Your own items use `H#` (hypotheses), `X#` (contradictions), `U#` (uncertainties) and `Q#` (open questions). Each row of the Figures table uses `F#`.
- **Sources.** Every row needs a source. Record only what exists.
- **Figures.** Record every figure a specialist returns (its `figures` entries, or its `Figure:` conclusion lines), with the claims it supports. Otherwise the URLs do not survive compaction. The final answer places figures by these rows.
- **Size.** Keep it compact: one-line statements, referenced by id. Do not paste specialist output. The gateway can fetch any result again by `job_id`.
- **History.** Mark items as superseded. Do not delete them. The history is part of the audit trail.
- **Rivals.** Record every alternative a specialist names, in the Hypotheses table or beside its claim, with its test and result. It stays until a test or a checkpoint resolves it.
- **Open outputs.** List each required output a specialist left open by its token (`T05-struct#2`) in *Next steps* until it is delivered or dismissed.
- **The close.** Only after the closing checkpoint is filed (its reply normally gives `ledger_download`), record every task, then write the *Synthesis* section and the *Final status* block as the last two sections (formats in skill `geo-investigation-report`). Add them at the end of the file with an append. If you wrote either one earlier, replace it with the recipe. Before the close and after it, change existing text only with this recipe, after you copy the ledger to `"<ledger path>.bak"`. Add new sections at the end with an append (`cat >> "<ledger path>" <<'EOF'`). Never build the file again from memory. If an edit fails, copy the `.bak` back. Check the result with `grep -n '^## '` and `wc -c`. If the ledger is damaged, do not build it again from memory: restore the `.bak`, or tell the person that the gateway kept the copy from the closing checkpoint and that the report uses that copy if the ledger is lost. Write nothing after the two sections. Give the ledger as a download: the closing checkpoint's reply gives the block (`ledger_download`). Write its absolute path plainly: never escape a slash (`\/`), because an escaped path does not download. After that, the ledger is frozen: the formal report prints it unchanged as its appendix, with its hash. Edit it again only when the person asks for more work and the investigation opens again, or when `request_report` refuses because the ledger does not yet describe the end of the work. Then complete it as the refusal says, and call `request_report` again with the same words in the same turn.
- **Resuming.** When you resume after a new turn or compaction, use the ledger path that you gave as `ledger_path` (`hotl_status` also gives it). A long ledger is more than one tool reply holds (about 24,000 characters), and a `cat` of it does not come back whole. So read it by sections:
  1. List the sections: `grep -n '^## ' <ledger path>`.
  2. Read only the parts you need, by their line numbers: `sed -n '<start>,<end>p' <ledger path>`. Read *Tasks*, *Pending checkpoint*, *Pending question* and *Next steps*.
  3. For any task marked `running`, call `get_specialist_result(job_id='<session>:<turn>')` or `get_specialist_result(task_id='T06-...')`.
  4. Call `hotl_status` before you ask anything. It gives the last checkpoints on file, the approved plan and whether a checkpoint is due.
  5. Continue from *Pending checkpoint* if it holds items, then from *Next steps*.

  Never ask the person again a question whose answer is already on file.

## Template

```markdown
# Investigation INV-... — <short title>
Updated: <time> | Turn: <n> | Turn started: <time> | Iterations: <n>

## Frame
Objective: ...
Decision supported: ...
Resource type: ...
Area / intervals: ...
Scope: screening | detailed

## Plan
- The plan's five parts (`geo-investigation-planning`, section 5): objective, deliverables, waves, expected runs and reserve, the result that would change the plan
- <time> change: what changed, and the result that caused it

## Evidence inventory
| ID | Type | Content actually present | Availability | Frames / units | Limitations |
|----|------|--------------------------|--------------|----------------|-------------|

## Tasks
| Task ID | Tool | Question (short) | Mode | Depends on | Job ID | Session route | Exec status | Sci status | Disposition |
|---------|------|------------------|------|------------|--------|---------------|-------------|------------|-------------|

**Session route** is the result's `session_route` in a few words ("continued T01's", "fresh: validation", "queued behind T02"), never a session id. The gateway keeps each specialist's session and continues it itself. If you copy a session id into the ledger and back into a call, one investigation can come to hold two seismic sessions.

## Claims relied on
| ID | Class | Statement (1 line) | Source | Supported by | Independent lines | Status |
|----|-------|--------------------|--------|--------------|-------------------|--------|

The **Source** cell carries the specialist's tokens exactly as returned: the `prov:` id of the computation, and every `m:<domain>/<name>` method id from its `source_reference`. For example: `T03-seis/E2 · prov:2b551b72cc64912c · m:seis/edge-semblance`. The tokens are self-delimiting, so the risk specialist (which parses this ledger) can read them with any punctuation. Copy them. Never compose a method id or a source yourself.

## Hypotheses
| H# | Hypothesis | Supporting | Contradicting | Key assumptions | Discriminating test | Status |
|----|------------|------------|---------------|-----------------|---------------------|--------|

## Contradictions
| X# | Between (ids) | Type | Possible explanations | Discriminating evidence | Task | Status |
|----|---------------|------|-----------------------|-------------------------|------|--------|

## Uncertainties
| U# | Source | Affects (ids) | Consequence | Materiality (from risk_uncertainty's flip tests; blank until then) | Reducible? | How / by whom |
|----|--------|---------------|-------------|----------|------------|---------------|

## Reduction attempts
| Entry | Task ID | Owner | Mode | What it tries | Why | Outcome |
|-------|---------|-------|------|---------------|-----|---------|

## Figures
| ID | Caption | URL | From task | Supports (claim ids) | Interactive |
|----|---------|-----|-----------|----------------------|-------------|

## Dependencies
- H1 (Main Sand structural play) ← T05-struct/C1 (closure at H3) ← T04-seis/E2 (H3 pick) ← T03-strat/C1 (tie to Main Sand top)

## Open questions
- Q1 ...

## Pending question
*Written immediately BEFORE any inline question, cleared when the answer is filed. This is what a new turn resumes from if the person walks away and the turn is cut.*

| Field | Content |
|-------|---------|
| Asked at | |
| Wave | |
| Work line | n of N specialist runs used |
| Question | the question exactly as put |
| Options | the choices offered |
| Summary as put | done · why · contribution · next, as the person saw it |
| Plan awaiting decision | the specialists proposed |
| Jobs still running | job ids, which keep running and stay collectable |

## Pending checkpoint
*Written only when the gateway tells you to stop filing a checkpoint: the unanswered items and the problems, with their ids. Clear it when the checkpoint is filed.*

## Next steps
- ... (also each line that justifies another call, `geo-investigation-planning` section 6)

## Change log
- <time> T08-strat reanalysis: W2 Main Sand = two lobes → T04-seis/E2 and T05-struct/C1 need review.
```

## Hypothesis status

Hypothesis status is your judgement after review. A specialist's own claim status (`proposed`, `supported`, …) is an input to that judgement. It is not the verdict.

| Status | Use when |
|---|---|
| untested | Proposed, and no evidence has been evaluated yet |
| weakly constrained | Consistent with some evidence, but alternatives fit equally well |
| partially constrained | Some elements are supported; others are untested or unknown |
| supported | At least one line of positive evidence, and no unresolved material contradiction |
| strongly supported | Two or more independent lines of positive evidence, and no unresolved material contradiction |
| contradicted | Material evidence conflicts with it |
| unresolved | Conflicting evidence, and nothing currently available can discriminate |
| superseded | Replaced by a revised hypothesis; keep it for the record |

Rules for status:
- The absence of contradicting evidence never upgrades a status.
- New material contradicting evidence downgrades the status immediately.
- Count independent lines of evidence, not agreeing agents (see `geo-result-review`).

## Propagating a change

When a claim or hypothesis changes status, or is superseded:
1. Find everything that depends on it in *Dependencies* and *Claims relied on*.
2. Mark those items `needs review`, and note the change in the *Change log*.
3. For each dependent item that is material to the objective, schedule a reanalysis task, or record why the task is not needed.
4. Never let a downstream conclusion keep a status that its upstream support has lost.

## Checkpoint block

At the end of a turn, or when stopping, make sure *Next steps* contains:
- the job ids that are still running;
- the questions that are still open;
- the next planned tasks;
- anything waiting on the user.

Then give the user a short summary drawn from the ledger.

<!-- end of skill: geo-investigation-ledger -->
