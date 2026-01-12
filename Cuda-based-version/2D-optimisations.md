# CUDA FDTD Optimization Analysis

## Block and Thread Size

**Configuration**: `BLOCK_X = 32`, `BLOCK_Y = 16` (512 threads per block)

### Rationale
- **Warp size**: CUDA warps execute 32 threads in lockstep. With `BLOCK_X = 32`, each row of the block is exactly one warp, ensuring perfect warp alignment and no warp divergence in the x-direction.
- **Total threads per block**: 32 × 16 = 512 threads, which is optimal for most modern GPUs (maximum is typically 1024, but 512 provides good occupancy without excessive register pressure).
- **Memory coalescing**: With `BLOCK_X = 32`, threads in a warp access consecutive memory locations in the x-direction (row-major layout), enabling coalesced memory access.
- **Shared memory tile size**: Each kernel loads a `[BLOCK_Y+1][BLOCK_X+1]` tile into shared memory (17×33 = 561 elements ≈ 2.2KB for float), well within shared memory limits.

### Performance Considerations
- **Multiple of 32**: Ensures all warps are fully populated (no partial warps).
- **Rectangular blocks**: The 32×16 configuration balances between x and y dimensions, reducing boundary inefficiencies while maintaining coalescing benefits.
- **Grid coverage**: For a 500×500 grid, this requires ceil(500/32) × ceil(500/16) = 16×32 = 512 blocks, providing ample parallelism.

### Trade-offs
| Block Size | Pros | Cons |
|------------|------|------|
| 32×32 (1024) | Maximum parallelism per block | Higher register pressure, may reduce occupancy |
| 32×16 (512) | **Balanced: good occupancy, lower register usage** | Slightly more blocks needed |
| 16×16 (256) | Lower resource usage | Underutilizes SM capacity |

**Verdict**: 32×16 is well-chosen for this stencil computation.

---

## Early Exit Branching

### In `upd_ez_kern`:
```c
if (i <= 0 || i >= nx - 1 || j <= 0 || j >= ny - 1)
    return;
```

### Purpose
- **Boundary handling**: Ez updates only occur in the interior domain `[1, nx-2] × [1, ny-2]` due to Dirichlet boundary conditions.
- **Avoids unnecessary computation**: Threads on the boundary exit early without performing updates.

### Performance Impact

**Positive aspects**:
- Reduces arithmetic operations for boundary threads
- Prevents out-of-bounds memory access

**Negative aspects (warp divergence)**:
- **Warp divergence**: When some threads in a warp take the early exit path and others don't, the warp executes both paths serially, reducing parallelism.
- **Impact analysis**: 
  - For a 500×500 grid with 32×16 blocks, boundary blocks execute both the exit path and the computation path
  - Approximately 4×500 threads (boundary) out of 250,000 total threads (~1.6%) experience divergence
  - **Minor impact** due to small boundary-to-interior ratio

### Alternative Approaches
1. **Adjust grid launch dimensions** to exclude boundary blocks entirely:
   ```c
   dim3 gridDim_ez((sim_params->nx - 2 + blockDim.x - 1) / blockDim.x,
                   (sim_params->ny - 2 + blockDim.y - 1) / blockDim.y);
   ```
   Launch only for interior points, avoiding divergence completely.

2. **Predicated execution** (current approach): Simple but causes minor divergence.

**Verdict**: For large grids, the divergence cost is negligible (<2% of threads). For smaller grids or performance-critical applications, consider adjusting launch dimensions.

---

## Shared Memory

### Usage in `upd_h_kern`
```c
__shared__ real s_ez[BLOCK_Y + 1][BLOCK_X + 1];
```
Loads a 17×33 tile of Ez values to avoid redundant global memory reads.

### Usage in `upd_ez_kern`
```c
__shared__ real s_hx[BLOCK_Y + 1][BLOCK_X + 1];
__shared__ real s_hy[BLOCK_Y + 1][BLOCK_X + 1];
```
Loads 17×33 tiles of Hx and Hy values.

### Benefits

**1. Reduced Global Memory Traffic**
- Each Ez value is read once from global memory but potentially used by multiple threads (for finite difference stencil neighbors).
- **Example**: In `upd_h_kern`, `Ez[i,j]` is used by:
  - Thread `(i,j)` for updating `Hx[i,j-1]` (needs `Ez[i,j]` and `Ez[i,j+1]`)
  - Thread `(i,j)` for updating `Hy[i-1,j]` (needs `Ez[i,j]` and `Ez[i+1,j]`)
- Without shared memory: 2 global reads per stencil computation
- With shared memory: 1 global read + multiple shared reads (100× faster)

