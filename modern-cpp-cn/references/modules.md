# C++20 Modules 参考

## 现状

| 编译器 | 命名模块 | Header Units | 分区 |
|--------|---------|-------------|------|
| MSVC 19.28+ | 完整 | 完整 | 完整 |
| GCC 14+ | 基本可用 | 实验性 | 可用 |
| Clang 16+ | 基本可用 | 实验性 | 可用 |

| 构建系统 | 支持 |
|----------|------|
| CMake 3.28+ | `FILE_SET CXX_MODULES`（需 Ninja ≥1.11） |
| CMake 3.25–3.27 | 实验性 API |
| xmake | 较早支持，`add_rules("c++.modules")` |
| Meson | 实验性 |
| Bazel | 有限 |

**策略**：新项目可尝试；存量项目 modules + include 混用，逐步迁移。

## 模块类型

```
├── 命名模块接口单元 (.cppm/.ixx)  — export 声明
├── 模块实现单元 (.cpp)            — 定义，不 export
├── 模块分区 (.cppm)               — 内部拆分
└── Header Units                   — 桥接传统头文件
```

## 基本语法

### 命名模块

```cpp
// math.cppm — 接口单元
export module math;

export int add(int a, int b) { return a + b; }
export constexpr double pi = 3.14159;

int internal_helper() { return 42; }  // 模块私有，外部不可见
```

```cpp
// main.cpp — 消费方
import math;

int main() {
    auto result = add(2, 3);  // OK
    // internal_helper();     // 编译错误 — 未 export
}
```

### 接口 + 实现分离

```cpp
// math.cppm — 接口
export module math;
export int add(int a, int b);

// math.cpp — 实现
module math;
int add(int a, int b) { return a + b; }
```

### 模块分区

大模块内部拆分，对外仍是一个模块：

```cpp
// math-core.cppm — 分区
export module math:core;
export int add(int a, int b) { return a + b; }

// math-types.cppm — 分区
export module math:types;
export struct Vec2 { double x, y; };

// math.cppm — 主接口，聚合分区
export module math;
export import :core;   // 重新 export 分区
export import :types;
```

### Global Module Fragment — 桥接宏和传统头文件

`import` **不传递宏**。需要宏时用全局模块片段：

```cpp
module;                    // 全局模块片段开始
#include <cassert>         // 宏在此可用
#include <cjson/cJSON.h>   // C 库头文件

export module mymod;

export void check(int x) {
    assert(x > 0);         // 宏可用
}
```

### Header Units — 渐进迁移

```cpp
import <vector>;       // 标准库 header unit
import <string>;
import "legacy.h";     // 项目头文件作为 header unit

// 注意：header unit 不传递宏
```

## 构建系统配置

### CMake 3.28+

```cmake
cmake_minimum_required(VERSION 3.28)
project(myproject LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 20)

add_library(math)
target_sources(math
    PUBLIC
        FILE_SET CXX_MODULES FILES
            src/math.cppm
            src/math-core.cppm
    PRIVATE
        src/math-impl.cpp
)

add_executable(myapp main.cpp)
target_link_libraries(myapp PRIVATE math)
```

需要 Ninja ≥1.11 或 MSBuild 作为生成器。

### xmake

```lua
target("math")
    set_kind("static")
    set_languages("c++20")
    add_rules("c++.modules")
    add_files("src/math.cppm", "src/math-core.cppm")
    add_files("src/math-impl.cpp")

target("myapp")
    set_kind("binary")
    add_deps("math")
    add_files("main.cpp")
```

### 手动编译（调试用）

```bash
# Clang
clang++ -std=c++20 --precompile math.cppm -o math.pcm
clang++ -std=c++20 -fmodule-file=math=math.pcm -c math.cpp -o math.o
clang++ -std=c++20 -fmodule-file=math=math.pcm main.cpp math.o -o prog

# GCC (≥14)
g++ -std=c++20 -fmodules-ts math.cppm -c -o math.o
g++ -std=c++20 -fmodules-ts main.cpp math.o -o prog
```

## 包装 C 库

```cpp
module;
#include <cjson/cJSON.h>

export module cjson;
export using ::cJSON;
export using ::cJSON_Parse;
export using ::cJSON_Delete;
```

## 常见错误

| 错误 | 原因 | 解决 |
|------|------|------|
| `module 'X' not found` | BMI（.pcm/.gcm）缺失 | 先编译接口单元；检查 `-fmodule-file=` |
| `cannot import header in module` | 模块作用域内 `#include` | 移到全局模块片段或用 `import` |
| `redefinition of module` | 多文件声明同一模块 | 每个模块只能有一个主接口单元 |
| 宏不可用 | `import` 不传递宏 | 用全局模块片段 `#include` |
| ODR 违规 | 跨分区重复 export | 每个名字只 export 一次 |
| 陈旧 BMI 缓存 | .pcm/.gcm 未重建 | clean build 或检查依赖链 |

## 迁移策略

1. **不要全量迁移**——modules + include 混用是正常状态
2. 从叶子模块开始（无依赖或依赖最少的）
3. 先把稳定的公共接口转为 module，内部实现保持 include
4. C 库用全局模块片段包装
5. 保持 CI 同时跑 module 和非 module 构建，直到迁移完成

## 何时用 / 何时不用

| 场景 | 建议 |
|------|------|
| 新项目，MSVC 或最新 GCC/Clang | 可用命名模块 |
| 需要跨平台多编译器 | 暂时 include 为主，modules 试点 |
| 大型存量代码库 | 逐步迁移叶子模块 |
| 第三方库不支持 modules | 全局模块片段包装或继续 include |
| Header-only 库 | 暂不迁移（收益小） |
