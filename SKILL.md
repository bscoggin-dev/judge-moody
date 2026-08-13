---
name: judge
description: Grade a finished artifact against a standard and get back an actionable verdict. Collects the artifact and whatever standard exists, then dispatches the judge subagent so grading happens in a clean context that never saw the work being produced. Use when the user says "/judge", "judge this", "grade this", "is this good enough", "how does this hold up", "second opinion on this draft", or wants a draft checked before sending it.
---

# /judge — grade an artifact

Your job is to gather two things and hand them off. **You do not grade anything
yourself.** The grading happens in the `judge` subagent, in a fresh context, because a
judge that watched the artifact get written grades its own reasoning along with it.

## Steps

### 1. Identify the artifact

Get a **file path** wherever one exists — a path lets the subagent read the artifact
itself, so nothing is lost or reshaped by passing through you.

- The user named a file → use that path.
- They pasted content with no file → write it to a temp file and pass that path.
- They said "this" or "the draft" and it is ambiguous → ask which one. Do not guess.

### 2. Find the strongest standard available

Ask for it only when nothing is at hand — a judge with no standard still returns a
usable verdict, just an honestly weaker one. Look for, in order:

| Strength | What to look for |
| --- | --- |
| Ideal example | A past artifact of the same kind that worked — a message that got a reply, a doc that landed |
| Explicit rubric | Criteria the user states in the conversation, or a rubric file |
| Written spec | The job description, PRD, `SPEC.md`, or brief the artifact serves |
| Nothing | Proceed anyway; the subagent grades at the `inferred` tier and labels it |

When the user mentions a standard that exists as a file, pass its **path** too.

### 3. Dispatch the judge subagent

Launch the `judge` subagent with the artifact, the standard, and a one-line purpose
when you know it. Label each input so the subagent can resolve its tier:

```
ARTIFACT: /path/to/draft.md
STANDARD: ideal example at /path/to/one-that-worked.md
PURPOSE:  cold outreach to a hiring manager for a TPM req
```

State plainly which of `ideal` / `rubric` / `spec` you are supplying, or that you are
supplying none. Do not describe, summarize, or pre-assess the artifact — the subagent
reads it directly, and your framing would bias the verdict.

### 4. Return the verdict

Relay the subagent's verdict **as written**. Do not soften it, re-score it, or argue
with it. Two things are worth adding after it, and only these:

- When BASIS is `inferred` and a real standard was actually available, say so — the
  verdict can be re-run stronger.
- When the user asks what to do about a gap, help fix it. That is a separate task from
  judging it.
