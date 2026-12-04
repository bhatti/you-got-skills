---
name: ygs-security-review
description: "Use when a change or system needs a security audit or red-team review of OWASP top 10, auth, secrets, injection, supply chain, and attack paths. Best with reasoning model (Opus-class)."
---

# Security Review

Read `~/.claude/skills/you-got-skills/skills/shared/ownership-principles.md` — you own the security review quality.

For shared review protocol (diff, severity, output format), read `~/.claude/skills/you-got-skills/skills/shared/review-scaffold.md`.

For detailed checklist, read `references/microservice-security.md`.
Read `~/.claude/skills/you-got-skills/templates/threat-model.md` for output structure.

## Step 1: Get scope

Follow the diff protocol from `shared/review-scaffold.md`. Read full file contents (not just diffs) for security-relevant files.

## Step 2: Systematic audit

### Injection vectors
- SQL injection (raw queries, string interpolation in queries)
- Command/shell injection (exec, system calls with user input)
- Template injection (server-side template rendering with user data)
- XSS (user content rendered without escaping)
- SSRF (user-controlled URLs in server-side requests)
- Path traversal (user input in file paths without sanitization)
- Header injection (user input in HTTP headers)

### Authentication & Authorization
- Missing auth checks on endpoints
- Broken access control (IDOR, privilege escalation)
- Weak session management (predictable tokens, missing expiry)
- Credential handling (plaintext storage, weak hashing like MD5/SHA1)

### Data exposure
- Sensitive data in logs, error messages, or API responses
- Hardcoded secrets (keys, tokens, passwords in code or config)
- Credentials in URLs or query parameters
- Debug mode enabled in production configs

### Cryptography
- Weak algorithms (MD5, SHA1 for security purposes)
- Predictable randomness (Math.random for tokens)
- Non-constant-time comparisons for secrets
- Missing encryption for sensitive data at rest/transit

### Supply chain
- Read `~/.claude/skills/you-got-skills/skills/shared/dep-audit.md`. Use it for polyglot dependency vulnerability scanning.
- Unpinned dependencies that could be hijacked
- Deserialization of untrusted data (pickle, YAML.load, eval)

### Configuration
- Permissive CORS
- Missing security headers (CSP, HSTS, X-Frame-Options)
- Exposed debug endpoints or admin panels
- Overly permissive IAM/RBAC

## Step 3: Red-team perspective

For each exposed endpoint or user-facing flow, think like an attacker:
- What happens at 10x expected load?
- What if the database is slow? External service returns garbage?
- What happens on double-click within 100ms?
- What if frontend validation is bypassed entirely?
- What's the blast radius if this is compromised?
- Is there defense in depth or single point of failure?

### Silent failure exploitation
- Exception swallowing that hides attacks
- Partial completion (3/5 items processed then crash — inconsistent state)
- Jobs failing silently with no alerting

## Step 4: Report

For each finding:
- **Severity:** P1 (exploitable now or data exposure) | P2 (needs a precondition or limited impact) | P3 (hardening)
- **Location:** file:line
- **Attack scenario:** How an attacker exploits this
- **Recommended fix**

Overall risk assessment and priority order for fixes.

## Step 5: Threat model (if requested)

If the user asks for a formal threat model, write one at `docs/threat-models/YYYY-MM-DD-<slug>.md` using the template structure from `~/.claude/skills/you-got-skills/templates/threat-model.md`.

Report **DONE** or **DONE_WITH_CONCERNS**.

---

## Common Rationalizations

| Rationalization | Reality |
|----------------|---------|
| "This is internal only, attack surface is low" | Internal services get compromised by insider threat, credential theft, and lateral movement. Run the full audit. |
| "The framework handles this for us" | Verify that it actually does. Framework defaults can be disabled, overridden, or misused accidentally. |
| "No user input reaches this code path" | Trace the full call chain. "No user input" is often wrong or one refactor away from being wrong. |
| "It's behind auth so injection doesn't matter" | Authenticated users are still potential threat actors. Auth gates access, not trust. |
| "We can harden this after launch" | Security findings discovered post-launch require hotfixes under pressure. Review now costs 20 minutes. |
