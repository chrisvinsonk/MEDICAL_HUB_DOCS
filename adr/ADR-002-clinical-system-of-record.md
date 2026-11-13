# ADR-002: PostgreSQL as Clinical System of Record

- Status: Proposed
- Decision: PostgreSQL is the primary relational store. Use service-owned schemas and database roles in one instance initially. Consider pgvector after MVP.

## Rationale
Relational integrity suits patient, case, encounter and clinical record relationships. PostgreSQL also provides JSON support, full-text search and a future vector extension path.

## Consequences
- Each service owns its schema and migrations.
- No service uses superuser credentials.
- Cross-service references are validated through contracts.
- Vector data remains derived and rebuildable.
- Separate database instances can be introduced later if isolation or operational needs justify it.
