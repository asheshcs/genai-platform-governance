# GenAI Platform Governance — Reference Architecture

> A vendor-neutral reference architecture for access governance on a modern data lakehouse: how to combine attribute-based and role-based access control with workspace binding, and apply row- and column-level security at scale.

<p>
  <img src="https://img.shields.io/badge/type-reference_architecture-blue?style=flat-square"/>
  <img src="https://img.shields.io/badge/Unity_Catalog-FF3621?style=flat-square&logo=databricks&logoColor=white"/>
  <img src="https://img.shields.io/badge/ABAC_+_RBAC-1F3864?style=flat-square"/>
</p>

> **Scope note.** This repository is a **generic, illustrative reference** drawn from publicly available
> product documentation and general governance research. It deliberately contains **no employer-specific
> implementation detail** — no internal group-naming conventions, catalogue inventories, control mappings,
> or proprietary architecture. It exists to demonstrate governance *thinking*, not to publish any
> organisation's internal design.

---

## Why this exists

As a lakehouse grows to hundreds of catalogues and thousands of principals, ad-hoc grants become
unmanageable and unauditable. Governance has to shift from "who do we grant this to" toward
**policy that scales** — attributes and roles that express intent, evaluated consistently, and logged.

This document captures a coherent model for getting there.

## The three pillars

| Pillar | Question it answers |
|---|---|
| **Workspace catalog binding** | Which workspaces can even *see* which catalogues? |
| **RBAC (role-based)** | What can a given role *do* once it has access? |
| **ABAC (attribute-based)** | Under what *conditions* — based on data tags and principal attributes — is access allowed? |

The model layers them: binding sets the outer boundary, RBAC sets coarse privilege, and ABAC adds
fine-grained, tag-driven conditions on top.

## What the reference covers

- **Tag model and catalogue layout** — a consistent attribute taxonomy across environments.
- **ABAC policy design** — illustrative policies using catalogue/schema tags and principal attributes
  (e.g. restricting tagged sensitive data to suitably-attributed principals).
- **Row-level security (RLS)** — filtering rows by the querying principal's attributes.
- **Column-level security (CLS)** — masking sensitive and high-risk columns by clearance.
- **Service principals** — attribute assignment for automated workloads.
- **Audit &amp; monitoring** — querying access logs and surfacing denied-access patterns and policy gaps.
- **Decision matrix &amp; implementation checklist** — when to reach for which control.

## Illustrative policy (generic)

```sql
-- Illustrative only: restrict tag-marked sensitive data to suitably-cleared principals
CREATE POLICY sensitive_access_policy
ON SCHEMA <generic_domain>.<generic_schema>
FOR SELECT
WHEN SCHEMA_TAGS().sensitivity = 'high'
THEN CURRENT_USER_TAGS().clearance_level = 'high';
```

## What this project demonstrates

- The ability to take fragmented research and turn it into a clear, logically sequenced, decision-ready
  governance reference.
- Fluency across the full access-control surface of a modern lakehouse — binding, RBAC, ABAC, RLS, CLS,
  service principals, and audit.
- A governance-first instinct: scalable policy over manual grants, and auditability as a design goal.

## Contents

```
.
├── README.md
└── docs/
    └── access-governance-reference.md   # the full reference (three pillars, RLS/CLS,
                                          # service principals, audit, decision matrix, checklist)
```

The complete reference — three pillars, tag model, RLS/CLS, service principals, audit, decision matrix
and checklist — is in [`docs/access-governance-reference.md`](docs/access-governance-reference.md).

> Documentation in Australian English. Generic and illustrative throughout — see the scope note above.
