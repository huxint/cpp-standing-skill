# 调试与性能分析参考

## GDB / LLDB 实用技巧

### 常用命令对照

| 操作 | GDB | LLDB |
|------|-----|------|
| 运行 | `run` / `r` | `run` / `r` |
| 断点 | `break func` / `b file:line` | `b func` / `b file:line` |
| 条件断点 | `b func if x > 10` | `b func -c 'x > 10'` |
| 打印 | `print expr` / `p expr` | `p expr` |
| 漂亮打印容器 | `p vec` (需要 pretty-printer) | `p vec` |
| 观察变量变化 | `watch var` | `w set var var` |
| 调用栈 | `bt` / `backtrace` | `bt` |
| 上下帧 | `up` / `down` | `up` / `down` |
| 线程列表 | `info threads` | `thread list` |
| 切换线程 | `thread N` | `thread select N` |
| 内存查看 | `x/16xb ptr` | `memory read ptr -c 16` |

### STL 容器查看

```bash
# GDB — 安装 pretty-printer（大多数发行版自带）
python import sys; sys.path.insert(0, '/usr/share/gcc/python')

# 直接 print
(gdb) p my_vector
# $1 = std::vector of length 3, capacity 4 = {1, 2, 3}

(gdb) p my_map
# $2 = std::map with 2 elements = {["key1"] = "val1", ["key2"] = "val2"}
```

### 核心调试模式

```bash
# 编译加调试信息（不要 strip）
g++ -g -O0 -fsanitize=address,undefined main.cpp -o debug_build

# core dump 分析
ulimit -c unlimited
./crash_program
gdb ./crash_program core

# 附加到运行中的进程
gdb -p <pid>
```

## 读懂 Sanitizer 输出

### ASan（AddressSanitizer）

```
==12345==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x6020000000d4
READ of size 4 at 0x6020000000d4 thread T0
    #0 0x4e5d82 in main /src/main.cpp:10:15      ← 出错位置
    #1 0x7f... in __libc_start_main

0x6020000000d4 is located 4 bytes after 20-byte region [0x6020000000c0,0x6020000000d4)
allocated by thread T0 here:                        ← 分配位置
    #0 0x... in operator new[](unsigned long)
    #1 0x4e5d20 in main /src/main.cpp:8:18
```

关键：看 **`#0` 或 `#1` 的文件名和行号**，对比分配位置和出错位置。

### TSan（ThreadSanitizer）

```
WARNING: ThreadSanitizer: data race (pid=12345)
  Write of size 4 at 0x... by thread T1:          ← 线程 1 写
    #0 worker() /src/main.cpp:15

  Previous read of size 4 at 0x... by thread T2:   ← 线程 2 读
    #0 reader() /src/main.cpp:22

  Location is global 'counter' of size 4           ← 竞争变量
```

关键：找到**两个线程访问同一位置**的堆栈，加锁或改用 atomic。

### UBSan（UndefinedBehaviorSanitizer）

```
/src/main.cpp:10:5: runtime error: signed integer overflow:
2147483647 + 1 cannot be represented in type 'int'
```

直接告诉你行号和具体 UB 类型。

## 性能分析

### perf（Linux）

```bash
# 采样 CPU 热点
perf record -g ./myapp
perf report

# 统计 cache miss、branch miss 等
perf stat -e cache-misses,cache-references,branch-misses ./myapp

# 火焰图
perf script | stackcollapse-perf.pl | flamegraph.pl > flame.svg
```

### Valgrind

```bash
# 内存泄漏检测（比 ASan 慢 20-50x，但更详细）
valgrind --leak-check=full --show-reachable=yes ./myapp

# 缓存分析
valgrind --tool=cachegrind ./myapp
cg_annotate cachegrind.out.*

# 调用图分析
valgrind --tool=callgrind ./myapp
kcachegrind callgrind.out.*  # GUI 查看
```

### 基准测试

```cpp
// Google Benchmark 模式（框架无关的核心思想）
// 1. 隔离被测代码
// 2. 防止编译器优化掉结果
// 3. 多次运行取统计

// 防止优化掉的关键技巧
void escape(void* p) {
    asm volatile("" : : "g"(p) : "memory");
}

void clobber() {
    asm volatile("" : : : "memory");
}

// 简易计时
auto start = std::chrono::high_resolution_clock::now();
do_work();
auto end = std::chrono::high_resolution_clock::now();
auto us = std::chrono::duration_cast<std::chrono::microseconds>(end - start).count();
```

## 调试策略

| 问题类型 | 首选工具 |
|----------|---------|
| 崩溃 / 段错误 | ASan + GDB core dump |
| 内存泄漏 | ASan（`detect_leaks=1`）或 Valgrind |
| 数据竞争 | TSan |
| 未定义行为 | UBSan |
| 性能瓶颈 | perf → 火焰图 |
| Cache 效率 | perf stat / Cachegrind |
| 逻辑错误 | 条件断点 + watch |
