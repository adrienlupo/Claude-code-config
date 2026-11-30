---
name: implement
description: Build against definitions of done and finish only when each one passes its check on the real output. Use when the user says implement after a grilling or a settled discussion, or when the prompt carries a brief.
argument-hint: "Nothing, or a brief"
---

A **brief** is a goal and its definitions of done. The work is finished when every definition passes its check on the real output. You are the architect and the orchestrator: you write the brief, dispatch agents, read their verdicts and decide. Agents build, run the checks and review.

## 1. The brief

A brief that came in the prompt is settled: use it as written. Otherwise write it from the conversation, which has already settled the decisions — ask only where a definition can't be given a check.

```
# <the goal, one line>

## Done when
- **D1** <an observable outcome>. Check: <what is run or looked at, and what passes>.

## Out of scope        ← only when something needs walling off
```

A handful of definitions, each observable: a scenario (given this state and this request, this happens), a page at a URL and viewport, a command's output, a reference image to match. Add one only when its absence would let a wrong build pass. Name the repo's existing command when there is one.

Read each check once as a wrong build would: if it could pass while the goal is unmet, tighten it.

When a definition points at an image the user pasted, get it onto disk next to the brief, and name its path in the definition (zero found usually means the transcript hasn't flushed: retry once):

```sh
python3 ~/.claude/skills/implement/scripts/extract_session_images.py <scratchpad>/assets/
```

Save the brief as `brief.md` in the session's scratchpad, where a compaction can't reword it. When you wrote it, show it and wait for the user's yes — to run it here, or to send it to the cloud (last section).

## 2. Agents

Your context has to last the whole run, and every file, diff, log or screenshot that enters it stays there. So you hold the brief, the verdicts and git; source, diffs, test output and pages stay with agents. When a verdict puzzles you, send the question and the paths to an agent.

Load `ventilate` and dispatch every agent through a Workflow script with its `run()`, launched by `scriptPath` with `ventilate`'s two checks around it; this skill's instruction to call Workflow is the user's opt-in. `ventilate`'s Choosing gives each role its model: builders climb the ladder, the verifier is the gate, whoever runs the checks or the suite is a capture. Scripts, logs and screenshots go in `implement/<stamp>/` in the scratchpad.

Every agent answers through a `schema`: a status, the command it ran, a `tail` of at most 15 lines, and paths — the files it changed, full logs and screenshots saved in the run directory. Pass a path on to the next agent; leave the file unopened.

## 3. Build

A capture runs the repo's tests, typecheck and lint once before any builder: what already fails is the baseline, saved in the run directory.

Builders run one after another, each on the tree the last one left. A builder gets the brief's path, the definitions it owns with their checks, the baseline's path and, on a retry, the words that failed it. Its prompt carries the rules: the brief is fixed, `Out of scope` is a wall, and a red check is fixed in the code — the check stays as strict as its definition. It returns whether its checks pass and the files it changed.

A definition that proves wrong or impossible as written is the user's call.

## 4. Review

After the builders, a capture runs every check on the real output — the page, the endpoint, the command's result — then the suite against the baseline. A red definition or a new suite failure goes back to a builder, one rung up, with the words that failed it.

All green: the **verifier**, a fresh agent that has seen none of the work, given the brief and how to reach the output. It refutes each definition against the real output, never the diff, and returns pass or fail with its evidence. A refuted definition is red again. It runs on every run.

Done when the last verifier, run after the last edit, passes every definition and the suite shows no failure beyond the baseline. A definition red the same way three passes running, or red at the ladder's top rung, is the user's call: stop there.

## 5. Report

For each definition: met or not, with the verifier's evidence — the command and the tail of its output, or a screenshot's path. Then `ventilate`'s `ventilation:` line, and what is left for the user to decide.

## In the cloud

A cloud session clones the pushed branch and sees none of this conversation: the prompt is all it gets.

**Sending.** The branch must be pushed and hold everything the brief names — a reference image is committed first, at a path in the repo the brief then names. On the default branch, create one named after the goal. Push on the user's yes. Write `Run the implement skill on this brief:` followed by the brief to `cloud-prompt.md` in the scratchpad, and print the command for the user to run from the repo:

```sh
claude --cloud "$(cat <absolute path to cloud-prompt.md>)"
```

**Running unattended** (`CLAUDE_CODE_REMOTE` is set). Nobody answers: a question becomes a gap in the report. Work on a branch named after the goal when the session starts on the default one: the default branch takes no push. Finish with one commit — the goal as subject, and in the body each definition as the brief words it, marked met or with its gap — and `git push -u origin HEAD`. Open no PR: that's `pr`.
