# Memory provider contract

The current research target is a provider contract that keeps semantic policy separate from backend identity and persistence mechanics.

## Minimal operations

```text
memory_recall(query, limit)
memory_retain(delta, source_class, provenance)
memory_readback(transaction_id | record_id)
memory_reconcile(...)   # optional but valuable
```

## Skill responsibilities

The Skill decides:

- whether recall is useful for the current non-trivial turn;
- which recalled evidence matters;
- whether a durable delta emerged;
- the semantic source class and provenance.

## Backend responsibilities

The provider backend decides:

- authenticated user identity;
- namespace/project scope;
- transaction and idempotency identity;
- durable persistence;
- exact readback;
- indexing and privacy enforcement.

## Source-aware retain

```text
USER_ASSERTED           -> ACTIVE after durable readback
EXTERNAL_VERIFIED       -> ACTIVE after durable readback
USER_APPROVED_DECISION  -> ACTIVE after durable readback
ASSISTANT_DERIVED       -> PENDING
INFERRED_PREFERENCE     -> PENDING
```

A pending candidate is not current fact merely because a write call succeeded.

See the canonical proposal in the main repository:
[Provider App Contract v0](https://github.com/TeaShaman-cyber/theseus-memory-provider-lab/blob/main/experiments/001-D-provider-adapter-fit/provider-contract-v0.md).
