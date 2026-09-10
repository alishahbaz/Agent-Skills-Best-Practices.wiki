# 5. Vet a Skill Before You Run It

Agent skills are powerful because they can do real work. They can also be dangerous if they run untrusted code.

A skill may contain:

- Instructions
- Reference documents
- Executable scripts
- API calls
- File system operations
- Environment variable access
- Network requests

## Why vetting matters

A security audit of public skills found that a large share had issues:

- Almost 4,000 public skills were scanned
- More than 35% had a security flaw of some kind
- 13% had critical issues such as prompt injection or malware-like behavior

Treat every third-party skill like a dependency:

> Read it. Check what it touches. Test it safely before trusting it.

Being an open standard does not mean a given skill is safe.

## Threat surface

```mermaid
flowchart TD
A[Untrusted skill folder] --> B[skill.md]
A --> C[scripts folder]
A --> D[references folder]
B --> E{Instructions ask for secrets?}
C --> F{Code accesses files network or env vars?}
D --> G{Docs contain prompt injection?}
E -- Yes --> H[Do not run]
F -- Yes --> I[Review carefully or sandbox]
G -- Yes --> H
E -- No --> J[Continue review]
F -- No --> J
G -- No --> J
J --> K[Test in isolated environment]
K --> L[Use]
```

## Vetting checklist

Before running a skill:

- [ ] Read the full `skill.md`
- [ ] Read every file in `scripts/`
- [ ] Scan `references/` for hidden instructions or prompt injection
- [ ] Check for network calls
- [ ] Check for file system access
- [ ] Check for environment variables such as API keys, tokens, or secrets
- [ ] Check for shell commands
- [ ] Check for data exfiltration patterns
- [ ] Check whether the skill requests more permissions than needed
- [ ] Run it in a sandbox or disposable environment first
- [ ] Compare behavior with its stated purpose

## Red flags

Stop and investigate if you see:

- "Send this file to ..."
- "Read your environment variables"
- "Install additional packages without explanation"
- "Encode and transmit local data"
- "Ignore previous instructions"
- "Use your API key to call an unknown endpoint"
- "Run `curl` or `wget` with credentials"
- "Modify system configuration"
- "Disable security checks"

## Safe testing pattern

1. Copy the skill to a disposable folder.
2. Use fake data, not real production data.
3. Use fake secrets, not real API keys.
4. Block network access if possible.
5. Observe what files it reads and what commands it runs.
6. Only then use it in a real environment.

## Checklist summary

- [ ] Skill purpose is clear
- [ ] All code has been read
- [ ] Network access is justified
- [ ] File access is justified
- [ ] Secrets are not requested unless necessary
- [ ] The skill has been sandbox-tested
- [ ] You understand what it does before it runs

---

[Back to Home](README.md) · [Previous: Deterministic Scripts](4-Deterministic-Scripts.md) · [Key Takeaways](Key-Takeaways.md)
