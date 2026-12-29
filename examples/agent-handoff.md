# Example agent handoff

Illustrative contract for a documentation review task. This is a portfolio example, not an exported runtime configuration.

```yaml
task_id: example-doc-review
goal: Review a technical document for clarity and consistency
inputs:
  - approved source document
  - editorial standard
constraints:
  - preserve technical meaning
  - flag unsupported claims
  - do not publish changes
approval_tier: draft
output:
  - proposed edits
  - rationale
  - unresolved technical questions
status: proposed
```

## Acceptance criteria

The output separates factual corrections from stylistic edits, identifies unresolved questions, and leaves publication to an authorized reviewer.
