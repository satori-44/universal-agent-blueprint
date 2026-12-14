# Agent Contract

A concrete agent manifest SHOULD express at least:

```yaml
schema_version: "1"
id: example-agent
name: Example Agent
mission: "A concise, testable purpose"
mode: integration # standalone | integration
autonomy: supervised # reactive | assisted | supervised | bounded_autonomous | scheduled
inputs:
  - name: request
    type: string
outputs:
  - name: result
    type: object
success_criteria:
  - "Explicit measurable acceptance condition"
capabilities:
  tools: []
  skills: []
knowledge:
  sources: []
  retrieval: disabled
memory:
  enabled: false
  types: []
policy:
  approval_required_for: [external_write, destructive, financial]
  max_steps: 12
  max_tool_calls: 20
  timeout_seconds: 300
  budget: null
workspace:
  root: ./agents/example-agent
  shared_resources: []
evaluation:
  cases: []
```

The manifest is illustrative. Implementations MUST validate their own schema and MUST NOT assume this YAML is executable configuration without an adapter.
