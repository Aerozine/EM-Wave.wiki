---
title: Law
---



# Amdahl's Law and Gustafson's Law

## Amdahl's Law

Amdahl's Law describes the **theoretical speedup** of a program when part of it is parallelized. It highlights the **limitation of parallel computing** due to the serial portion of the workload.

**Formula:**

$$
S(N) = \frac{1}{(1 - P) + \frac{P}{N}}
$$

Where:  
- $S(N)$ = speedup using $N$ processors  
- $P$ = fraction of the program that can be parallelized  
- $1-P$ = fraction that remains serial

**Key Insight:**  
Even with infinite processors, the **maximum speedup is limited by the serial portion**:

$$
S_\text{max} = \frac{1}{1 - P}
$$

This shows that programs with significant serial sections cannot scale indefinitely.

---

## Gustafson's Law

Gustafson's Law provides a **more optimistic view** by assuming that the **problem size scales with the number of processors**, rather than keeping it fixed.

**Formula:**

$$
S(N) = N - (1 - P) \cdot (N - 1)
$$

Where:  
- $S(N)$ = scaled speedup using $N$ processors  
- $P$ = parallel fraction of the workload

**Key Insight:**  
- By increasing the problem size with more processors, the **parallel portion dominates**, and the effect of the serial fraction diminishes.
- This explains why **large-scale HPC applications can achieve near-linear speedup** despite some serial sections.

# Little’s law:
 Concurrency = Bandwidth x Latency

 