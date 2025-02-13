[< 返回](./Home.md)
# 调用约定

## 参数传递

### **寄存器传递**
- 前 **4** 个参数使用以下寄存器传递：
    - 第 1 个参数 → `r0`
    - 第 2 个参数 → `r1`
    - 第 3 个参数 → `r2`
    - 第 4 个参数 → `r3`
- 其余参数通过栈传递。

### **栈传递**
- 超出寄存器数量的参数按 **从右到左** 顺序压入栈。

示例：调用`foo:foo(1, 2, 3, 4, 5, 6)`
```mcfunction
# 寄存器参数
scoreboard players set r0 vm_regs 1
scoreboard players set r1 vm_regs 2
scoreboard players set r2 vm_regs 3
scoreboard players set r3 vm_regs 4
# 超出的使用栈传递
scoreboard players set t0 vm_regs 6
function std:stack/push_t0
scoreboard players set t0 vm_regs 5
function std:stack/push_t0

function foo:foo
```

## 返回值
- **返回值** 存储在 `rax`。

## 调用者 / 被调用者 约定

### **调用者**
- 负责保存 **调用者保存寄存器** (`rax, r0, r1, r2, r3, t0, t1, t2, t3`)。
- 按照调用约定传递参数。

### **被调用者**
- `clang-mc` 没有**被调用者保存的寄存器**。
- 处理返回值。
- 确保栈平衡。

## 栈布局

调用时，栈的结构如下（高地址 → 低地址）：

```
+---------------------+  <- 栈顶 (地址较高)
|  被调用者保存寄存器 |
+---------------------+
|   栈上传递的参数   |
+---------------------+
|  调用者保存寄存器  |
+---------------------+  <- 栈底 (地址较低)
```

被调用者需要确保在所有方法退出的路径上的**栈平衡**。

具体来说：
```mcfunction
...
# 函数调用前，rsp为4
function foo:foo
# 函数调用后，rsp为4
...
```

与寄存器传递的参数不同，使用栈传递参数的时，被调用者**不应修改/弹出这些参数**。

具体来说：
```mcfunction
...
# 函数调用前，栈中为[1, 2, 3, 4, 5, 6]
function foo:foo
# 函数调用后，栈中依然为[1, 2, 3, 4, 5, 6]
...
```

为了实现栈平衡，被调用者应该在所有方法退出路径前清理资源。

示例：
```mcfunction
...
# 清理资源
execute if score rax vm_regs matches -1 run function std:stack/pop_ignore
execute if score rax vm_regs matches -1 run return 0
...
```

## 例子

```mcfunction
# 示例: 调用 `void foo:foo(int a, int b)`
scoreboard players set r0 vm_regs 123
scoreboard players set r1 vm_regs 456
function foo:foo
```

## 注意事项
- 调用函数前，确保所有调用者保存寄存器的值已备份，否则可能会被覆盖。
- 确保所有函数返回前，栈已恢复到调用前的状态，否则可能导致栈不平衡错误。
- 如果函数有多个返回路径，所有路径都需要正确清理栈。
