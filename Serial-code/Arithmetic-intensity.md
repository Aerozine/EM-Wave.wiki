---
title: Arithmetic intensity
---


The analysis can be performed using LIKWID
with the command `likwid-perfctr -C 0-3 -g FLOPS_DP ./hpc_project `
Or directly by looking inside the solver
The principal work at each iteration is the following:

```c
    // update hx and hy
    double chy = sim_params->dt / (sim_params->dy * phys_params->mu);
    for (int j = 0; j < sim_params->ny - 1; j++) {
      for (int i = 0; i < sim_params->nx; i++) {
        double hx_ij =
            GET(&hx, i, j) - chy * (GET(&ez, i, j + 1) - GET(&ez, i, j));
        SET(&hx, i, j, hx_ij);
      }
    }
    double chx = sim_params->dt / (sim_params->dx * phys_params->mu);
    for (int j = 0; j < sim_params->ny; j++) {
      for (int i = 0; i < sim_params->nx - 1; i++) {
        double hy_ij =
            GET(&hy, i, j) + chx * (GET(&ez, i + 1, j) - GET(&ez, i, j));
        SET(&hy, i, j, hy_ij);
      }
    }

    // update ez
    double cex = sim_params->dt / (sim_params->dx * phys_params->eps),
           cey = sim_params->dt / (sim_params->dy * phys_params->eps);
    for (int j = 1; j < sim_params->ny - 1; j++) {
      for (int i = 1; i < sim_params->nx - 1; i++) {
        double ez_ij = GET(&ez, i, j) +
                       cex * (GET(&hy, i, j) - GET(&hy, i - 1, j)) -
                       cey * (GET(&hx, i, j) - GET(&hx, i, j - 1));
        SET(&ez, i, j, ez_ij);
      }
    }
```
We clearly see that for each variable `SET` there between 3-5 `GET` who correspond to a read value.There is a dozen of arithmetic operation per set.
The problem is then clearly memory-bound.

## FLOP per time step

| Update Loop | FLOPs per Point | Grid Points (Approx.) | FLOPs per Time Step |
|------------|----------------|------------------------|---------------------|
| `hx` update | 3 | `nx × ny` | `3 × nx × ny` |
| `hy` update | 3 | `nx × ny` | `3 × nx × ny` |
| `ez` update | 6 | `nx × ny` | `6 × nx × ny` |
| **Total per time step** | **12** | `nx × ny` | **`12 × nx × ny`** |
| **Total (nt steps)** | — | — | **`12 × nx × ny × nt`** |

## Memory access per time step

| Update Loop | Reads | Writes | Bytes per Point | Grid Points (Approx.) | Bytes per Time Step |
|------------|-------|--------|------------------|------------------------|---------------------|
| `hx` update | 3 | 1 | `4 × 8 = 32` bytes | `nx × ny` | `32 × nx × ny` |
| `hy` update | 3 | 1 | `4 × 8 = 32` bytes | `nx × ny` | `32 × nx × ny` |
| `ez` update | 5 | 1 | `6 × 8 = 48` bytes | `nx × ny` | `48 × nx × ny` |
| **Total per time step** | — | — | — | `nx × ny` | **`112 × nx × ny` bytes** |
| **Total (nt steps)** | — | — | — | — |  **`12 × nx × ny × nt`** |


##  Calculate Arithmetic Intensity

$$ \mathrm{AI}
= \frac{\text{FLOPs}}{\text{Bytes}}
= \frac{12 \times nx \times ny}{112 \times nx \times ny}
= \frac{12}{112}
= \frac{3}{28}
\approx 0.107 \;\text{FLOPs/Byte}
$$



### Peak Machine Capabilities

- Memory bandwidth:

$$
B_{\max} = 200 \;\text{GB/s}
$$

- Peak compute throughput:

$$
P_{\max} = 2.8 \;\text{TFLOPs/s} = 2800 \;\text{GFLOPs/s}
$$

---

### Bandwidth-Limited Performance

$$
P_{\text{mem}} = AI \times B_{\max}
= 0.107 \times 200
\approx 21.4 \;\text{GFLOPs/s}
$$

---

### Achievable Performance (Roofline Model)

$$
P_{\text{achievable}} = \min\left(P_{\max},\; P_{\text{mem}}\right)
= \min\left(2800,\; 21.4\right)
= 21.4 \;\text{GFLOPs/s}
$$

$$
\text{FLOPs per update} = 12
\quad\text{(per grid point per time step)}
$$

$$
\text{Updates/s}
= \frac{21.4 \times 10^{9}\;\text{FLOPs/s}}{12\;\text{FLOPs/update}}
= 1.78 \times 10^{9}\;\text{updates/s}
$$

$$
\boxed{
\text{Performance} \;\approx\; 1.78 \times 10^{9}
\;=\; 1{,}780 \;\text{MUpdates/s}
}
$$