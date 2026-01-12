# topology
```
--------------------------------------------------------------------------------
CPU name:	AMD Ryzen 7 7700X 8-Core Processor             
CPU type:	nil
CPU stepping:	2
********************************************************************************
Hardware Thread Topology
********************************************************************************
Sockets:		1
Cores per socket:	8
Threads per core:	2
--------------------------------------------------------------------------------
HWThread        Thread        Core        Die        Socket        Available
0               0             0           0          0             *                
1               0             1           0          0             *                
2               0             2           0          0             *                
3               0             3           0          0             *                
4               0             4           0          0             *                
5               0             5           0          0             *                
6               0             6           0          0             *                
7               0             7           0          0             *                
8               1             0           0          0             *                
9               1             1           0          0             *                
10              1             2           0          0             *                
11              1             3           0          0             *                
12              1             4           0          0             *                
13              1             5           0          0             *                
14              1             6           0          0             *                
15              1             7           0          0             *                
--------------------------------------------------------------------------------
Socket 0:		( 0 8 1 9 2 10 3 11 4 12 5 13 6 14 7 15 )
--------------------------------------------------------------------------------
********************************************************************************
Cache Topology
********************************************************************************
Level:			1
Size:			32 kB
Cache groups:		( 0 8 ) ( 1 9 ) ( 2 10 ) ( 3 11 ) ( 4 12 ) ( 5 13 ) ( 6 14 ) ( 7 15 )
--------------------------------------------------------------------------------
Level:			2
Size:			1 MB
Cache groups:		( 0 8 ) ( 1 9 ) ( 2 10 ) ( 3 11 ) ( 4 12 ) ( 5 13 ) ( 6 14 ) ( 7 15 )
--------------------------------------------------------------------------------
Level:			3
Size:			32 MB
Cache groups:		( 0 8 1 9 2 10 3 11 4 12 5 13 6 14 7 15 )
--------------------------------------------------------------------------------
********************************************************************************
NUMA Topology
********************************************************************************
NUMA domains:		1
--------------------------------------------------------------------------------
Domain:			0
Processors:		( 0 8 1 9 2 10 3 11 4 12 5 13 6 14 7 15 )
Distances:		10
Free memory:		24808.7 MB
Total memory:		31194.1 MB
--------------------------------------------------------------------------------
```
# benchmark

