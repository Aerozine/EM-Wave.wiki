<div style="display:flex; gap:10px;">
  <img src="https://hydrazin.eu/3d.gif" width="100">
</div>

# Porting 2D FDTD to 3D: Implementation Changes

## 1. Mathematical Extension

### Field Components
**2D (TMz)**: 3 components
- $E_z$ (scalar electric field)
- $H_x, H_y$ (magnetic field in xy-plane)

**3D (Full Maxwell)**: 6 components
- $E_x, E_y, E_z$ (full electric field vector)
- $H_x, H_y, H_z$ (full magnetic field vector)

### Update Equations

**2D example**:
$$H_x^{n+1/2}[i,j] = H_x^{n-1/2}[i,j] - \frac{\Delta t}{\mu \Delta y}(E_z^n[i,j+1] - E_z^n[i,j])$$

**3D example**:
$$H_x^{n+1/2}[i,j,k] = H_x^{n-1/2}[i,j,k] + \frac{\Delta t}{\mu \Delta z}(E_y^n[i,j,k+1] - E_y^n[i,j,k])$$
$$\qquad\qquad\qquad\qquad\qquad - \frac{\Delta t}{\mu \Delta y}(E_z^n[i,j+1,k] - E_z^n[i,j,k])$$

Each component now involves **two curl terms** instead of one.

### CFL Condition

**2D**:
$$\Delta t \leq \frac{1}{c\sqrt{\frac{1}{\Delta x^2} + \frac{1}{\Delta y^2}}} \approx \frac{0.707h}{c} \text{ (for } \Delta x = \Delta y = h\text{)}$$

**3D**:
$$\Delta t \leq \frac{1}{c\sqrt{\frac{1}{\Delta x^2} + \frac{1}{\Delta y^2} + \frac{1}{\Delta z^2}}} \approx \frac{0.577h}{c} \text{ (for cubic cells)}$$

**Impact**: 18% smaller timestep required → more iterations needed.

---

## 2. Memory Layout and Indexing

### 2D Indexing (with pitched memory)
```c
#define PIDX(i, j, pitch) ((j) * ((pitch) / sizeof(real)) + (i))
cudaMallocPitch(&data->values, &pitch, nx * sizeof(real), ny);
```
- Uses pitched allocation for optimal 2D alignment
- Pitch provides padding for memory alignment

### 3D Indexing (simple contiguous)
```c
#define GETK(data, nx, ny, i, j, k) \
    ((data)[(nx) * (ny) * (k) + (nx) * (j) + (i)])
cudaMalloc(&data->values, nx * ny * nz * sizeof(double));
```

**Key changes**:
- **No cudaMallocPitch**: 3D pitched memory is complex; using simple allocation
- **Row-major Z-outer**: Memory order is `[all i,j for k=0][all i,j for k=1]...`
- **Coalescing preserved**: Threads with consecutive `i` still access consecutive memory

**Memory strides**:
- Stride in i: 1
- Stride in j: $$n_x$$
- Stride in k: $$n_x \times n_y$$

---

## 3. Array Dimensions (Yee Grid Staggering)

### 2D Arrays
```c
Ez: nx × ny
Hx: nx × (ny-1)
Hy: (nx-1) × ny
```

### 3D Arrays
```c
// E-fields (all same size)
Ex, Ey, Ez: nx × ny × nz

// H-fields (staggered, reduced dimensions)
Hx: nx × (ny-1) × (nz-1)
Hy: (nx-1) × ny × (nz-1)
Hz: (nx-1) × (ny-1) × nz
```

**Why different sizes?** Each H-field component requires finite differences in two directions, limiting valid indices at boundaries.

---

## 4. Kernel Architecture

### 2D: 2 Kernels
```c
upd_h_kern<<<>>>(...);   // Updates both Hx and Hy
upd_ez_kern<<<>>>(...);  // Updates Ez
```

### 3D: 6 Separate Kernels
```c
// H-field updates (3 kernels)
upd_hx_kern<<<>>>(...);
upd_hy_kern<<<>>>(...);
upd_hz_kern<<<>>>(...);

// E-field updates (3 kernels)
upd_ex_kern<<<>>>(...);
upd_ey_kern<<<>>>(...);
upd_ez_kern<<<>>>(...);
```

**Why separate?**
1. Each field has **different array dimensions** (staggered grid)
2. Each kernel has **different boundary conditions**
3. Allows **independent optimization** per kernel
4. Enables **stream-based parallelism** (see below)

---

## 5. Thread Block Configuration

