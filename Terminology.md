# Terminology

- **Memory provider** — a component that supplies relevant durable context and accepts durable memory updates under an explicit lifecycle contract.
- **Recall** — bounded retrieval of potentially relevant stored evidence before substantive work.
- **Retain** — durable persistence of a compact reusable delta, not transcript dumping.
- **Readback** — exact post-write observation proving what was durably stored.
- **Active memory** — a durable record eligible for ordinary current recall under its scope and lifecycle policy.
- **Pending memory** — a staged assistant-derived or inferred candidate that is not current fact by default.
- **Superseded** — a record that remains historically valid but has been replaced as current state by later evidence.
- **Abandoned** — a pending candidate that cannot be confirmed or is contradicted.
- **Model-mediated automation** — behavior triggered by model/Skill routing rather than a deterministic host lifecycle callback.
- **Host lifecycle** — runtime callbacks outside ordinary model choice, such as pre-turn recall or post-turn synchronization.
- **Receipt** — machine-readable evidence describing source identity, execution, persistence, verification, and disposition.

Core rule:

```text
relevant != current != true != authoritative
```
