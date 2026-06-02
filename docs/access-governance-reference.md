# Lakehouse Access Governance — Reference Architecture

> **Scope &amp; sourcing note.** This is a **generic, illustrative reference** synthesised from publicly
> available product documentation and general governance research. It contains **no organisation-specific
> implementation detail** — no internal group-naming conventions, environment inventories, catalogue or
> role counts, control-mapping tables, or proprietary architecture. Identifiers such as `<domain>` and
> `<schema>` are placeholders. The purpose is to demonstrate a way of *thinking* about access governance,
> not to publish any organisation's design.

---

## Table of contents

1. [Executive summary](#1-executive-summary)
2. [The three pillars of access control](#2-the-three-pillars-of-access-control)
3. [Workspace catalog binding](#3-workspace-catalog-binding)
4. [RBAC — role-based access control](#4-rbac--role-based-access-control)
5. [ABAC — attribute-based access control](#5-abac--attribute-based-access-control)
6. [Tag model and catalogue layout](#6-tag-model-and-catalogue-layout)
7. [Row-level security (RLS)](#7-row-level-security-rls)
8. [Column-level security (CLS)](#8-column-level-security-cls)
9. [Service principals](#9-service-principals)
10. [Audit and monitoring](#10-audit-and-monitoring)
11. [Decision matrix](#11-decision-matrix)
12. [Implementation checklist](#12-implementation-checklist)

---

## 1. Executive summary

As a data lakehouse grows to many catalogues and many principals, access management governed by ad-hoc,
individually-granted permissions becomes both unmanageable and unauditable. The remedy is to express
access as **policy that scales**: roles and attributes that capture intent, are evaluated consistently,
and are logged for review.

This reference describes a layered model that combines three complementary controls — workspace binding,
role-based access control, and attribute-based access control — and shows how row-level and column-level
security, service-principal management, and audit fit on top. It is platform-shaped around a modern
catalogue/schema/table governance layer (such as Unity Catalog) but the principles are portable.

---

## 2. The three pillars of access control

| Pillar | The question it answers | Granularity |
|---|---|---|
| **Workspace catalog binding** | Which workspaces can even *see* which catalogues? | Coarse — outer boundary |
| **RBAC (role-based)** | What can a given role *do* once it has access? | Medium — privileges per role |
| **ABAC (attribute-based)** | Under what *conditions* is access allowed, based on data tags and principal attributes? | Fine — conditional, tag-driven |

The pillars layer rather than compete. Binding sets the perimeter, RBAC grants coarse privileges to
roles, and ABAC adds fine-grained conditions on top — for example, allowing a role to read a schema only
when the data's sensitivity tag and the principal's clearance attribute are compatible.

```mermaid
flowchart TD
    Binding["1 · Workspace binding<br/>(which workspaces see which catalogues)"]
    RBAC["2 · RBAC<br/>(what a role can do)"]
    ABAC["3 · ABAC<br/>(conditions: data tags × principal attributes)"]
    RLS["Row-level security"]
    CLS["Column-level security"]
    Audit["Audit &amp; monitoring"]

    Binding --> RBAC --> ABAC
    ABAC --> RLS
    ABAC --> CLS
    RLS --> Audit
    CLS --> Audit
```

---

## 3. Workspace catalog binding

Binding is the outermost control: it determines which workspaces are permitted to access which
catalogues at all. Used well, it isolates environments (for example keeping production catalogues
invisible to development workspaces) and shrinks the surface area before any finer control applies.

**Pattern:** bind production catalogues only to production workspaces; bind shared/reference catalogues
broadly; treat binding as the first gate, not the only one.

---

## 4. RBAC — role-based access control

Roles express *what a class of user can do*. Privileges (e.g. `SELECT`, `MODIFY`, `USE SCHEMA`) are
granted to roles, and principals receive access by membership of a role rather than by individual grant.

**Principles**
- Grant to groups/roles, never to individuals — individual grants do not scale and are hard to audit.
- Keep a small, deliberate set of roles with clear intent rather than many overlapping ones.
- Use membership-test functions to keep policies readable, e.g. checking whether the current principal
  belongs to a named group.

```sql
-- Illustrative: a membership-gated view
CREATE VIEW <domain>.<schema>.curated_v AS
SELECT *
FROM <domain>.<schema>.curated
WHERE IS_ACCOUNT_GROUP_MEMBER('<role-group-name>');
```

---

## 5. ABAC — attribute-based access control

ABAC evaluates access against **attributes** — tags on the data and attributes on the principal — rather
than enumerating grants. This is what lets governance scale across many catalogues: a single policy can
cover all data carrying a given tag.

```sql
-- Illustrative: restrict tag-marked sensitive data to suitably-cleared principals
CREATE POLICY sensitive_access_policy
ON SCHEMA <domain>.<schema>
FOR SELECT
WHEN SCHEMA_TAGS().sensitivity = 'high'
THEN CURRENT_USER_TAGS().clearance_level = 'high';

-- Illustrative: keep principals within their own environment
CREATE POLICY environment_isolation
ON CATALOG <domain>
FOR ALL
THEN CURRENT_USER_TAGS().environment = CATALOG_TAGS().environment
   OR CURRENT_USER_TAGS().role = 'platform_admin';
```

**Adoption tip:** start coarse (catalogue/schema-level ABAC) and only move to table-level once the tag
taxonomy is stable. Coarse policies are easier to reason about and audit.

---

## 6. Tag model and catalogue layout

A consistent **attribute taxonomy** is the foundation everything else relies on. Define a small set of
tags applied uniformly across environments, for example:

| Tag | Example values | Purpose |
|---|---|---|
| `environment` | `dev`, `stg`, `prd` | Isolation and policy scoping |
| `sensitivity` | `public`, `internal`, `high` | Drives ABAC, RLS, CLS |
| `domain` | `<business-domain>` | Ownership and discoverability |
| `pii` | `true`, `false` | Triggers masking on read |

Apply tags at catalogue and schema level first; inherit downward where the platform supports it. Automate
tag assignment (infrastructure-as-code or SDK) so the taxonomy stays consistent at scale rather than
drifting through manual edits.

---

## 7. Row-level security (RLS)

RLS filters *which rows* a principal sees, based on their attributes. It is typically implemented as a
row filter or a security view that compares a row's attribute to the querying principal's attribute.

```sql
-- Illustrative: a region-scoped row filter
CREATE FUNCTION <domain>.<schema>.region_filter(region STRING)
RETURN IS_ACCOUNT_GROUP_MEMBER('<global-reader-group>')
    OR region = CURRENT_USER_TAGS().region;

ALTER TABLE <domain>.<schema>.transactions
SET ROW FILTER <domain>.<schema>.region_filter ON (region);
```

---

## 8. Column-level security (CLS)

CLS masks *which column values* a principal sees. Sensitive and high-risk columns are masked unless the
principal carries the required clearance.

```sql
-- Illustrative: mask a PII column unless the principal is cleared
CREATE FUNCTION <domain>.<schema>.mask_email(email STRING)
RETURN CASE
  WHEN CURRENT_USER_TAGS().clearance_level = 'high' THEN email
  ELSE '***masked***'
END;

ALTER TABLE <domain>.<schema>.customers
ALTER COLUMN email SET MASK <domain>.<schema>.mask_email;
```

Pair CLS with the `pii` tag from the tag model so masking is driven by classification rather than by
remembering to mask each column individually.

---

## 9. Service principals

Automated workloads need access too, and they should be governed the same way as people — by attribute,
not by broad standing grants.

```sql
-- Illustrative: attribute a service principal, then gate access by those attributes
ALTER SERVICE PRINCIPAL '<workload-name>' SET TAGS (
  'purpose'     = 'ml_inference',
  'environment' = 'production',
  'data_scope'  = 'approved_datasets'
);

GRANT SELECT ON CATALOG <domain>
TO '<workload-name>'
WHERE SERVICE_PRINCIPAL_TAGS().environment = 'production';
```

Scope service principals tightly, attribute them explicitly, and review them on the same cadence as human
access.

---

## 10. Audit and monitoring

Governance is only credible if it is observable. Query the platform's access logs to understand real
access patterns and to surface problems early.

```sql
-- Illustrative: recent access by principal
SELECT user_identity.email, request_params.catalog_name,
       request_params.schema_name, event_time
FROM system.access.audit
WHERE action_name IN ('getTable','getSchema','getCatalog')
  AND event_date >= current_date() - 7;

-- Illustrative: denied-access attempts (policy too tight, or genuine probing)
SELECT user_identity.email, response.status_code, request_params
FROM system.access.audit
WHERE response.status_code = 'PERMISSION_DENIED'
  AND event_date >= current_date() - 1;
```

Track at minimum: access by principal and object, denied-access patterns, and policy-coverage gaps
(objects with no governing policy).

---

## 11. Decision matrix

| If you need to… | Reach for |
|---|---|
| Stop a workspace seeing a catalogue at all | Workspace binding |
| Give a class of user a set of privileges | RBAC |
| Allow access only under data/principal conditions | ABAC |
| Hide whole rows from some principals | RLS |
| Mask sensitive values within visible rows | CLS |
| Govern an automated workload | Service principal + ABAC |
| Prove who accessed what, and catch gaps | Audit &amp; monitoring |

---

## 12. Implementation checklist

- [ ] Define the tag taxonomy and apply it consistently across environments.
- [ ] Bind catalogues to workspaces; isolate production.
- [ ] Grant privileges to roles/groups only — never to individuals.
- [ ] Start ABAC coarse (catalogue/schema), tighten to table-level once tags are stable.
- [ ] Apply RLS where row scoping is needed; drive it from principal attributes.
- [ ] Apply CLS to PII/high-risk columns; drive it from the `pii` / `sensitivity` tags.
- [ ] Attribute and tightly scope every service principal.
- [ ] Stand up audit queries for access patterns, denials, and policy gaps.
- [ ] Automate tag and attribute assignment so the model does not drift.

> Generic and illustrative throughout — see the scope note at the top. Australian English.