### 2D Configuration
```c
dim3 blockDim(32, 16);  // 512 threads, 2D layout
```
- 32 threads in x (one warp) for coalescing
- 16 threads in y

### 3D Configuration
```c
dim3 blockDim(32, 4, 4);  // 512 threads, 3D layout
```
- **32 in x**: Maintains warp alignment and coalescing
- **4×4 in y,z**: Distributes parallelism across 3D domain
- **Total: 512 threads**: Same as 2D (good occupancy)

**Grid dimensions** adjusted per field:
```c
// E-fields (full domain)
dim3 gridDim_e((nx + 31) / 32, (ny + 3) / 4, (nz + 3) / 4);

// Hx (reduced in y,z)
dim3 gridDim_hx((nx + 31) / 32, (ny-1 + 3) / 4, (nz-1 + 3) / 4);
```

---

## 6. Shared Memory Strategy

### 2D Implementation (Extensive Shared Memory)
```c
__shared__ real s_ez[BLOCK_Y + 1][BLOCK_X + 1];  // ~2.2 KB
// Loads tile + halos, minimizes global reads
```
- **All E-field kernels** use shared memory
- Small tiles fit easily in shared memory
- High reuse ratio

### 3D Implementation (Selective Shared Memory)

**E-field kernels** (Ex, Ey, Ez): Use shared memory
```c
__shared__ double s_hx[34][6][6];  // 32+2, 4+2, 4+2
__shared__ double s_hy[34][6][6];
```
- Size: $$34 \times 6 \times 6 \times 8 \text{ bytes} \times 2 = 19.6 \text{ KB}$$
- Still manageable for shared memory

**H-field kernels** (Hx, Hy, Hz): **No shared memory**
```c
__global__ void upd_hx_kern(double *hx, const double *ey, const double *ez, ...) {
  // Direct global memory access, no shared memory
  double hx_ijk = GETK(hx, nx, ny-1, i, j, k) 
                + c_chz * (GETK(ey, nx, ny, i, j, k+1) - GETK(ey, nx, ny, i, j, k))
                - c_chy * (GETK(ez, nx, ny, i, j+1, k) - GETK(ez, nx, ny, i, j, k));
}
```

**Why this choice?**

**E-field kernels benefit more**: Higher arithmetic intensity, more reuse

**H-field kernels simpler**: Fewer operations, less reuse, shared memory overhead not worth it

**Reduced complexity**: Halo loading in 3D is error-prone

**Occupancy concerns**: Too much shared memory limits active blocks

**Trade-off**: Accept more global memory traffic in H-kernels for simpler, more reliable code.

---

## 7. CUDA Streams for Parallelism

### 2D: Sequential Execution
```c
upd_h_kern<<<gridDim, blockDim>>>(...);
cudaDeviceSynchronize();
upd_ez_kern<<<gridDim, blockDim>>>(...);
```

### 3D: Multi-Stream Execution
```c
cudaStream_t streamHx, streamHy, streamHz;
cudaStream_t streamEx, streamEy, streamEz;

// Launch H-field kernels in parallel
upd_hx_kern<<<gridDim_hx, blockDim, 0, streamHx>>>(...);
upd_hy_kern<<<gridDim_hy, blockDim, 0, streamHy>>>(...);
upd_hz_kern<<<gridDim_hz, blockDim, 0, streamHz>>>(...);

// Synchronize before E-field updates
cudaStreamSynchronize(streamHx);
cudaStreamSynchronize(streamHy);
cudaStreamSynchronize(streamHz);

// Launch E-field kernels in parallel
upd_ex_kern<<<gridDim_e, blockDim, 0, streamEx>>>(...);
upd_ey_kern<<<gridDim_e, blockDim, 0, streamEy>>>(...);
upd_ez_kern<<<gridDim_e, blockDim, 0, streamEz>>>(...);
```

**Benefits**:
- $H_x, H_y, H_z$ updates are **independent** → run concurrently
- $E_x, E_y, E_z$ updates are **independent** → run concurrently
- Better SM utilization on multi-SM GPUs

**Why synchronize between H and E?**
- E-field update at step $$n$$ requires $$H^{n+1/2}$$
- Must ensure all H-updates complete before starting E-updates

---

## 8. Asynchronous I/O with Pinned Memory

### 2D: Synchronous Transfer
```c
cudaMemcpy2D(ez_host, ..., cudaMemcpyDeviceToHost);
write_data_vtk(&ez_host, n, 0);
```
- Blocks GPU during copy
- Serialized with computation

