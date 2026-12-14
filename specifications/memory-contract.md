# Memory Contract

Memory records SHOULD include:
- Stable record ID and schema version.
- Memory type: working, episodic, semantic, procedural.
- Content and concise summary.
- Provenance/source and creation/update timestamps.
- Confidence and verification status where applicable.
- Scope/owner/tenant and access policy.
- Sensitivity classification and retention/expiry.
- Supersession, correction, and deletion metadata.

Implementations MUST support access isolation and policy-controlled writes. Conflicting facts require resolution or explicit uncertainty; do not silently overwrite trusted records with unverified model output.
