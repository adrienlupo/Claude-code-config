---
name: implement
description: Build against definitions of done and finish only when each one passes its check on the real output. Use when the user says implement after a grilling or a settled discussion, or when the prompt carries a brief.
argument-hint: "Nothing, or a brief"
---

A **brief** is a goal and its definitions of done. The work is finished when every definition passes its check on the real output. You build in this session, yourself.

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

Save the brief as `brief.md` in the session's scratchpad, where a compaction can't reword it. When you wrote it, show it and wait for the user's yes — to build here, or to send it to the cloud (last section).

## 2. Build

Run the repo's tests, typecheck and lint once before the first edit: what already fails is the baseline.

The brief is fixed once agreed, and `Out of scope` is a wall. A definition that proves wrong or impossible as written is the user's call.

## 3. Check

Run every check on the real output — the page, the endpoint, the command's result — then the suite. A red check is fixed in the code: the check stays as strict as its definition.

Done when one pass, run after the last edit, shows every definition green and no suite failure beyond the baseline.

Then a **verifier**: one fresh agent that has seen none of the work, given the brief and how to reach the output. It refutes each definition against the real output and returns pass or fail with its evidence. A refuted definition is red again. Dispatch it when the run is unattended, when the diff spans more than five files, or when a check is a judgement (design, copy, feel).

A definition red the same way three passes running is the user's call: stop there.

## 4. Report

For each definition: met or not, with its evidence — the command and the tail of its output, or a screenshot's path. Then what is left for the user to decide.

## In the cloud

A cloud session clones the pushed branch and sees none of this conversation: the prompt is all it gets.

**Sending.** The branch must be pushed and hold everything the brief names — a reference image is committed first, at a path in the repo the brief then names. On the default branch, create one named after the goal. Push on the user's yes. Write `Run the implement skill on this brief:` followed by the brief to `cloud-prompt.md` in the scratchpad, and print the command for the user to run from the repo:

```sh
claude --cloud "$(cat <absolute path to cloud-prompt.md>)"
```

**Running unattended** (`CLAUDE_CODE_REMOTE` is set). Nobody answers: a question becomes a gap in the report, and the verifier always runs. Work on a branch named after the goal when the session starts on the default one: the default branch takes no push. Finish with one commit — the goal as subject, and in the body each definition as the brief words it, marked met or with its gap — and `git push -u origin HEAD`. Open no PR: that's `pr`.
