# 3. Spend Context Wisely

The agent only sees the `name` and `description` at startup. Once it selects a skill, it loads the body of `skill.md`.

That body now competes for attention with:

- The user request
- Conversation history
- Tool results
- Other loaded files
- System instructions

## Goal: write less, but write the right things

The model already knows a lot:

- What a PDF is
- What a database migration is
- How to parse JSON
- Common debugging habits

Do not write down general knowledge unless your environment is unusual.

Write down:

- Your specific process
- Your naming conventions
- Your data quirks
- Your compliance rules
- Your known failure modes

## Size guideline

Keep the main `skill.md` body lean.

A useful target:

```text
Under about 500 lines of text
Roughly under 5,000 tokens
```

This is not a hard rule, but a practical guardrail.

## Progressive disclosure

If the skill needs large background material, put it in `references/`.

```text
my-skill/
├── skill.md
└── references/
    ├── full-policy.md
    ├── report-template.md
    └── field-mapping.md
```

The agent should open a reference file only when it needs it.

Example instruction:

```markdown
If the user asks for the full regulatory citation list, read `references/full-policy.md` first.
```

This is called **progressive disclosure**: show additional information only when needed.

## Context diagram

```mermaid
flowchart LR
A[Startup context] --> B[Names and descriptions for all skills]
B --> C[Selected skill body]
C --> D[Reference file only if needed]
C --> E[Script result not full script]
D --> F[Final answer]
E --> F
```

## What to move out of the body

Move to `references/` when the content is:

- Large documentation
- Full policy text
- Long templates
- Historical examples
- Detailed field mappings
- API docs
- Legal text

Keep in the body:

- Triggering context
- Step-by-step process
- Gotchas
- Required output format
- Safety constraints
- Commands to run

## Checklist

- [ ] Body is not a copy of a whole manual
- [ ] Body is under about 500 lines / 5,000 tokens
- [ ] Large documents are in `references/`
- [ ] The skill says when to open each reference
- [ ] General model knowledge has been removed
- [ ] The body focuses on process, gotchas, and constraints

---

[Back to Home](README.md) · [Previous: Build from Real Expertise](2-Build-from-Real-Expertise.md) · [Next: Deterministic Scripts](4-Deterministic-Scripts.md)
