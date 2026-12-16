# Programming Fundamentals

[← Home](../README.md) · Part A weight: **7.5%**

## Checklist

- [ ] Data types and operators
- [ ] Conditions and loops
- [ ] Functions and the call stack
- [ ] Arrays and strings
- [ ] Pointers and references
- [ ] Memory allocation
- [ ] File I/O

## Quick notes

- Integer division truncates in C++ and Java: `7/2 == 3`. Python `/` gives `3.5`, `//` gives `3`.
- Pass by value copies; pass by reference aliases the original.
- Local variables live on the stack; `new`/`malloc` allocates on the heap.
- `&&` and `||` short-circuit.

## Common traps

- `=` assigns, `==` compares
- Off-by-one errors in `<` versus `<=`
- `i++` returns the old value, `++i` the new one

## Practice

**Q1. What does `int x=5; int y=x++ + 2;` leave in x and y (C++)?**

- A) 5, 7
- B) 6, 7
- C) 6, 8
- D) 5, 8

<details><summary>Answer</summary>

**B.** x++ yields 5 first, so y=7, then x is 6.

</details>

**Q2. How many times does `for(i=1;i<100;i*=2)` run?**

- A) 6
- B) 7
- C) 8
- D) 99

<details><summary>Answer</summary>

**B.** i = 1,2,4,8,16,32,64.

</details>

**Q3. In Python, what is `-7 // 2`?**

- A) -3
- B) -4
- C) -3.5
- D) 3

<details><summary>Answer</summary>

**B.** Floor division rounds toward negative infinity.

</details>

**Q4. Which causes stack overflow most directly?**

- A) A large heap allocation
- B) Recursion with no base case
- C) An unused variable
- D) A closed file

<details><summary>Answer</summary>

**B.** Each call adds a stack frame.

</details>

## Resources

- [Neso Academy](https://www.youtube.com/@nesoacademy)
- [Practice MCQs](https://nsctexam.com/nsct-mcqs/programming/)
- [W3Schools](https://www.w3schools.com/)
