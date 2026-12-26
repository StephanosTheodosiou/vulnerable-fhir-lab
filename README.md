# Vulnerable FHIR Lab

A small FHIR-style healthcare API with planted vulnerabilities based on the
OWASP API Security Top 10, built to practise finding, exploiting, reporting
and fixing security bugs, and to test security tooling against them.

Companion project: [fhir-security-scanner](https://github.com/StephanosTheodosiou/fhir-security-scanner)

## Stack

ASP.NET Core Web API · Angular · PostgreSQL · Docker · Kubernetes (kind) · Argo CD

## Planned vulnerabilities

| #   | Vulnerability                                   | OWASP API Top 10 |
| --- | ----------------------------------------------- | ---------------- |
| 1   | Broken object-level authorization (BOLA / IDOR) | API1             |
| 2   | Broken function-level authorization             | API5             |
| 3   | Mass assignment                                 | API3             |
| 4   | JWT validation flaws                            | API2             |
| 5   | SQL injection                                   | (Injection)      |
| 6   | Stored XSS / insecure file upload               | (Web)            |

## Branches

- `vulnerable`: the app with the planted bugs
- `fixed`: the same app with each issue remediated and tested

## Repository layout

- `api/`: ASP.NET Core API
- `web/`: Angular frontend
- `deploy/`: Docker, Kubernetes manifests, Argo CD
- `reports/`: one pentest-style report per finding (CVSS, steps, impact, root cause, fix)

## Status

🚧 In progress: design and scaffolding (January 2027).
