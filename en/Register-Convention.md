[< Back](./Home.md)
# Register Conventions

## **General-Purpose Registers**
`clang-mc` provides a set of general-purpose registers for parameter passing, return value storage, and temporary computations.

| **Register** | **Usage** |
|-------------|----------|
| `r0`        | 1st argument |
| `r1`        | 2nd argument |
| `r2`        | 3rd argument |
| `r3`        | 4th argument |
| `t0`        | Temporary register |
| `t1`        | Temporary register |
| `t2`        | Temporary register |
| `t3`        | Temporary register |
| `rax`       | Return value storage |

### **Parameter Passing**
- `r0`, `r1`, `r2`, and `r3` are used to pass the first four `int32` parameters.
- Additional parameters are pushed onto the **stack**, and the caller is responsible for cleaning up the stack space.

Example: Passing 3 parameters and calling a function
```mcfunction
scoreboard players set r0 vm_regs 10
scoreboard players set r1 vm_regs 20
scoreboard players set r2 vm_regs 30
function my_function
```

### **Return Value**
- **Integer return values** are stored in `rax`.

## **Reserved Registers**
`clang-mc` internally uses several VM-reserved registers for implementing standard library functions. These registers should **not** be modified under normal circumstances.

| **Register** | **Usage** |
|-------------|----------|
| `rip`       | Program counter (not implemented) |
| `rsp`       | Stack pointer |
| `shp`       | Heap size |
| `spp`       | String heap size |
| `sap`       | String heap free space pointer |
| `s0`        | Temporary register |
| `s1`        | Temporary register |
