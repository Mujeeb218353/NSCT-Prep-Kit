# Database Systems

[← Home](../README.md) · Part A weight: **7.5%**

## Checklist

- [ ] Three-level architecture
- [ ] Keys and relational model
- [ ] Relational algebra
- [ ] ER diagrams
- [ ] Functional dependencies and normal forms
- [ ] SQL joins and grouping
- [ ] Transactions, concurrency, recovery
- [ ] Indexes and NoSQL

## Quick notes

- 1NF: atomic values. 2NF: no partial dependency. 3NF: no transitive dependency. BCNF: every determinant is a superkey.
- `WHERE` filters rows before grouping; `HAVING` filters groups.
- ACID: atomicity, consistency, isolation, durability.
- Selection (σ) picks rows; projection (π) picks columns.

## Common traps

- `NULL = NULL` is not true; use `IS NULL`
- `COUNT(col)` skips NULLs, `COUNT(*)` does not
- A primary key cannot be NULL

## Practice

**Q1. R(A,B,C) with A→B, B→C and key A violates:**

- A) 1NF
- B) 2NF
- C) 3NF
- D) Nothing

<details><summary>Answer</summary>

**C.** C depends transitively on A.

</details>

**Q2. A LEFT JOIN returns:**

- A) Only matches
- B) All left rows, NULLs where unmatched
- C) All right rows
- D) A Cartesian product

<details><summary>Answer</summary>

**B.** Unmatched right columns are NULL.

</details>

**Q3. Which filters on `COUNT(*) > 5`?**

- A) WHERE
- B) HAVING
- C) ORDER BY
- D) DISTINCT

<details><summary>Answer</summary>

**B.** Aggregates are filtered after grouping.

</details>

**Q4. Which ACID property keeps committed data after a crash?**

- A) Atomicity
- B) Consistency
- C) Isolation
- D) Durability

<details><summary>Answer</summary>

**D.** That is durability.

</details>

## Resources

- [SQLZoo](https://sqlzoo.net/)
- [Gate Smashers](https://www.youtube.com/@GateSmashers)
- [Practice MCQs](https://nsctexam.com/nsct-mcqs/databases/)
