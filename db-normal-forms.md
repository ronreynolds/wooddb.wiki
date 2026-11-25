_from Brave-Leo AI_
# Database Normal Forms Explained

Normal forms are a set of guidelines for structuring relational databases to minimize redundancy and prevent data anomalies (insertion, update, deletion). They build on each other: you generally need to satisfy 1NF before 2NF, 2NF before 3NF, etc.

## The Progressive Normal Forms

### 1NF – First Normal Form
**Rule:** Every column holds a single atomic value; no repeating groups or nested lists in one cell. Each row is uniquely identifiable.

> **Your schema:** ✅ **Satisfied.** You store `common_name_alt` as JSON rather than comma-separated strings, and properties are split into separate rows in `species_properties` instead of one row with columns like `sg_wooddb`, `sg_usfs`, etc.

### 2NF – Second Normal Form
**Rule:** Must be in 1NF, and every non-key column must depend on the **entire** primary key (no partial dependency on part of a composite key).

> **Your schema:** ✅ **Satisfied trivially** because all tables use a single-column surrogate PK (`id`). Partial dependencies only arise with composite keys — if you had keyed `species_properties` on `(species_id, property_type)`, storing `source_name` there would still be fine, but storing `genus` would violate 2NF since it depends only on `species_id`.

### 3NF – Third Normal Form
**Rule:** Must be in 2NF, and no non-key column may depend on another non-key column (no transitive dependency).

> **Your schema:** ⚠️ **Mostly satisfied**, with one deliberate exception: `species_properties.source_url` transitively depends on `source_name` (the URL is determined by *which source*, not by the measurement itself). A purist 3NF design would extract a `sources(id, name, url)` lookup table and reference it by FK. This is a common, pragmatic denormalization when sources are few and rarely change — just be aware that updating WoodDatabase's domain means touching many rows.

### BCNF – Boyce-Codd Normal Form
**Rule:** A stricter 3NF: for every functional dependency X → Y, X must be a superkey. Differences from 3NF only appear when a table has multiple overlapping candidate keys.

> **Your schema:** ✅ **Effectively satisfied.** Rarely a practical concern in schemas like yours; mainly matters in complex junction tables where determinants aren't keys.

### 4NF – Fourth Normal Form
**Rule:** No multi-valued dependencies between independent sets of values in one table. If two attributes are independently multi-valued for an entity, they belong in separate tables.

> **Your schema:** ✅ **Satisfied.** Splitting `species_properties`, `species_images`, and `species_resources` into separate child tables is exactly what avoids the classic 4NF violation of cramming independent multi-valued facts into one wide row.

### 5NF / Domain-Key Normal Form
**Rule:** The table cannot be losslessly decomposed into smaller tables (5NF); DKNF says all constraints follow from domain and key definitions alone.

> **Your schema:** ✅ **In practice.** These are largely academic; reaching them requires formal constraint theory beyond typical application needs.

## Quick Reference Table

| NF | Prevents | Your Schema Status |
|----|----------|-------------------|
| **1NF** | Atomicity violations, repeating groups | ✅ Clean |
| **2NF** | Partial key dependencies | ✅ N/A (surrogate PKs) |
| **3NF** | Transitive dependencies | ⚠️ `source_url` ↔ `source_name` |
| **BCNF** | Non-superkey determinants | ✅ Fine |
| **4NF** | Independent multi-valued deps | ✅ Handled by child tables |
| **5NF/DKNF** | Irreducible join dependencies | ✅ Academic concern |

## Practical Note

Normalization isn't binary good/bad — it's a tradeoff against query complexity and performance. Two spots in your design intentionally bend the rules:

1.  **Generated columns** (`genus_lower`) duplicate data for search speed — a controlled denormalization.
2.  **EAV-style `species_properties`** normalizes beautifully but makes "pivot" queries (one row per species with SG + Janka side by side) require self-joins or conditional aggregation.

For a read-heavy reference app like yours, **3NF-with-pragmatic-exceptions** is the sweet spot. Going further risks join overhead without real integrity gains.