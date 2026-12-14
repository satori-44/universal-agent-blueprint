# Tool and framework selection

The registry is a discovery shortlist, not a dependency manifest. Select by capability and constraints, not popularity.

## Selection sequence

1. Derive required capabilities from the agent's mission.
2. Inspect existing project capabilities and approved vendors.
3. Define hard constraints: language, license, hosting, privacy, latency, budget, offline, scale.
4. Compare at least two plausible options for critical components when practical.
5. Verify official docs, release activity, compatibility, security advisories, license, pricing, and operational burden.
6. Prefer the smallest stack that meets requirements.
7. Isolate vendor/framework code behind portable contracts.
8. Record decision, rejected alternatives, version, and verification date.
9. Add tests proving adapter behavior and failure handling.

## Research quality

Prefer official documentation, source repositories, release notes, security advisories, and license files. Use independent benchmarks as secondary evidence and identify their methodology/date. Do not treat a listicle, stars, or a model-generated comparison as proof of quality.

## Avoid premature dependencies

Start with native language/runtime features where adequate. Add vector databases, graph databases, multi-agent orchestration, browser automation, memory vendors, or workflow engines only when a measured requirement justifies them.
