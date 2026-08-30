# Experiment traceability

Every meaningful research change should remain causally readable later.

```text
Issue
  ↓
commit (refs #N)
  ↓
workflow run / bounded probe
  ↓
artifact + receipt
  ↓
verification
  ↓
ACCEPTED | REJECTED | INCONCLUSIVE | VERIFYING
```

## Commit references

Use:

```text
refs #N
```

while research continues.

Use closing references such as `closes #N` only when the research question actually reaches its final disposition.

For Wiki commits, use an explicit cross-repository reference when useful:

```text
refs TeaShaman-cyber/theseus-memory-provider-lab#1
```

## Authority boundary

- Git repository: versioned research authority.
- Issues: research intent and causal ledger.
- Actions/probes: execution evidence.
- Receipts: provenance and verification evidence.
- Project: workflow coordination view.
- Wiki: human navigation and explanation.

The Wiki does not replace canonical repository records.
