# QC in production planning: industrial sector

V2.0, Nov 2025

## CQM Problem with QUBO Reformulation

An industrial spare parts company produces two types of batteries, A and B.

* Its weekly production must be **at least 30 batteries in total**, and the number of type B batteries **cannot exceed the number of type A batteries by more than 10 units**.

* Each type A battery has a **production cost of 150 euros**, and each type B battery **costs 100 euros**, with a **maximum weekly production budget of 6000 euros**.

* If the company sells everything it produces, with **type A batteries selling for 130 euros** and **type B batteries for 140 euros**,

1. How many batteries of each type should be produced per week to maximize total profit?
2. What is the weekly profit?

<b>Algebraic formulation:</b>

```
- xa, xb: variables for type A and type B batteries

- Objective function: minimize{f(x1, x2)} = -130*x1 - 140*x2
```

* Constraints:

  * xa + xb ≥ 30
  * xb - xa ≤ 10
  * 15*xa + 10*xb ≤ 600  (divided by 10 to reduce the dynamic range)
