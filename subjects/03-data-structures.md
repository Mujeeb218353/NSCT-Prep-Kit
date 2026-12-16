# Data Structures

[← Home](../README.md) · Part A weight: **7.5%**

## Checklist

- [ ] Stacks, queues, linked lists
- [ ] Recursion
- [ ] Sorting and searching
- [ ] Hashing
- [ ] Trees, BSTs, heaps, balanced trees
- [ ] Graphs, BFS, DFS
- [ ] Shortest paths

## Quick notes

| Structure | Access / search | Insert |
| --- | --- | --- |
| Array | O(1) by index, O(n) search | O(n) |
| Linked list | O(n) | O(1) at head |
| Hash table | O(1) average, O(n) worst | O(1) average |
| Balanced BST | O(log n) | O(log n) |
| Heap | O(1) peek min/max | O(log n) |

- Stack is LIFO, queue is FIFO. BFS uses a queue, DFS a stack.
- Inorder traversal of a BST is sorted.

## Common traps

- A plain BST can degrade to O(n)
- Binary search needs sorted data
- Dijkstra fails with negative edges

## Practice

**Q1. Push 1, 2, 3, pop, push 4, pop, pop. What was popped last?**

- A) 1
- B) 2
- C) 3
- D) 4

<details><summary>Answer</summary>

**B.** Pops give 3, 4, then 2.

</details>

**Q2. BST insert order 50, 30, 70, 20, 40. Inorder is:**

- A) 50 30 20 40 70
- B) 20 30 40 50 70
- C) 20 40 30 70 50
- D) 70 50 40 30 20

<details><summary>Answer</summary>

**B.** Inorder of a BST is ascending.

</details>

**Q3. Which finds shortest paths in an unweighted graph?**

- A) DFS
- B) BFS
- C) Heap sort
- D) Union-find

<details><summary>Answer</summary>

**B.** BFS visits by distance level.

</details>

**Q4. Worst case of hash table lookup?**

- A) O(1)
- B) O(log n)
- C) O(n)
- D) O(n²)

<details><summary>Answer</summary>

**C.** All keys may collide.

</details>

## Resources

- [VisuAlgo](https://visualgo.net/)
- [Abdul Bari](https://www.youtube.com/@abdul_bari)
- [Practice MCQs](https://nsctexam.com/nsct-mcqs/dsa/)