**2. Memory Coalescing Preservation**
- Shared memory loads are coalesced in the initial tile load
- Subsequent stencil reads from shared memory avoid strided global accesses

### Memory Layout

**Padding strategy**: `[BLOCK_Y + 1][BLOCK_X + 1]` includes halo regions:
- `+1` in X: Loads `Ez[i+1,j]` for rightmost threads
- `+1` in Y: Loads `Ez[i,j+1]` for topmost threads
- Enables all threads to perform stencil operations using only shared memory

### Size Calculation
- Float precision: 17×33 × 4 bytes = 2,244 bytes per array
- `upd_h_kern`: 1 array (s_ez) = 2.2 KB
- `upd_ez_kern`: 2 arrays (s_hx, s_hy) = 4.4 KB

**Shared memory limit** (typical GPU): 48-96 KB per SM
- Current usage: <5 KB per block → Excellent headroom for occupancy

### Bank Conflicts

**Potential issue**: Shared memory is divided into 32 banks. Accessing the same bank from multiple threads in a warp causes serialization.

**Current layout**: `s_ez[threadIdx.y][threadIdx.x]`
- Threads in a warp (varying `threadIdx.x`) access consecutive columns
- With `BLOCK_X = 32`, consecutive threads access consecutive addresses
- **No bank conflicts** for row-major access patterns ✓

**Verification**: The `[BLOCK_X + 1]` dimension (33) is not a power of 2, which can sometimes help avoid systematic bank conflicts, though with the current access pattern, conflicts are already minimal.

---

## Memory Coalescing

### Definition
Memory coalescing occurs when threads in a warp access consecutive memory addresses, allowing the GPU to combine multiple requests into a single transaction.

### Implementation in Code

**Row-major indexing macro**:
```c
#define PIDX(i, j, pitch) ((j) * ((pitch) / sizeof(real)) + (i))
```

**Access pattern**:
```c
ez[PIDX(i, j, ez_pitch)]
```
Where `i = blockIdx.x * blockDim.x + threadIdx.x`

### Why This Coalesces

For threads in a warp (same `blockIdx.x`, `blockIdx.y`, `threadIdx.y`, varying `threadIdx.x`):
- Thread 0: accesses `ez[PIDX(i+0, j, pitch)]`
- Thread 1: accesses `ez[PIDX(i+1, j, pitch)]`
- Thread 31: accesses `ez[PIDX(i+31, j, pitch)]`

With row-major layout, these addresses are **consecutive in memory**:
```
Memory: [..., ez[i,j], ez[i+1,j], ez[i+2,j], ..., ez[i+31,j], ...]
         Thread 0    Thread 1     Thread 2          Thread 31
```

**Result**: GPU combines 32 individual 4-byte reads into one or two 128-byte transactions (perfect coalescing).

### cudaMallocPitch

```c
cudaMallocPitch(&(data->values), &pitch, nx * sizeof(real), ny);
```

**Purpose**: 
- Ensures each row is aligned to GPU memory requirements (typically 256 or 512 bytes)
- May add padding at row ends to satisfy alignment
- `pitch` (in bytes) = actual allocated row width ≥ `nx * sizeof(real)`

**Benefit**: Aligned memory accesses are faster and enable better coalescing.

### Impact on Performance

**Coalesced vs Non-coalesced**:
- **Coalesced**: 1-2 transactions per warp (32 threads) = 100% memory efficiency
- **Strided access** (e.g., column-major with row-major layout): 32 separate transactions = 3.125% efficiency
- **Speedup**: Up to **32× faster memory access**

**Verification**:
- Use `nvprof --metrics gld_efficiency` to measure global load efficiency
- Target: >80% efficiency for well-coalesced kernels

---

## Occupancy

### Definition
**Occupancy** = (Active warps per SM) / (Maximum warps per SM)

Higher occupancy → More warps available to hide memory latency → Better performance (usually)

### Theoretical Occupancy Calculation

**Given**: `BLOCK_X = 32`, `BLOCK_Y = 16` → 512 threads/block = 16 warps/block

**GPU specs** (example: NVIDIA A100):
- Max threads per SM: 2048
- Max warps per SM: 64
- Max blocks per SM: 32
- Shared memory per SM: 164 KB
- Registers per SM: 65,536

**Resource limits**:
1. **Thread limit**: ceil(2048 / 512) = 4 blocks/SM
2. **Warp limit**: ceil(64 / 16) = 4 blocks/SM
3. **Shared memory** (`upd_ez_kern`): 4.4 KB/block → ceil(164 KB / 4.4 KB) = 37 blocks/SM
4. **Registers**: Depends on register usage per thread (see below)