### 3D: Asynchronous Transfer
```c
// Allocate pinned (page-locked) host memory
double *h_ex_pinned;
cudaMallocHost(&h_ex_pinned, nx * ny * nz * sizeof(double));

// Async copy on separate stream
cudaMemcpyAsync(h_ex_pinned, ex.values, size, 
                cudaMemcpyDeviceToHost, copyStream);

// Compute next timestep while copy happens
upd_hx_kern<<<...>>>(...);  // Proceeds in parallel

// Synchronize before file I/O
cudaStreamSynchronize(copyStream);
write_data_vtk(&ex_host, n, 0);
```

**Advantages**:
- **Pinned memory**: Faster DMA, no OS paging (2-3× faster transfer)
- **Overlap**: GPU computes timestep $$n+1$$ while copying timestep $$n$$
- **Critical for 3D**: Transfers are 8× larger (100³ vs 500²)

**Pipeline**:
```
GPU:  [Compute n] [Compute n+1] [Compute n+2]
Copy:   [Copy n]    [Copy n+1]    [Copy n+2]
I/O:  [Write n-1]   [Write n]     [Write n+1]
```

---

## 9. Performance and Scaling

### Problem Size Adjustments

**2D grids**:
- Small: $$500 \times 500 = 250k$$ cells
- Large: $$16000 \times 16000 = 256M$$ cells

**3D grids**:
- Small: $$100^3 = 1M$$ cells
- Large: $$200^3 = 8M$$ cells

**Why smaller in 3D?**
1. Memory: $$200^3 \times 6 \times 8 = 384 \text{ MB}$$ (GPU VRAM limit)
2. Cubic scaling: Linear dimension grows slowly with total cells
3. Higher resolution density: $$20^3 = 8000$$ points per wavelength cube vs 400 in 2D

### Computational Complexity

| Metric | 2D (500×500) | 3D (100³) | Ratio |
|--------|--------------|-----------|-------|
| Cells | 250k | 1M | 4× |
| Fields | 3 | 6 | 2× |
| Memory | 6 MB | 48 MB | 8× |
| FLOPs/step | 1.75M | 21M | 12× |

### Arithmetic Intensity

**2D**: $$\frac{7 \text{ FLOPs}}{40 \text{ bytes}} = 0.175 \text{ FLOP/byte}$$

**3D**: $$\frac{21 \text{ FLOPs}}{96 \text{ bytes}} = 0.22 \text{ FLOP/byte}$$

Both are **memory-bound** (balance point ~14 FLOP/byte on typical GPUs), but 3D slightly better due to more arithmetic per access.

---

## 10. Optimizations NOT Implemented (and Why)

###  Kernel Fusion (H and E updates)
**Reason**: 
- Temporal dependency: $$E^{n+1}$$ needs $$H^{n+1/2}$$
- Would require temporal blocking (complex)
- Streams already provide parallelism

###  Temporal Blocking
**Reason**:
- Shared memory pressure: 3D tiles already use ~20 KB
- Multi-timestep blocking needs halos of width $$T$$ → exponential shared memory growth
- Complexity not justified for moderate speedup

###  Single-Precision (Float32)
**Reason**:
- Used `double` for numerical accuracy in 3D
- Accumulation errors worse over more cells and timesteps
- Does not represent a major improvement, just change the base operation scale

###  Shared Memory in H-Kernels
**Reason**:
- Lower reuse: Each value used ~2× vs ~4× in E-kernels
- Simpler global memory access acceptable
- Avoids complex 3D halo indexing bugs

### cudaMallocPitch for 3D
**Reason**:
- No direct 3D pitched allocation API
- Manual alignment complex and error-prone
- Coalescing already achieved with row-major layout

---



### What Worked Well
**Stream parallelism**: Significant speedup from concurrent kernel execution  
**Selective shared memory**: E-kernels benefit, H-kernels don't need it  
**Async I/O**: Essential for large 3D data transfers  
**Modular kernels**: Easier to debug and optimize independently  

### Challenges
**3D indexing complexity**: Easy to make off-by-one errors  
**Shared memory halo loading**: Boundary conditions tricky in 3D  
**Memory pressure**: 6 fields × larger grids strain GPU VRAM  
**Longer development time**: 3× more kernels to write and validate  

### Performance Bottleneck
Both 2D and 3D remain **memory-bound**. Future optimizations should focus on:
- Temporal blocking (if shared memory allows)
- Kernel fusion (requires complex temporal dependencies)
- Mixed precision (if accuracy permits)