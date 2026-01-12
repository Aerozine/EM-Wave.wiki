# HPC Project Documentation - Overview

## 1. [Potential bottlenecks](https://gitlab.uliege.be/Quentin.Binstok/HPC-EM-wave-propagation/-/wikis/Serial-code/potential-bottleneck)  
Analyzes **cache bottlenecks** in the serial 2D FDTD code.  
Shows that **loop ordering** strongly affects memory access patterns and performance, with an ~2.8× speedup after optimization.  


## 2. [stability_analysis](https://gitlab.uliege.be/Quentin.Binstok/HPC-EM-wave-propagation/-/wikis/Serial-code/Arithmetic-intensity)  
Performs a **CFL/stability analysis** for the 2D FDTD scheme using von Neumann analysis.  
Verifies experimentally that the scheme is stable for $S_c < 1$, marginally stable at $S_c = 1$, and unstable for $S_c > 1$.  


## 3. [Arithmetic Intensity](https://gitlab.uliege.be/Quentin.Binstok/HPC-EM-wave-propagation/-/wikis/Serial-code/experimental-stability-study)
Calculates the **arithmetic intensity** of the FDTD solver.  
Shows the code is **memory-bound** (AI ≈ 0.107 FLOPs/Byte) and estimates achievable performance using the **Roofline model**.  


