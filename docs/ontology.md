# Domain Ontology

The domain ontology for Prismarium lives in the `prismarium` server repo and is shared by both repos.

**Do not duplicate it here.** Read the source directly:

```
../prismarium-server/docs/dev/ontology.md          ← entity map, mechanics, axioms, not-yet-implemented
../prismarium-server/docs/dev/concepts/<entity>.md  ← one file per concept (Stream, Source, Note, ZoteroItem, …)
```

On GitHub: `Prismarium/prismarium-server/docs/dev/ontology.md`

## Why it lives in prismarium, not here

The ontology is grounded in the server's Pydantic models. When a model changes, the ontology
should be updated in the same commit. Keeping them in the same repo enforces that discipline.

prismarium-desktop consumes the ontology but does not define it.
