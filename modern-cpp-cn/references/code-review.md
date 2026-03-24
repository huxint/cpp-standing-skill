# 代码审查与 clang-tidy 参考

## 审查检查项

### 类型与安全

- [ ] 所有变量声明时初始化
- [ ] 变量默认 `const` / `constexpr`
- [ ] 单参构造函数标 `explicit`
- [ ] 用 `enum class` 不用 plain `enum`
- [ ] 用 `nullptr` 不用 `0` / `NULL`
- [ ] 无 C 风格 cast（用 `static_cast` 等）
- [ ] 无窄化转换
- [ ] Rule of Zero 或 Rule of Five
- [ ] 条件判断用 `==` / `!=` 显式比较，不用 `!` 或隐式 bool

### 接口与资源

- [ ] 返回 expected/optional 的函数标 `[[nodiscard]]`
- [ ] 接口用 span/string_view 而非 const vector&/const string&
- [ ] 无裸 `new`/`delete` — 用 smart pointer / RAII
- [ ] header 中无 `using namespace`
- [ ] header 有 include guard 或 `#pragma once`
- [ ] header 中无不必要的 include（用前向声明）

### 移动与生命周期

- [ ] 移动构造/赋值标 `noexcept`
- [ ] move 后不再使用源对象
- [ ] 无 dangling string_view / span / reference
- [ ] lambda 捕获引用不逃逸作用域

### 并发

- [ ] 锁全用 RAII（lock_guard / scoped_lock / unique_lock）
- [ ] lock_guard 变量有名字（非临时对象）
- [ ] 多锁用 scoped_lock
- [ ] 无 volatile 用于同步

### 性能

- [ ] 热路径无不必要的内存分配
- [ ] 多线程共享数据无 false sharing（`alignas(64)`）
- [ ] 大对象按引用传递
- [ ] 用 `'\n'` 不用 `std::endl`

## clang-tidy 配置

**关键原则：只检查自己的代码，过滤掉第三方库 / 生成代码的噪声。**

`.clang-tidy`（项目根目录）：
```yaml
Checks: >
  -*,
  bugprone-*,
  cppcoreguidelines-*,
  modernize-*,
  performance-*,
  readability-*,
  -modernize-use-trailing-return-type,
  -readability-magic-numbers,
  -cppcoreguidelines-avoid-magic-numbers

# 只检查项目源码，排除第三方 / 生成文件
HeaderFilterRegex: '^(src|include)/.*'

WarningsAsErrors: >
  bugprone-use-after-move,
  bugprone-dangling-handle,
  cppcoreguidelines-pro-type-cstyle-cast,
  modernize-use-nullptr
```

**`HeaderFilterRegex` 是最关键的一行** — 没有它，clang-tidy 会检查所有被 include 的头文件，包括 STL、Boost、protobuf 生成代码等，产生大量不可控的噪声。

排除策略（按构建系统）：

```bash
# 只对项目文件运行（推荐，最干净）
find src include -name '*.cpp' -o -name '*.hpp' | xargs clang-tidy -p build

# 排除特定目录
clang-tidy --header-filter='^(?!.*(third_party|build|generated)).*' src/*.cpp

# CMake 集成
set(CMAKE_CXX_CLANG_TIDY "clang-tidy;--header-filter=src/.*")

# xmake
add_rules("plugin.compile_commands.autoupdate")
-- 然后用 clang-tidy -p .xmake/compile_commands.json
```

常见噪声源及处理：

| 来源 | 症状 | 处理 |
|------|------|------|
| STL header | 大量 modernize 建议 | `HeaderFilterRegex` 排除 |
| protobuf / flatbuffers 生成代码 | 命名 / 风格警告 | 排除 `generated/` 目录 |
| 第三方库 header | cppcoreguidelines 警告 | `HeaderFilterRegex` 排除 |
| 宏展开代码 | 虚假警告 | `// NOLINT` 逐行抑制 |

`// NOLINT` 抑制（仅限确认为误报时用）：
```cpp
auto* p = reinterpret_cast<char*>(buf);  // NOLINT(cppcoreguidelines-pro-type-reinterpret-cast)
```

| 类别 | 策略 |
|------|------|
| bug / UB | 必修，设为 WarningsAsErrors |
| 性能建议 | 评估后决定 |
| 风格建议 | 看团队规范，可选择性关闭 |
