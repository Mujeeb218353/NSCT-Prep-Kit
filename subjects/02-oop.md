# Object Oriented Programming

[← Home](../README.md) · Part A weight: **7.5%**

## Checklist

- [ ] Classes, objects, constructors, destructors
- [ ] Encapsulation and abstraction
- [ ] Overloading and overriding
- [ ] Composition versus aggregation
- [ ] Inheritance
- [ ] Polymorphism and interfaces
- [ ] Templates, STL, exceptions

## Quick notes

- Overloading: same name, different parameters, resolved at compile time.
- Overriding: subclass redefines a method; dynamic dispatch (C++ needs `virtual`).
- Composition: the part dies with the whole. Aggregation: the part can outlive it.
- An abstract class cannot be instantiated.

## Common traps

- C++ methods are not virtual by default
- Java has no multiple class inheritance
- Private members exist in subclasses but are not directly accessible

## Practice

**Q1. `Base* p = new Derived(); p->show();` with a non-virtual `show` calls:**

- A) Derived::show
- B) Base::show
- C) Both
- D) Nothing

<details><summary>Answer</summary>

**B.** Without `virtual`, the pointer's static type decides.

</details>

**Q2. A car and its engine that cannot exist without it is:**

- A) Aggregation
- B) Composition
- C) Association only
- D) Inheritance

<details><summary>Answer</summary>

**B.** The part's lifetime is tied to the whole.

</details>

**Q3. Which is resolved at run time?**

- A) Method overloading
- B) Operator overloading
- C) Virtual method call
- D) Template instantiation

<details><summary>Answer</summary>

**C.** Virtual calls use dynamic dispatch.

</details>

**Q4. In C++, construction order for `Derived d;` is:**

- A) Derived then Base
- B) Base then Derived
- C) Random
- D) Only Derived

<details><summary>Answer</summary>

**B.** The base part is built first.

</details>

## Resources

- [cppreference](https://en.cppreference.com/)
- [Refactoring Guru](https://refactoring.guru/)
- [Practice MCQs](https://nsctexam.com/nsct-mcqs/programming/)
