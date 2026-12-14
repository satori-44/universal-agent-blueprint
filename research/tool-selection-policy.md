# Tool selection policy

## Decision rubric

Score each candidate 1–5 against weighted criteria appropriate to the task:

| Criterion | Suggested weight |
|---|---:|
| Capability fit and correctness | 25% |
| Security, privacy, and permission model | 20% |
| Compatibility and portability | 15% |
| Maintenance and release health | 10% |
| License and commercial suitability | 10% |
| Operational simplicity | 10% |
| Performance, latency, and cost | 10% |

Weights MAY change for regulated, offline, latency-sensitive, or low-budget environments. A critical security or licensing failure is a disqualifier regardless of score.

## Evidence hierarchy

1. Official docs, source code, release notes, security advisories, license.
2. Reproducible independent benchmarks and technical evaluations.
3. Production case studies with stated constraints.
4. Community reports and curated catalogues as discovery signals.

## Decision record

For each adopted dependency record: purpose, version, official URL, repository URL, license, last verified date, constraints, alternatives, why selected, deployment model, and exit/migration path.
