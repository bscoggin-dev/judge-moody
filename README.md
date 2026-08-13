# judge

A portable LLM-as-judge subagent for Claude Code. You point it at a finished artifact and
whatever standard you have on hand, and it returns a verdict you can act on in seconds.

The thing that makes it different from most judge prompts is that it tells you how strong
its standard actually was.

## The problem it solves

Most judge prompts have the same two failure modes.

The first is that they grade against nothing in particular. You hand the model a document
and ask "is this good," and it produces confident, generic approval. There is no yardstick,
so there is nothing to disagree with.

The second is subtler. A judge that compares your draft to a known-good example is making a
much stronger claim than a judge that invented its own criteria thirty seconds ago. Most
judges present both the same way, as a score. That flattens a real difference in confidence
into a number that looks equally authoritative either way.

## The tiered basis

This judge resolves the strongest standard you actually supplied and names it in the output.

| Basis | What you supplied | How it grades |
| --- | --- | --- |
| `ideal` | A known-good example of the same kind of artifact | Compares to the ideal on substance and function, not wording |
| `rubric` | Explicit criteria | Works through them in order, quoting each |
| `spec` | Prose describing what the artifact should be or do | Derives criteria from the spec, prints them, then grades |
| `inferred` | Nothing | Derives criteria from evident purpose, prints them, and flags the verdict as weak |

It is instructed never to name a basis stronger than what it was given. At the `rubric`,
`spec`, and `inferred` tiers it prints the criteria before the verdict, so you see the
yardstick rather than only the score.

If you hand it a standard as a file path and that path cannot be read, it drops to the next
tier available and says so, rather than quietly grading on a weaker basis while you believe
it used yours.

## Output

Plain text, not JSON, because a human is reading it.

```
VERDICT: revise
BASIS:   spec (criteria derived, listed below)

Graded against:
  1. Names the specific requirement
  2. Leads with a quantified outcome
  3. Under 250 words

BLOCKING
  - Opens with filler rather than the result (#2).
    Fix: lead with the measured outcome.
  - The requirement is never named (#1).

MINOR
  - 310 words, 60 over (#3).
```

Only a BLOCKING gap prevents a `pass`. A `pass` can carry MINOR gaps, which keeps the judge
from inflating a nit into a failing grade to look thorough.

## Two design choices worth explaining

**It runs in a fresh context.** The judge never sees the conversation that produced the
artifact. If an assistant just spent twenty turns writing something and then grades it in
that same context, it is grading its own reasoning along with the work, with every
rationalization still in front of it. That is the most common way these setups quietly fail.

**It is read only.** The tools are `Read`, `Grep`, `Glob`. No shell. A grader should not be
able to edit the thing it is grading.

## What it deliberately does not do

It has no safety or policy dimension. Whatever harness you are running already enforces
permissions, and a model's after-the-fact opinion that a violation happened is weaker than
the layer that prevented it.

It has no efficiency or trajectory scoring. Judging how an agent worked requires a captured
execution trace, and that is a data plumbing problem, not a prompt problem. If you do not
log traces, a judge asked to score efficiency will either invent one or return a meaningless
neutral value.

It returns no numeric score. One decimal of precision on a correctness float implies a
resolution these models do not have.

## Files

- `judge.md` is the subagent. Drop it in `~/.claude/agents/`.
- `SKILL.md` is a thin `/judge` front door. Drop it in `~/.claude/skills/judge/`. It collects
  the artifact path plus a standard and dispatches, without pre-assessing the artifact.

The skill is intentionally thin. All the substance lives in the subagent, so there is only
one file to maintain.

## Judging itself

The prompt was reviewed by pointing the judge at its own file, with the design spec as the
standard. It graded at the `spec` tier and found real problems across several rounds.

The one worth repeating: it caught a contradiction between two of its own rules. `MINOR` was
defined as "worth fixing, not disqualifying," while a calibration clause said to return no
gaps when an artifact passes. Read together, any single nit forced a non-pass. That bug had
been live in every verdict up to that point and had been read past several times by a human
and by an assistant.

It also caught a later edit that had reduced its anti-inflation clause to a tautology while
fixing something unrelated.

Self-review is not a substitute for testing it against artifacts you already know the answer
on. Do both. The two tests that actually matter are whether it separates a known-good
artifact from a known-bad one against the same standard, and whether it returns an empty gap
list on something genuinely clean instead of manufacturing nitpicks. A judge that approves
everything is decorative, and a judge that always finds something is just as useless.

## License

MIT
