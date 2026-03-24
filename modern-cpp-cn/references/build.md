# 编译加速与工程配置参考

## PCH（预编译头）

| 构建系统 | 配置 |
|----------|------|
| CMake | `target_precompile_headers(target PRIVATE <vector> <string>)` |
| Meson | `pch: 'pch/pch.h'` |
| xmake | `set_pcheader("pch.h")` |
| Bazel | `cc_library(copts=["-include", "pch.h"])` |

只放 STL / 第三方库，不放项目头文件。

## Ninja + ccache

```bash
# CMake
cmake -G Ninja -DCMAKE_CXX_COMPILER_LAUNCHER=ccache ..
# Meson（默认 Ninja）
meson setup build
# xmake
xmake f --ccache=y
```

## Unity Build（2-5x 提升）

| 构建系统 | 配置 |
|----------|------|
| CMake | `set_target_properties(target PROPERTIES UNITY_BUILD ON)` |
| Meson | `unity: 'on'` |
| xmake | `add_rules("c++.unity_build")` |

## 减少 include

- header 中用前向声明，.cpp 中才 include
- IWYU（include-what-you-use）自动清理

## 架构级

- 分 target：core / utils / feature / app
- 上层不 include 下层实现
- 模块边界用 pimpl 隔离

## Modules

MSVC 可用，GCC/Clang 进步中。xmake 支持较早。当前：modules + include 混用。

---

## 工程配置模板

### CMake

```cmake
target_compile_options(target PRIVATE
    -Wall -Wextra -Wpedantic -Werror
    $<$<CONFIG:Debug>:-fsanitize=address,undefined -g>
    $<$<CONFIG:Release>:-O2 -DNDEBUG>
)
target_link_options(target PRIVATE
    $<$<CONFIG:Debug>:-fsanitize=address,undefined>
)
```

### Meson

```meson
project('app', 'cpp', default_options: ['cpp_std=c++23', 'warning_level=3', 'werror=true'])
if get_option('buildtype') == 'debug'
  add_project_arguments('-fsanitize=address,undefined', language: 'cpp')
  add_project_link_arguments('-fsanitize=address,undefined', language: 'cpp')
endif
```

### xmake

```lua
set_languages("c++23")
set_warnings("all", "extra", "pedantic")
set_policy("build.warning", true)
if is_mode("debug") then
    add_cxflags("-fsanitize=address,undefined")
    add_ldflags("-fsanitize=address,undefined")
end
```

### 通用原则

- Debug 必开 ASan + UBSan
- Release `-O2`（`-O3` 收益小，偶尔出问题）
- 始终 `-Wall -Wextra -Werror`
- CI 加 `-Wconversion -Wshadow`
