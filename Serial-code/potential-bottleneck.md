# Evaluation of Cache Bottlenecks in Serial FDTD Code

## 1. Introduction

The CPU cache hierarchy is not efficiently exploited. In this analysis, we investigate the impact of **loop ordering** on cache utilization and overall performance.

---

## 2. Original Implementation

The `GET` and `SET` macros access data stored in a **1D array in row-major order**, where $i$ corresponds to the column index and $j$ to the row index:

```c
#define GET(data, i, j) ((data)->values[(data)->nx * (j) + (i)])
#define SET(data, i, j, val) ((data)->values[(data)->nx * (j) + (i)] = (val))

The original update loops are structured as:

// Update hx
for (int i = 0; i < nx; i++) {
  for (int j = 0; j < ny - 1; j++) {
    double hx_ij = GET(&hx, i, j) - chy * (GET(&ez, i, j + 1) - GET(&ez, i, j));
    SET(&hx, i, j, hx_ij);
  }
}

// Update hy
for (int i = 0; i < nx - 1; i++) {
  for (int j = 0; j < ny; j++) {
    double hy_ij = GET(&hy, i, j) + chx * (GET(&ez, i + 1, j) - GET(&ez, i, j));
    SET(&hy, i, j, hy_ij);
  }
}

// Update ez
for (int i = 1; i < nx - 1; i++) {
  for (int j = 1; j < ny - 1; j++) {
    double ez_ij = GET(&ez, i, j) +
                   cex * (GET(&hy, i, j) - GET(&hy, i - 1, j)) -
                   cey * (GET(&hx, i, j) - GET(&hx, i, j - 1));
    SET(&ez, i, j, ez_ij);
  }
}
```
## 2. Original Implementation and Cache Analysis

The `GET` and `SET` macros access data stored in a **1D array in row-major order**, where $i$ corresponds to the column index and $j$ to the row index:

```c
#define GET(data, i, j) ((data)->values[(data)->nx * (j) + (i)])
#define SET(data, i, j, val) ((data)->values[(data)->nx * (j) + (i)] = (val))
```

## Optimized Implementation

By swapping the loops (iterating $j$ in the outer loop and $i$ in the inner loop), we improve memory access patterns:
```c
// Optimized hx update
for (int j = 0; j < ny - 1; j++) {
  for (int i = 0; i < nx; i++) {
    double hx_ij = GET(&hx, i, j) - chy * (GET(&ez, i, j + 1) - GET(&ez, i, j));
    SET(&hx, i, j, hx_ij);
  }
}
```
| Implementation | Run 1   | Run 2   | Run 3   | Mean (MUpdates/s) | Variance |
| -------------- | ------- | ------- | ------- | ----------------- | -------- |
| **Before**     | 174.761 | 157.150 | 171.373 | 167.76            | 58.21    |
| **After**      | 461.834 | 474.535 | 476.770 | 471.04            | 43.27    |


 Swapping the loops leads to a ~2.8× increase in performance.

Variance is slightly reduced, indicating more consistent memory access patterns.


Variance is slightly reduced, indicating more consistent memory access patterns.

> **Reminder:** This is an extrapolation; actual performance may differ due to **cache misses**, **TLB effects**, or **vectorization limits**.  
> ![Extrapolating comic](https://imgs.xkcd.com/comics/extrapolating.png)  
> *Source: XKCD "Extrapolating"*