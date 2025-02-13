[< 返回](./Home.md)
# 栈约定

## **栈布局**
`clang-mc` 使用 **向上增长** 的栈结构（不同于 Windows amd64），即 **较新的数据存储在较高的地址**。调用函数时，额外的参数和局部变量都会存储在栈上。

调用栈的基本结构如下：

```
高地址
 ┌──────────────────┐
 │   额外的栈空间    │
 ├──────────────────┤
 │ 被调用者的局部变量 │
 ├──────────────────┤
 │    额外的参数     │
 ├──────────────────┤
 │  调用者的局部变量 │
 └──────────────────┘
低地址
```

## **参数传递**
- **前 4 个参数** 通过 `r0`、`r1`、`r2`、`r3` 传递。
- **第 5 个及以上的参数** 会被 **按照从右向左的顺序压入栈**，并由 **调用者在调用后清理**。

示例：调用 `my_function(1, 2, 3, 4, 5, 6);`
```mcfunction
# 传递前 4 个参数
scoreboard players set r0 vm_regs 1
scoreboard players set r1 vm_regs 2
scoreboard players set r2 vm_regs 3
scoreboard players set r3 vm_regs 4

# 压入额外参数
scoreboard players set t0 vm_regs 6
function std:stack/push_t0
scoreboard players set t0 vm_regs 5
function std:stack/push_t0

# 调用函数
function my_function

# 调用者负责清理栈
function std:stack/pop_ignore
function std:stack/pop_ignore
```

## **栈回收**
- **调用者（caller）负责在调用结束后清理栈上传递的参数**（即恢复 `rsp`）。
- **被调用者（callee）不能修改栈上传递的参数的值**，但可以读取它们。

## **栈帧管理**
如果函数内部需要使用局部变量，可以在进入函数时 **预留栈空间**，并在返回前恢复栈。

示例：在 `my_function` 内部使用 2 个局部变量
```mcfunction
# 分配两个局部变量
function std:stack/push_zero
function std:stack/push_zero

# 存储 123 到局部变量 0
scoreboard players set r0 vm_regs 0
scoreboard players set r1 vm_regs 123
function std:stack/store

# 读取局部变量 0，并存入局部变量 1
scoreboard players set r0 vm_regs 0
function std:stack/load
scoreboard players set r0 vm_regs 1
scoreboard players operation r1 vm_regs = rax vm_regs
function std:stack/store

# 恢复栈
function std:stack/pop_ignore
function std:stack/pop_ignore
```
