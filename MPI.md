# MPI Parallelization of 2D FDTD

## Overview

The 2D FDTD code has been parallelized using **domain decomposition** with MPI. The computational domain is subdivided into a 2D grid of `Px × Py` partitions, where each MPI process computes on its local subdomain.

---

## 1. Domain Decomposition Strategy

### Automatic Partitioning

The domain is automatically partitioned by MPI using `MPI_Dims_create()`:

```c
// From solver.c: get_area()
MPI_Dims_create(mpi_params->num_ranks, sim_params->ndim, 
                mpi_params->procs_per_dim);
```

**Key Features:**
- **Automatic load balancing**: MPI chooses `Px` and `Py` to create approximately equal-sized subdomains
- **Communication minimization**: `MPI_Dims_create` tends to create square-like partitions to minimize the perimeter-to-area ratio
- **Flexible**: Works with any number of processes (doesn't need to be a perfect square)

### Subdomain Size Calculation

Each process gets an approximately equal portion:

```c
// From solver.c: get_area()
int base_size = sim_params->size_of_space[i] / mpi_params->procs_per_dim[i];
int remainder = sim_params->size_of_space[i] % mpi_params->procs_per_dim[i];

int start = mpi_params->coords[i] * base_size + 
            (mpi_params->coords[i] < remainder ? mpi_params->coords[i] : remainder);
int size = base_size + (mpi_params->coords[i] < remainder ? 1 : 0);
int end = start + size - 1;
```

**Load Balancing Strategy:**
- If `nx % Px ≠ 0`, the remainder cells are distributed to the first `remainder` processes
- Example: 100 cells, 3 processes → sizes: 34, 33, 33

---

## 2. Cartesian Topology

### MPI Cart Communication

The code uses **MPI Cartesian topology** for neighbor identification:

```c
// Create 2D Cartesian topology
MPI_Cart_create(MPI_COMM_WORLD, sim_params->ndim, 
                mpi_params->procs_per_dim, mpi_params->periods, 
                0, &(mpi_params->cart_comm));

// Get this process's coordinates in the grid
MPI_Cart_coords(mpi_params->cart_comm, mpi_params->rank, 
                sim_params->ndim, mpi_params->coords);

// Find neighbors in each direction
MPI_Cart_shift(mpi_params->cart_comm, i, 1, &negative, &positive);
```

### Neighbor Identification

Each process has up to **4 neighbors**:

```
        [Y_END]
           ↑
[X_START] ← [RANK] → [X_END]
           ↓
       [Y_START]
```

**Boundary processes** have fewer neighbors (rank = -1 for missing neighbors):
- Corner processes: 2 neighbors
- Edge processes: 3 neighbors  
- Interior processes: 4 neighbors

---

## 3. Staggered Grid Decomposition

### Challenge: Staggered FDTD Grid

The FDTD scheme uses staggered grids:
- `Ez[i, j]`: Full grid (nx × ny)
- `Hx[i, j+1/2]`: Shifted in y (nx × (ny-1))
- `Hy[i+1/2, j]`: Shifted in x ((nx-1) × ny)

### Data Layout Per Process

Each process stores:
```c
// All have same size per process
Ez: sizes[0] × sizes[1]
Hx: sizes[0] × sizes[1]  
Hy: sizes[0] × sizes[1]
```

**Note**: The code allocates same size for all fields, handling boundary conditions in the update loops.

---

## 4. Ghost Cell Communication Pattern

### Why Communication is Needed

The FDTD stencil requires neighbor values:

```
Ez update needs:  Hy[i,j], Hy[i-1,j], Hx[i,j], Hx[i,j-1]
                        ↑ from X_START      ↑ from Y_START
```

### Communication Phases

#### Phase 1: Send Ez, Receive from neighbors

```c
send_data(&ez, send_requests, mpi_params, sent_data);
receive_data(&ez, received_data, received_neighbour, recv_requests, mpi_params);
```

**Ez sends to:**
- `X_START` neighbor: column `Ez[0, :]`
- `Y_START` neighbor: row `Ez[:, 0]`

#### Phase 2: Update H fields using received Ez

```c
h_loop(&hx, &hy, &ez, ...);
```

**Waits for:**
- `Y_END` data to update `Hx[:, ny-1]`
- `X_END` data to update `Hy[nx-1, :]`

#### Phase 3: Send H fields, Receive from neighbors

```c
send_data(&hx, send_requests, mpi_params, sent_data);
send_data(&hy, send_requests, mpi_params, sent_data);
receive_data(&hx, received_data, received_neighbour, recv_requests, mpi_params);
receive_data(&hy, received_data, received_neighbour, recv_requests, mpi_params);
```

**Hx sends:** row `Hx[:, ny-1]` to `Y_END`  
**Hy sends:** column `Hy[nx-1, :]` to `X_END`

#### Phase 4: Update Ez using received H fields

```c
ez_loop(&hx, &hy, &ez, ...);
```

**Waits for:**
- `X_START` data to update `Ez[0, :]`
- `Y_START` data to update `Ez[:, 0]`

---

## 5. Non-blocking Communication

### Overlap Computation with Communication

The code uses **MPI_Isend** and **MPI_Irecv** for non-blocking communication:

```c
// Start sending immediately
MPI_Isend(sent_data[X_START], size, MPI_FLOAT, 
          neighbor_rank, tag, cart_comm, &request);

// Start receiving immediately  
MPI_Irecv(received_data[X_START], size, MPI_FLOAT,
          neighbor_rank, tag, cart_comm, &request);

// ... do interior computation here ...

// Wait only when neighbor data is needed
MPI_Wait(&request, MPI_STATUS_IGNORE);
```

### Benefits

1. **Latency hiding**: Communication happens while computing interior points
2. **Better scaling**: Reduces idle time waiting for messages
3. **Flexibility**: Can compute independent points first

---

## 6. Communication Volume Analysis

### Messages Per Time Step

Each process sends/receives **4 messages** per timestep:

| Field | Direction | Size | When |
|-------|-----------|------|------|
| Ez | X_START | ny floats | After Ez update |
| Ez | Y_START | nx floats | After Ez update |
| Hx | Y_END | nx floats | After H update |
| Hy | X_END | ny floats | After H update |

### Total Communication Volume

For a process with subdomain `nx_local × ny_local`:

```
Bytes/timestep = 4 × sizeof(float) × (nx_local + ny_local)
               = 16 × (nx_local + ny_local) bytes
```

### Minimizing Communication

**Optimal partition minimizes perimeter:**

For fixed area A = nx × ny / P (P = total processes):

```
Perimeter = 2 × (nx_local + ny_local)
```

**Minimize when:** `nx_local ≈ ny_local` (square subdomains)

This is why `MPI_Dims_create` prefers square-like partitions!

### Example: 1000 × 1000 grid

| Partitioning | Subdomain Size | Perimeter | Comm/Process |
|--------------|----------------|-----------|--------------|
| 1 × 16 | 1000 × 63 | 2126 | 8.5 KB |
| 2 × 8 | 500 × 125 | 1250 | 5.0 KB |
| 4 × 4 | 250 × 250 | 1000 | 4.0 KB |

**4×4 is optimal** (square subdomains)

---

## 7. Boundary Conditions

### Global vs Local Boundaries

**Global boundaries** (domain edges):
- Apply Dirichlet condition: `Ez = 0`
- No communication needed
- Handled by restricting update loops

**Inter-process boundaries** (internal):
- Require ghost cell exchange
- Use MPI communication
- No special boundary condition

### Implementation

```c
// Ez update loop (from solver.c)
for (int j = 1; j < sizes[1]; j++) {
  for (int i = 1; i < sizes[0]; i++) {
    // Interior points - may use neighbor data
  }
}

// Boundary points updated separately with MPI_Wait
if (received_neighbour[X_START]) {
  // Update Ez[0, :] using received Hy data
}
```

---

## 8. Source Term Handling

### Centralized Source

The source is applied at the **global center** of the domain:

```c
int source_x = sim_params->size_of_space[0] / 2;
int source_y = sim_params->size_of_space[1] / 2;

// Check if this process owns the source point
if ((proc_area->start[0] <= source_x && proc_area->end[0] >= source_x) &&
    (proc_area->start[1] <= source_y && proc_area->end[1] >= source_y)) {
  
  // Convert to local coordinates
  SET(&ez, source_x - proc_area->start[0], 
           source_y - proc_area->start[1],
           sin(2. * M_PI * 2.4e9 * t));
}
```

**Key Points:**
- Only **one process** applies the source
- Converts global coordinates to local coordinates
- No coordination needed between processes

---

## 9. I/O Strategy

### Parallel Output

Each process writes its **own VTK file**:

```c
write_data_vtk(&ez, timestep, mpi_params->rank);
```

Output files: `ez_rank0_100.vti`, `ez_rank1_100.vti`, ...

### Manifest File

**Rank 0** creates a ParaView manifest linking all files:

```c
if (mpi_params->rank == 0) {
  write_manifest_vtk("ez", dt, nt, sampling_rate, num_ranks);
}
```

ParaView automatically stitches subdomains together for visualization.

---

## 10. Performance Metrics

### Per-Process Metrics

Each process computes its local performance:

```c
double MUps_per_sec = 1.e-6 * 
    (sizes[0] * sizes[1] * nt) / time;
```

### Global Performance

Rank 0 aggregates and reports:

```c
print_perf_data(perf_data, mpi_params);
// Multiplies by num_ranks to get total throughput
```

**Total MUpdates/s** = Sum of all processes' contributions

---

## 11. Communication Optimization Opportunities

### Current Implementation

✓ Non-blocking communication (MPI_Isend/Irecv)  
✓ Automatic optimal partitioning (MPI_Dims_create)  
✓ Cartesian topology for clean neighbor logic  

### Potential Improvements

1. **Computation-communication overlap**:
   - Update interior points first (no dependencies)
   - Update boundary points after MPI_Wait

2. **Persistent communication**:
   ```c
   MPI_Send_init(..., &persistent_request);
   // Reuse in time loop
   MPI_Start(&persistent_request);
   ```

3. **Derived datatypes** (avoid manual packing):
   ```c
   MPI_Type_vector(ny, 1, nx, MPI_FLOAT, &column_type);
   MPI_Isend(ez->values, 1, column_type, ...);
   ```

4. **One-sided communication** (MPI_Put/MPI_Get):
   - Eliminate synchronization overhead
   - Better for irregular access patterns