**Limiting factor**: Likely threads/warps (4 blocks/SM) or registers

**Achieved occupancy**: 4 blocks × 16 warps = 64 warps / 64 max = **100% theoretical occupancy** (before register limits)

### Limiting Factors

#### Register Usage

**How to check**:
```bash
nvcc --ptxas-options=-v solver.cu
```
Output example:
```
ptxas info    : Used 48 registers, 2244 bytes smem for upd_ez_kern
```

**Impact calculation**:
- If `upd_ez_kern` uses 48 registers/thread:
- Register limit: 65,536 registers / 48 registers/thread = 1,365 threads/SM
- Blocks possible: floor(1,365 / 512) = 2 blocks/SM
- **Occupancy**: 2 blocks × 16 warps = 32 warps / 64 = **50%**

**Register pressure** is likely the main occupancy limiter!

**Solutions**:
1. **Reduce register usage**:
   - Use `__launch_bounds__(BLOCK_X * BLOCK_Y)` (already implemented) to hint max threads/block
   - Simplify arithmetic expressions
   - Use shared memory instead of registers for temporary values
   
2. **Increase `maxregcount`**:
   ```bash
   nvcc -maxrregcount=32 solver.cu
   ```
   Forces compiler to spill registers to local memory (slower, but higher occupancy)

#### Stalling

Even with high occupancy, performance can be limited by **stalls** (warps waiting for operations to complete).

**Common stall reasons**:

1. **Memory stalls** (most common in FDTD):
   - Global memory loads: 200-400 cycles latency
   - **Mitigation**: High occupancy (many warps hide latency), shared memory caching
   
2. **Shared memory bank conflicts**:
   - Current code: minimal conflicts due to access pattern
   
3. **Synchronization barriers**:
   ```c
   __syncthreads();
   ```
   All threads in block wait → warps stall
   - Necessary for correctness (ensuring shared memory loads complete)
   - **Unavoidable** in stencil codes

4. **Arithmetic stalls**:
   - Waiting for floating-point operations
   - Less common if memory-bound (which FDTD is)

**Profiling stalls**:
```bash
nvprof --metrics stall_memory_dependency solver
```

**Typical FDTD profile**:
- 60-80%: Memory dependency stalls (waiting for global loads)
- 10-20%: Synchronization stalls (`__syncthreads`)
- <10%: Other (execution, pipeline stalls)

---

## Benchmarking

### Metrics and Profiling

The two makefile target allow metrics measurements
```make
gpu_profile_native:
	ncu -f --set full --target-processes all \
	    --call-stack \
	    --print-summary per-kernel \
	    --clock-control base \
	    --import-source yes \
	    --kernel-name-base mangled \
	    -o profile_comprehensive \
	    ./hpc_project 2

gpu_nsys_native:
	nsys profile -t cuda,osrt,cublas,cudnn \
	    --cudabacktrace=all \
	    --cuda-memory-usage=true \
	    --gpu-metrics-device=all \
	    --osrt-threshold=10000 \
	    --stats=true \
	    --force-overwrite true \
	    --sampling-period=800000 \
	    -o sys_profile_comprehensive \
	    ./hpc_project 2
```



#### Occupancy
The occupancy level reached is the 80.8%


### Performance Baseline

**Small problem** (500×500, 500 timesteps):
- **Expected throughput**: ~100-200 MUpdates/s (million grid updates per second)
- **Memory bandwidth utilization**: 50-70% of peak (due to halo exchanges, boundaries)

**Large problem** (16,000×16,000):
- **Better utilization**: 70-90% of peak bandwidth
- More compute, less boundary overhead

# put image of nsight here

## Further improvements
### Fused arithmetics instructions
Try to let the compiler generate FMA
### Kernel fusion
### Temporal Blocking
Knowing that the memory bandwith is the major issue here, 
We could potentially keep data in shared memory accros several iterations.
### Double Buffering / Pipelining
Maintain two copy of the field array in shared memory, allow computing one tile while loading the next hiding memory latency.
Its similar to hyperthreading in CPU.
But this tecnique is not garanteed to give a better result due to the memory bound nature of the code.

### Cache Prefer Shared 
According to the doc , the function `cudaDeviceGetCacheConfig()` allow to 
-  `cudaFuncCachePreferNone`: no preference for shared memory or L1 (default)
- `cudaFuncCachePreferShared`: prefer larger shared memory and smaller L1 cache
- `cudaFuncCachePreferL1`: prefer larger L1 cache and smaller shared memory
- `cudaFuncCachePreferEqual`: prefer equal size L1 cache and shared memory

May reduce the stalling time waiting for L1TEX memory