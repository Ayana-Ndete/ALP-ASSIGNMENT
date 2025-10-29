# Assembly-C-Programming

A collection of small **C** and **x86-64 NASM assembly** programs demonstrating basic programming concepts and C–Assembly integration.

---

## Repository Layout

| File | Description |
|------|--------------|
| **factorial.c** | Factorial in C (iterative) — *Q1* |
| **sum_15_to_25.asm** | Sum of integers 15..25 (incrementing loop) — *Q2* |
| **sum_25_down_to_15.asm** | Sum of integers 25..15 using `dec` (decrementing loop) — *Q3* |
| **main_call_asm.c** | C driver program that calls the assembly factorial — *Q4* |
| **fact_asm.asm** | Assembly implementation of factorial used by the C driver — *Q4* |
| **README.md** | This documentation file |

---

## Q1: Factorial in C
**Source:** `factorial.c`

### Build:
```bash
gcc -O2 -std=c11 -o factorial factorial.c
