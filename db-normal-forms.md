_from Brave-Leo AI_
# Database Normal Forms Explained

Normal forms are a set of guidelines for structuring relational databases to minimize redundancy and prevent data anomalies (insertion, update, deletion). They build on each other: you generally need to satisfy 1NF before 2NF, 2NF before 3NF, etc.

## The Progressive Normal Forms

### 1NF – First Normal Form
**Rule:** Every column holds a single atomic value; no repeating groups or nested lists in one cell. Each row is uniquely identifiable.

### 2NF – Second Normal Form
**Rule:** Must be in 1NF, and every non-key column must depend on the **entire** primary key (no partial dependency on part of a composite key).

### 3NF – Third Normal Form
**Rule:** Must be in 2NF, and no non-key column may depend on another non-key column (no transitive dependency).

### BCNF – Boyce-Codd Normal Form
**Rule:** A stricter 3NF: for every functional dependency X → Y, X must be a superkey. Differences from 3NF only appear when a table has multiple overlapping candidate keys.

### 4NF – Fourth Normal Form
**Rule:** No multi-valued dependencies between independent sets of values in one table. If two attributes are independently multi-valued for an entity, they belong in separate tables.

### 5NF / Domain-Key Normal Form
**Rule:** The table cannot be losslessly decomposed into smaller tables (5NF); DKNF says all constraints follow from domain and key definitions alone.

## Quick Reference Table

| NF | Prevents | 
|----|----------|
| **1NF** | Atomicity violations, repeating groups | 
| **2NF** | Partial key dependencies | 
| **3NF** | Transitive dependencies | 
| **BCNF** | Non-superkey determinants | 
| **4NF** | Independent multi-valued deps | 
| **5NF/DKNF** | Irreducible join dependencies | 