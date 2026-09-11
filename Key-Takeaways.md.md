# Key Takeaways

A good agent skill is:

1. **Triggerable**
2. **Expert**
3. **Lean**
4. **Deterministic where needed**
5. **Vetted**

## 1. Make it trigger

The `description` is loaded at startup and decides whether the skill runs.

It should say:

- What the skill does
- When to use it
- What phrases or artifacts should trigger it

```yaml
description: Generates the monthly compliance report from internal data. Use when asked for the compliance report, monthly filing, or regulatory summary.
```

See [1-Description-Trigger](1-Description-Trigger.md).

## 2. Build it from real expertise

The best skill content comes from:

- Hand-running the task
- Corrections you made
- Old reports
- Runbooks
- Review comments
- PR feedback
- Incident notes

The highest-value section is often **gotchas**.

See [2-Build-from-Real-Expertise](2-Build-from-Real-Expertise.md).

## 3. Keep it lean

The body of `skill.md` is loaded only after the skill is selected. It competes for context.

Aim for roughly:

```text
Under 500 lines
Under 5,000 tokens
```

Move large material to `references/`.

See [3-Spend-Context-Wisely](3-Spend-Context-Wisely.md).

## 4. Make fragile steps deterministic

If a step must be exactly right every time, use a script.

```text
scripts/
└── calculate_totals.py
```

The skill should say:

```markdown
Run `scripts/calculate_totals.py`. Do not calculate totals manually.
```

See [4-Deterministic-Scripts](4-Deterministic-Scripts.md).

## 5. Vet before running

Third-party skills can run code and access secrets.

Before running one:

- Read the instructions
- Read the scripts
- Check network and file access
- Test in a sandbox
- Use fake data and fake secrets first

See [5-Vet-Before-Running](5-Vet-Before-Running.md).

## One-page skill design

```mermaid
flowchart TD
A[New skill idea] --> B{Can the agent know when to use it?}
B -- No --> C[Improve description]
B -- Yes --> D{Does it contain real expertise?}
D -- No --> E[Add gotchas from real work]
D -- Yes --> F{Is the body lean?}
F -- No --> G[Move detail to references]
F -- Yes --> H{Are fragile steps deterministic?}
H -- No --> I[Move exact logic to scripts]
H -- Yes --> J{Is the skill trusted?}
J -- No --> K[Vet code network and secrets]
J -- Yes --> L[Ready to use]
```

## Final checklist

- [ ] Description is specific and under 1,024 characters
- [ ] Name is specific and under 64 characters
- [ ] Skill includes gotchas from real experience
- [ ] Main body is under about 500 lines / 5,000 tokens
- [ ] Large docs are in `references/`
- [ ] Fragile logic is in `scripts/`
- [ ] Scripts are explicitly instructed as "run" or "reference"
- [ ] Third-party skills have been vetted and sandbox-tested

---

[Back to Home](README.md)
