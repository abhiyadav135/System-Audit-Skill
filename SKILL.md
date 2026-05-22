---
name: system-audit
description: Perform a deep file-by-file production-grade system audit, vulnerability analysis, and quality assurance assessment on a repository. Use when conducting security reviews, code audits, checking for vulnerabilities, or evaluating production readiness, architectural safety, and reliability.
---

# System Audit

Perform an elite, adversarial, production-grade audit of any technical system covering security, reliability, scalability, performance, and architecture.

## Quick Start

1. Define the scope of files or components to audit.
2. Review every file line-by-line using the checklist in [REFERENCE.md](REFERENCE.md).
3. Produce a structured issue report for each vulnerability/bug using the format in [REFERENCE.md](REFERENCE.md#review-output-format).
4. Provide a final summary and repository quality score matching the templates in [REFERENCE.md](REFERENCE.md#final-repository-report).

## Workflow

- **Phase 1: Scope & Scan**: Locate all configuration, infrastructure, backend, frontend, and database schema files.
- **Phase 2: Adversarial Audit**: Analyze each file assuming all external inputs are malicious, infrastructure fails, and concurrent threads race.
- **Phase 3: Issue Documenting**: Write structured explanations explaining the issue at both beginner and senior-engineer depth (see [REFERENCE.md](REFERENCE.md#explanation-requirements)).
- **Phase 4: Verification & Score**: Calculate final scores and summarize critical deployment risks.

## Detailed Guidelines

- Audit Checklist & Severity Definitions: See [REFERENCE.md](REFERENCE.md)
- Issue Reporting Template: See [REFERENCE.md](REFERENCE.md#review-output-format)
- Audit Report Examples: See [EXAMPLES.md](EXAMPLES.md)
