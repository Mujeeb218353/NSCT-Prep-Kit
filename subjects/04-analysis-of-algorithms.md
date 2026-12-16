# Analysis of Algorithms

[← Home](../README.md) · Part A weight: **7.5%**

## Checklist

- [ ] Asymptotic notation
- [ ] Recurrences and Master theorem
- [ ] Brute force and divide and conquer
- [ ] Greedy
- [ ] Dynamic programming
- [ ] Graph algorithms
- [ ] String matching
- [ ] P, NP, NP-complete

## Quick notes

- O is an upper bound, Ω a lower bound, Θ both.
- Master theorem for T(n)=aT(n/b)+f(n): compare f(n) with n^(log_b a).
- Merge sort: Θ(n log n) always. Quick sort: average n log n, worst n².
- Greedy works for fractional knapsack; 0/1 knapsack needs DP.

## Common traps

- NP does not mean 'not polynomial'
- Constants and lower terms are dropped
- DP needs overlapping subproblems and optimal substructure

## Practice

**Q1. T(n)=2T(n/2)+n solves to:**

- A) Θ(n)
- B) Θ(n log n)
- C) Θ(n²)
- D) Θ(log n)

<details><summary>Answer</summary>

**B.** Master theorem, balanced case.

</details>

**Q2. T(n)=T(n/2)+1 solves to:**

- A) Θ(1)
- B) Θ(log n)
- C) Θ(n)
- D) Θ(n log n)

<details><summary>Answer</summary>

**B.** This is binary search.

</details>

**Q3. Which is optimal with a greedy approach?**

- A) 0/1 knapsack
- B) Fractional knapsack
- C) Longest common subsequence
- D) Travelling salesman

<details><summary>Answer</summary>

**B.** Take items by value per weight.

</details>

**Q4. Kruskal's algorithm builds a:**

- A) Shortest path tree
- B) Minimum spanning tree
- C) Topological order
- D) Maximum flow

<details><summary>Answer</summary>

**B.** It adds the cheapest edges that make no cycle.

</details>

## Resources

- [Abdul Bari](https://www.youtube.com/@abdul_bari)
- [CP-Algorithms](https://cp-algorithms.com/)
- [Practice MCQs](https://nsctexam.com/nsct-mcqs/dsa/)
