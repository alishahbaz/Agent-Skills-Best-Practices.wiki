# 2. Build from Real Expertise

The value of a skill comes from knowledge the model cannot infer from general training data.

## Why not just ask an LLM to write it?

If you say:

> "Write a skill for generating compliance reports."

the model may produce generic advice:

- Validate inputs.
- Handle errors.
- Follow best practices.

That is often already in the model's training data. It may not capture your specific process.

## Two ways to create real expertise

### 1. Do the task once by hand

Walk through the real task. Write down:

- What worked
- What failed
- Which corrections you made
- Which assumptions were wrong
- Which files, systems, or fields matter

Every correction is a candidate **gotcha**.

### 2. Synthesize from existing artifacts

Use materials you already have:

- Old reports
- Runbooks
- Review comments
- PR feedback
- Email threads
- Internal standards
- Past incidents

## Gotchas are the highest-value section

The most useful part of the `skill.md` body is often the list of **gotchas**: environment-specific facts that defy reasonable assumptions.

Examples:

```markdown
## Gotchas
- The `revenue` column is in cents, not dollars.
- The source API returns dates as `YYYY-MM-DD`, but the report requires `DD/MM/YYYY`.
- Do not include rows where `status = draft`; they are not legal filings.
- The totals must reconcile with `summary.csv` before export.
```

> **Simon Willison:** "Keep the domain expertise and let the agent do the routine part."

## Diagram

```mermaid
flowchart LR
A[Real task] --> B[Do it by hand]
A --> C[Use existing artifacts]
B --> D[Corrections and surprises]
C --> D
D --> E[Gotchas]
E --> F[skill.md body]
```

## Example: compliance report

A skill for a monthly compliance report may look correct, but on the first run the row totals may not match the column totals.

A good response is not only "be careful with math". It is to record the exact failure mode:

```markdown
## Gotchas
- Row totals and column totals must reconcile before final output.
- Do not round intermediate currency values; round only at display time.
- If totals differ by more than $0.01, stop and report the mismatch.
```

If the calculation must be exact every time, consider moving it to a deterministic script. See [4-Deterministic-Scripts](4-Deterministic-Scripts.md).

## Checklist

- [ ] Skill content came from real work, not only LLM generation
- [ ] You recorded at least the last 3 corrections you made
- [ ] You included environment-specific assumptions
- [ ] You included known failure modes
- [ ] You removed generic advice the model already knows

---

[Back to Home](README.md) · [Previous: Description Trigger](1-Description-Trigger.md) · [Next: Spend Context Wisely](3-Spend-Context-Wisely.md)
