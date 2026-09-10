# 4. Use Deterministic Scripts

Some steps can be described loosely. Some steps must be exactly right every time.

Match the level of prescription to the fragility of the step.

| Step type | Best approach |
|-----------|---------------|
| Loose / adaptable step | Write instructions in `skill.md` |
| Fragile / exact step | Put code in `scripts/` |

## Why use scripts?

A model may improvise instructions differently each time. That is fine for flexible work, but risky for steps like:

- Currency math
- Data validation
- File naming rules
- Date normalization
- Reconciliation checks
- Secure formatting
- Compliance logic

A deterministic script removes guessing from the loop.

This pattern works in Claude Code, Codex, and other agents that support skill folders.

## Folder structure

```text
my-skill/
├── skill.md
└── scripts/
    └── calculate_totals.py
```

The script is not loaded into context just because it exists. The skill body tells the agent when to run it.

## Be explicit about intent

Do not leave it ambiguous.

```markdown
# Good
Run `scripts/calculate_totals.py` to calculate the final totals. Do not calculate totals manually.

# Bad
You might use `scripts/calculate_totals.py`.
```

Also distinguish between "run" and "reference":

```markdown
Run `scripts/validate_payload.py` before submitting the report.

Use `references/report-template.md` as the output format.
```

## Example: compliance math

A compliance report skill can fail when the agent calculates totals by hand:

- Row totals do not match column totals
- Rounding is applied too early
- Duplicate rows are included
- Currency formatting breaks parsing

Fix:

```markdown
## Totals
Do not calculate totals manually. Run:

```bash
python scripts/calculate_totals.py input.csv
```

The script prints the canonical totals and a reconciliation check. If the check fails, stop and report the mismatch.
```

Now the math is deterministic. The agent calls code; the code adds the numbers.

## Diagram

```mermaid
flowchart TD
A[Instruction: Run scripts/calculate_totals.py] --> B[Agent executes script]
B --> C[Deterministic result]
D[Instruction: Calculate the totals] --> E[Agent improvises math]
E --> F[Probabilistic result may vary by run]
```

## Probabilistic vs deterministic

| Aspect | Probabilistic instructions | Deterministic scripts |
|--------|----------------------------|-----------------------|
| Consistency | May vary between runs | Same input = same output |
| Context cost | Instructions consume context | Script is not loaded unless needed |
| Reliability | Good for flexible tasks | Better for fragile tasks |
| Debugging | Easier to adjust wording | Test the script directly |
| Risk | Model may guess | Logic is explicit and testable |

## Testing note

You can test your way to trust, but a test only catches what you already thought to check.

For parts that must be right every time, take the guess out of the loop.

## Checklist

- [ ] Fragile steps are not left to model improvisation
- [ ] Scripts are stored in `scripts/`
- [ ] The skill says explicitly when to run each script
- [ ] The skill says what to do if the script fails
- [ ] Scripts have simple input/output contracts
- [ ] Critical logic has been tested separately

---

[Back to Home](README.md) · [Previous: Spend Context Wisely](3-Spend-Context-Wisely.md) · [Next: Vet Before Running](5-Vet-Before-Running.md)
