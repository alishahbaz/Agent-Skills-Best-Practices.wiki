# 1. The Description Is the Trigger

The `description` field in `skill.md` is the main decision input for whether an agent uses the skill.

## Key facts

- The agent cannot load every full skill at startup without overflowing its context window.
- At startup, it loads only the `name` and `description` of each skill.
- Limits from agentskills.io:
  - `name`: max 64 characters
  - `description`: max 1,024 characters

## What makes a good description?

A good description should answer:

1. **What does the skill do?**
2. **When should the agent use it?**
3. **What user phrases or artifacts should trigger it?**

### Bad example

```yaml
description: Generates reports
```

Too vague. The agent may not know whether to use it for compliance reports, sales reports, PDF reports, or data export reports.

### Good example

```yaml
description: Generates the monthly compliance report from internal data. Use when someone asks for the compliance report, monthly filing, regulatory summary, or compliance deadline check.
```

This is better because it states:

- The output
- The data source
- The likely user requests

## Be slightly pushy

Agents often **under-trigger** skills. They may skip a skill they should have used.

So it is safer to make the description a little broader than you might normally expect.

```yaml
# Weak
description: Makes PDFs

# Better
description: Converts Markdown, HTML, or plain-text documents to formatted PDF files. Use when asked to export, print, submit, or save a document as PDF.
```

## Trigger diagram

```mermaid
flowchart LR
A[Installed skills] --> B[Agent startup]
B --> C[Load only names and descriptions]
D[User request] --> E{Does request match a description?}
C --> E
E -- Yes --> F[Load selected skill body]
E -- No --> G[Agent continues without skill]
```

## Checklist

- [ ] Description includes the task name
- [ ] Description includes expected output
- [ ] Description includes data source or context
- [ ] Description includes trigger phrases
- [ ] Description avoids vague words like "help", "handle", "do reports"
- [ ] Description is under 1,024 characters

---

[Back to Home](README.md) · [Next: Build from Real Expertise](2-Build-from-Real-Expertise.md)