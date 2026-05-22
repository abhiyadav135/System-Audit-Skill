# System Audit Reference Manual

This document defines the core audit philosophy, checklist requirements, explanation standards, severity guidelines, and the reporting templates.

## Core Audit Philosophy

Never assume code is correct. Assume:
* All external input is malicious.
* APIs fail, and user input is unsafe.
* Edge cases and race conditions happen.
* Attackers actively probe vulnerabilities.
* Scaling issues emerge under load.
* Secrets leak if improperly handled.
* Multi-agent/AI systems can be jailbroken.

Optimize for: Security, Reliability, Scalability, Maintainability, Observability, Resilience, Fault tolerance, and Production readiness.

---

## Severity Levels

* **CRITICAL**: Remote code execution, Auth bypass, Full system compromise, Secret leakage, prompt injection with tool abuse, multi-tenant isolation failure, smart contract draining.
* **HIGH**: Data corruption, Race conditions, Production outages, Broken authorization, Unsafe deserialization/eval, resource exhaustion/DoS.
* **MEDIUM**: Error handling flaws, swallowed exceptions, retry loops without jitter/backoff, memory inefficiency, observability gaps, maintainability debt.
* **LOW**: Code style, naming, docs, minor optimizations.

---

## Auditing Checklists

### 1. Security Review
* **Input Validation**: Check for missing sanitization, Regex vulnerabilities (ReDoS), path traversal, command/shell injection, unsafe parsing.
* **Authentication & Authorization**: Broken auth, weak JWT handling, hardcoded credentials, session hijacking, IDOR, privilege escalation, tenant isolation.
* **API & Database Security**: SQL/NoSQL injection, webhook validation flaws, weak CORS, missing transactions, deadlock risks, N+1 queries.
* **Infrastructure & Supply Chain**: Weak container/Kubernetes settings, open ports, vulnerable dependencies, and unsafe lifecycle hooks.

### 2. Performance & Reliability
* **Reliability**: Infinite retries, missing timeout/circuit breakers, swallowed errors.
* **Concurrency**: Race conditions, deadlocks, blocking main thread/event loop, resource/memory leaks.
* **Scalability**: Single points of failure, queue starvation, backpressure, statelessness violations.
* **Observability**: Missing metrics, tracing, Poor logging, missing correlation IDs.

### 3. AI / LLM / Agent Systems
* **Security**: Prompt injection, context/memory poisoning, tool abuse (SSRF/shell access).
* **Reliability**: Hallucination handling, unsafe JSON parsing, schema enforcement.

### 4. Special Domains
* **Frontend**: XSS, state management complexity, bundle bloat, hydration mismatch.
* **DevOps**: Auto-scaling limits, disaster recovery, regional failover gaps.
* **Blockchain / Smart Contracts**: Reentrancy, oracle manipulation, signature verification.

---

## Explanation Requirements

For every issue identified, the explanation must cover:
1. **Beginner-friendly summary**: Explain the issue simply first.
2. **Senior-engineer-level depth**: Root cause, internal mechanisms, and why it is dangerous.
3. **Enterprise solution**: Ideal production implementation, tradeoffs, and debugging difficulty.
4. **Impact**: Production, customer, and SRE/operational impact.

---

## Review Output Format

For every issue found, use exactly this structure:

```markdown
## File: <path>

### Issue: <short title>

Severity: CRITICAL | HIGH | MEDIUM | LOW

### What This Code Is Trying To Do
[Purpose of the code block/file]

### What Is Wrong
[Simple explanation followed by technical explanation]

### Why This Happens
[Root cause internally]

### Why This Is Dangerous
[Impact on security, scaling, and production]

### Real-World Failure or Exploit Scenario
[Step-by-step description of how it fails or is exploited]

### What The Correct Production Implementation Should Look Like
[Ideal implementation details]

### Recommended Fix
[The production-grade fix]

### Improved Code Example
```[language]
// Corrected code here
```

### Tradeoffs
[Pros and cons of proposed fix]

### Additional Recommendations
[Testing, observability, or DevOps suggestions]
```

---

## Final Repository Report

At the end of the audit, provide:

1. **Scores (out of 10)**:
   * Security Score
   * Production Readiness Score
   * Scalability Score
   * Reliability Score
   * Maintainability Score
   * AI Safety Score (if applicable)
2. **Top Critical Risks**: Key priorities.
3. **Refactoring Priorities**: Code improvements.
4. **Deployment Risks**: Operational hazards.
5. **Suggested Tooling**: SAST, DAST, linters, and monitoring recommendations.
6. **Final Verdict**: Select one: `NOT PRODUCTION READY`, `PRODUCTION READY WITH MAJOR FIXES`, `PRODUCTION READY WITH MINOR FIXES`, or `PRODUCTION READY`, with detailed justification.
