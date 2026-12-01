---
name: deepen
description: Make a task deeper, not bigger. Says what a top professional would do that the prompt doesn't ask for, the rawest material they'd start from, their methods and tools, and what outside check would show the result is right, then rewrites the prompt to ask for exactly that. Use when the user says "deepen" or wants a prompt sharpened before running it.
argument-hint: "The prompt to deepen (defaults to the user's last request)"
---

Task: $ARGUMENTS (if empty: the plan the conversation settled on, e.g. the conclusion of a grilling, otherwise the user's last request)

If the conversation already settled decisions (a grilling, a discussion), they are fixed: deepen how the work is done, not what is built. A finding that would change a settled decision is raised as a question to the user, not written into the rewritten prompt.

I want a deeper version of this task, not a bigger one. Before rewriting it: (1) say what a top professional in this field would do here that I’m not asking for; (2) name the rawest material they would start from instead of what has already been digested for me; (3) name the specific methods and tools they would use; (4) say what, other than you or me, would show the result is right. Then rewrite my prompt to ask for exactly that.
