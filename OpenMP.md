# OpenMP Implementation Analysis: FDTD Electromagnetic Solver

## Parallel Regions and Constructs

### Thread Initialization

```c
#pragma omp parallel
  if (!omp_get_thread_num())
    printf("Num threads: %d\n", omp_get_num_threads());
```

The code begins with a parallel region that reports the number of active threads. The conditional `!omp_get_thread_num()` ensures only the master thread (thread 0) prints this information, avoiding redundant output.

### Main Time-Stepping Loop

```c
#pragma omp parallel
  for (int n = 0; n < sim_params->nt; n++) {
```

The outer time-stepping loop is enclosed in a parallel region. This establishes a persistent team of threads that remains active throughout all time steps, eliminating the overhead of repeatedly spawning and destroying threads. All synchronization occurs within this persistent parallel region.

### Spatial Loop Parallelization

The FDTD method updates magnetic (H) and electric (E) fields alternately. Both update phases employ the same parallelization pattern:

**H-field Update:**
```c
#pragma omp for schedule(static)
    for (int j = 1; j < sim_params->ny - 1; j++) {
#pragma omp simd
      for (int i = 1; i < sim_params->nx - 1; i++) {
        // Update hx and hy components
      }
    }
```

**E-field Update:**
```c
#pragma omp for schedule(static)
    for (int j = 1; j < sim_params->ny - 1; j++) {
#pragma omp simd
      for (int i = 1; i < sim_params->nx - 1; i++) {
        // Update ez component
      }
    }
```

The outer j-loop is distributed across threads using `schedule(static)`, which assigns contiguous blocks of rows to each thread. This provides good cache locality since each thread works on consecutive memory regions. The inner i-loop is vectorized using `#pragma omp simd`, enabling SIMD instruction-level parallelism on modern CPUs.

### Data Initialization

```c
#pragma omp parallel for schedule(static)
  for (int j = 0; j < ny; j++) {
#pragma simd
    for (int i = 0; i < nx; i++)
      SET(data, i, j, val);
  }
```

Grid initialization in `data.c` uses `parallel for` with static scheduling to distribute the initialization work across available threads.

## Synchronization Mechanisms

### Implicit Barriers

OpenMP work-sharing constructs (`#pragma omp for`) include implicit barriers at their end. This ensures all threads complete the H-field updates before any thread begins E-field updates, maintaining numerical correctness.

### Explicit Barrier

```c
#pragma omp barrier
#pragma omp single
{
  // Source excitation
  SET(&ez, sim_params->nx / 2, sim_params->ny / 2,
      sin(2. * M_PI * 2.4e9 * t));
}
```

An explicit barrier precedes the `single` construct that applies the sinusoidal source excitation. This guarantees all field updates complete before the source is imposed, and that all threads see the updated source before the next iteration.

### Master Thread Execution

```c
#pragma omp master
{
  if (sim_params->sampling_rate && !(n % sim_params->sampling_rate)) {
    write_data_vtk(&ez, n, 0);
  }
}
```

The `master` directive restricts VTK file output to the master thread only, preventing race conditions on file I/O. Notably, `master` does not include an implicit barrier, allowing other threads to proceed to the next iteration while the master handles I/O.