| Result Type | Reference                                           | MPI                                           | MPI2                                           | OpenMP                                           |
| ----------- | --------------------------------------------------- | --------------------------------------------- | ---------------------------------------------- | ------------------------------------------------ |
| BRANCH      | [result_BRANCH](likwid/reference/result_BRANCH)     | [result_BRANCH](likwid/mpi/result_BRANCH)     | [result_BRANCH](likwid/mpi2/result_BRANCH)     | [result_BRANCH](likwid/openmp/result_BRANCH)     |
| CACHE       | [result_CACHE](likwid/reference/result_CACHE)       | [result_CACHE](likwid/mpi/result_CACHE)       | [result_CACHE](likwid/mpi2/result_CACHE)       | [result_CACHE](likwid/openmp/result_CACHE)       |
| CLOCK       | [result_CLOCK](likwid/reference/result_CLOCK)       | [result_CLOCK](likwid/mpi/result_CLOCK)       | [result_CLOCK](likwid/mpi2/result_CLOCK)       | [result_CLOCK](likwid/openmp/result_CLOCK)       |
| CPI         | [result_CPI](likwid/reference/result_CPI)           | [result_CPI](likwid/mpi/result_CPI)           | [result_CPI](likwid/mpi2/result_CPI)           | [result_CPI](likwid/openmp/result_CPI)           |
| DATA        | [result_DATA](likwid/reference/result_DATA)         | [result_DATA](likwid/mpi/result_DATA)         | [result_DATA](likwid/mpi2/result_DATA)         | [result_DATA](likwid/openmp/result_DATA)         |
| DIVIDE      | [result_DIVIDE](likwid/reference/result_DIVIDE)     | [result_DIVIDE](likwid/mpi/result_DIVIDE)     | [result_DIVIDE](likwid/mpi2/result_DIVIDE)     | [result_DIVIDE](likwid/openmp/result_DIVIDE)     |
| ENERGY      | [result_ENERGY](likwid/reference/result_ENERGY)     | [result_ENERGY](likwid/mpi/result_ENERGY)     | [result_ENERGY](likwid/mpi2/result_ENERGY)     | [result_ENERGY](likwid/openmp/result_ENERGY)     |
| FLOPS_DP    | [result_FLOPS_DP](likwid/reference/result_FLOPS_DP) | [result_FLOPS_DP](likwid/mpi/result_FLOPS_DP) | [result_FLOPS_DP](likwid/mpi2/result_FLOPS_DP) | [result_FLOPS_DP](likwid/openmp/result_FLOPS_DP) |
| FLOPS_SP    | [result_FLOPS_SP](likwid/reference/result_FLOPS_SP) | [result_FLOPS_SP](likwid/mpi/result_FLOPS_SP) | [result_FLOPS_SP](likwid/mpi2/result_FLOPS_SP) | [result_FLOPS_SP](likwid/openmp/result_FLOPS_SP) |
| ICACHE      | [result_ICACHE](likwid/reference/result_ICACHE)     | [result_ICACHE](likwid/mpi/result_ICACHE)     | [result_ICACHE](likwid/mpi2/result_ICACHE)     | [result_ICACHE](likwid/openmp/result_ICACHE)     |
| L2          | [result_L2](likwid/reference/result_L2)             | [result_L2](likwid/mpi/result_L2)             | [result_L2](likwid/mpi2/result_L2)             | [result_L2](likwid/openmp/result_L2)             |
| L2CACHE     | [result_L2CACHE](likwid/reference/result_L2CACHE)   | [result_L2CACHE](likwid/mpi/result_L2CACHE)   | [result_L2CACHE](likwid/mpi2/result_L2CACHE)   | [result_L2CACHE](likwid/openmp/result_L2CACHE)   |
| L3          | [result_L3](likwid/reference/result_L3)             | [result_L3](likwid/mpi/result_L3)             | [result_L3](likwid/mpi2/result_L3)             | [result_L3](likwid/openmp/result_L3)             |
| L3CACHE     | [result_L3CACHE](likwid/reference/result_L3CACHE)   | [result_L3CACHE](likwid/mpi/result_L3CACHE)   | [result_L3CACHE](likwid/mpi2/result_L3CACHE)   | [result_L3CACHE](likwid/openmp/result_L3CACHE)   |
| MEM         | [result_MEM](likwid/reference/result_MEM)           | [result_MEM](likwid/mpi/result_MEM)           | [result_MEM](likwid/mpi2/result_MEM)           | [result_MEM](likwid/openmp/result_MEM)           |
| MEMREAD     | [result_MEMREAD](likwid/reference/result_MEMREAD)   | [result_MEMREAD](likwid/mpi/result_MEMREAD)   | [result_MEMREAD](likwid/mpi2/result_MEMREAD)   | [result_MEMREAD](likwid/openmp/result_MEMREAD)   |
| MEMWRITE    | [result_MEMWRITE](likwid/reference/result_MEMWRITE) | [result_MEMWRITE](likwid/mpi/result_MEMWRITE) | [result_MEMWRITE](likwid/mpi2/result_MEMWRITE) | [result_MEMWRITE](likwid/openmp/result_MEMWRITE) |
| NUMA        | [result_NUMA](likwid/reference/result_NUMA)         | [result_NUMA](likwid/mpi/result_NUMA)         | [result_NUMA](likwid/mpi2/result_NUMA)         | [result_NUMA](likwid/openmp/result_NUMA)         |
| TLB         | [result_TLB](likwid/reference/result_TLB)           | [result_TLB](likwid/mpi/result_TLB)           | [result_TLB](likwid/mpi2/result_TLB)           | [result_TLB](likwid/openmp/result_TLB)           |
