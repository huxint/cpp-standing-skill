---
name: modern-cpp-cn
description: >
  现代 C++ (C++20/23/26) 工程实践指南。写、审查、重构 C++ 代码时使用。
  涵盖：错误处理、API 设计、容器、ranges、编译期、属性、并发、架构、
  命名、设计模式、编译加速、clang-tidy、常见陷阱。
  只要在写 C++ 代码就应参考此指南。
---

# Modern C++ 工程实践指南

原则：**复杂性限制在边界，简单性留在内部。** 优先级：可读 > 正确 > 性能 > 炫技。

**跨平台优先**：能用标准 C++ / 跨平台库解决的，不用平台特有 API（`Win32`、`POSIX` 专属等），除非用户明确要求。

**正确 → 简洁 + 高效**：正确性是前提，在此基础上同时追求简洁与高效，二者并重而非取舍。优先使用更新的标准设施替代旧方案——新设施往往兼具更安全、更简洁、更高效。

**复杂即信号**：当实现开始变复杂（深层嵌套、多重条件、大量样板代码），先停下来思考是否有更合适的设计模式或抽象能简化结构，再继续写代码。参考 `references/design-patterns.md`。

**不要无脑优化**：编译器已经很聪明（内联、常量折叠、循环展开、RVO/NRVO），大多数"手动优化"是多余的甚至有害的。每次优化前先问三个问题：**做什么**（确认瓶颈在哪）、**为什么**（有性能数据支撑吗）、**怎么做**（改完能测量到提升吗）。没有 profiling 数据的优化是猜测，不是工程。

> 详见下方「现代替代速查」表

## references/ 目录

| 文件 | 内容 |
|------|------|
| `api-design.md` | 参数传递、Rule of 0/5、deducing this、using 别名、std:: 前缀 |
| `architecture.md` | 目录结构、分层图、依赖反转、target 拆分 |
| `code-review.md` | 25+ 审查检查项、clang-tidy 配置与噪声过滤 |
| `concurrency.md` | 锁、协程、stdexec sender/receiver 完整示例 |
| `design-patterns.md` | 7 种 GoF → 现代替代，含完整代码 |
| `naming-style.md` | 命名表、显式比较、C++ cast、std:: 前缀 |
| `pitfalls.md` | 17 个常见陷阱（移动/生命周期/初始化/并发/const） |
| `build.md` | PCH/Unity/ccache 多构建系统配置、工程配置模板 |
| `tips.md` | 无符号安全比较、exchange、IILE、erase_if、fold 表达式等实用技巧 |
| `testing.md` | TDD 循环、测试分层、隔离/确定性、Mock vs Fake、防 flaky、sanitizer 配合 |
| `modules.md` | C++20 模块语法、分区、构建系统配置、编译器现状、迁移策略 |
| `package-management.md` | vcpkg / Conan / FetchContent / xmake 包管理对比与配置 |
| `smart-pointers.md` | 自定义 deleter、enable_shared_from_this、weak_ptr 缓存、Type Erasure |
| `memory.md` | PMR、arena allocator、SSO、内存对齐、false sharing |
| `coroutines.md` | promise_type、自定义 task/generator、co_await 机制、HALO 优化 |
| `debugging.md` | GDB/LLDB 命令、sanitizer 输出解读、perf 火焰图、Valgrind |
| `abi.md` | Pimpl ABI 防火墙、inline namespace 版本化、symbol visibility |
| `serialization.md` | bit_cast、字节序、二进制协议、跨平台序列化 |
| `documentation.md` | 注释原则、Doxygen 风格、TODO/FIXME 规范 |

---

## 1. 错误处理

- **边界**：`std::expected<T, E>` — 显式、可组合
- **内部**：可用 exception — 不跨边界传播
- **同一层不混用** bool / error_code / exception / expected

```cpp
std::expected<User, Error> find_user(int id) {
    if (id <= 0) return std::unexpected(Error::InvalidId);
    // ...
}

// 链式（C++23）
find_user(id)
    .transform([](User u) { return u.name; })
    .or_else([](Error e) -> std::expected<std::string, Error> {
        log(e); return std::unexpected(e);
    });
```

---

## 2. API 设计

> 详见 `references/api-design.md`

- 小类型 by value，大类型 `const&`，sink 参数 by value + move
- 接口用 `span` / `string_view`，不用 `const vector&` / `const string&`
- 单参构造函数 `explicit`；Rule of Zero 优先，Rule of Five 时移动必须 `noexcept`
- `struct` = 纯数据，`class` = 有不变量
- `using` 别名让复杂类型可读，集中定义在 `types.hpp`
- deducing this（C++23）消灭 const/ref 重载

---

## 3. 容器与数据结构

| 场景 | 推荐 |
|------|------|
| 小 key-value（<1000） | `std::flat_map` |
| 大 key-value | `std::unordered_map` |
| 有序 + 频繁增删 | `std::map` |
| 多维数组视图 | `std::mdspan` |
| 固定大小 | `std::array` |
| 默认 | `std::vector` |

热路径优先 SoA：

```cpp
// AoS — cache 差          // SoA — cache 好
struct Order {              struct Orders {
  int id;                     vector<int> ids;
  string name;                vector<string> names;
  double price;               vector<double> prices;
};                          };
```

对齐：大成员在前减 padding。`-Wpadded` 检查。

---

## 4. Ranges

管道替代手写循环（C++20 引入，C++23 补全）：

```cpp
auto result = data
    | views::filter([](int x) { return x % 2 == 0; })
    | views::transform([](int x) { return x * 10; })
    | ranges::to<vector>();
```

C++23 新增：`zip`、`chunk`、`slide`、`join`、`std::generator`。

---

## 5. 编译期

```cpp
// constexpr — 编译期算完，运行时零成本
constexpr auto lookup = [] {
    std::array<int, 256> t{};
    for (int i = 0; i < 256; ++i) t[i] = i * i;
    return t;
}();

// consteval — 强制编译期
consteval int must_ct(int x) { return x * 2; }

// if consteval — 编译期/运行期分支
constexpr int f(int x) {
    if consteval { return precise(x); }
    else { return fast(x); }
}

// concepts — 替代 SFINAE，报错更清晰
template<typename T>
concept Numeric = std::integral<T> || std::floating_point<T>;
```

---

## 6. 属性

```cpp
// 安全级
[[nodiscard("handle error")]] expected<int, Error> parse(string_view s);
[[maybe_unused]] int debug_counter = 0;
[[fallthrough]];

// 性能级
if (error != 0) [[unlikely]] { handle_error(); }
[[no_unique_address]] Empty alloc;

// 高级（错了是 UB）
[[assume(n > 0)]];
void f(int* __restrict a, int* __restrict b, int n) noexcept;
```

---

## 7. 并发

> 详见 `references/concurrency.md`

- RAII 锁：`lock_guard`（单锁）/ `scoped_lock`（多锁）/ `unique_lock`（条件等待）
- 简单信号：`atomic::wait/notify`
- stdexec（P2300）：`just | then | when_all | on(scheduler)`
- 新项目可用 NVIDIA/stdexec；存量用 Boost.Asio + `co_await` 过渡

---

## 8. 架构

> 详见 `references/architecture.md`

- IO / 逻辑分离：核心逻辑纯函数，IO 在边界
- Pimpl 编译防火墙：改 Impl 不触发全项目重编
- `variant` + `visit` 替代继承（类型集合有限时）
- 模板分层：非模板核心 + 模板薄壳，减少实例化

---

## 9. 命名与风格

> 详见 `references/naming-style.md`

- 类型 `PascalCase`，变量/函数 `snake_case`，成员 `name_`
- **显式比较**：`ptr != nullptr`、`opt.has_value()`，不用 `!` / 隐式 bool
- **C++ cast**：`static_cast > dynamic_cast > const_cast > reinterpret_cast`，禁 C 风格
- **std:: 前缀**：`std::size_t`、`std::int32_t`、`std::uint64_t`
- 命名空间短（`net`、`db`），文件 `snake_case.hpp`

---

## 10. 项目架构

> 详见 `references/architecture.md`

分层 `api → service → core ← infra ← common`，依赖向下，core 通过 concept 反转。每层独立 target，public header 只暴露接口 + 前向声明。

---

## 11. 设计模式

> 详见 `references/design-patterns.md`

| 需求 | 现代替代 |
|------|----------|
| 多态 | `variant` + `visit` |
| 策略 | 模板 / lambda |
| Mixin | `deducing this` |
| 运行时多态无继承 | Type Erasure |
| 链式构造 | `deducing this` Builder |
| 事件 | `Signal<Args...>` |
| 单例 | 构造 + 引用注入 |

---

## 12. 编译加速

> 详见 `references/build.md`

必做：**PCH**（STL/第三方）+ **Ninja** + **ccache** + 并行编译。
高收益：**Unity Build**（2-5x）、减少 include（前向声明 + IWYU）。
架构级：分 target、pimpl 隔离、Modules（详见 `references/modules.md`）。

---

## 13. 审查与 clang-tidy

> 详见 `references/code-review.md`

审查：初始化 / const / explicit / enum class / 显式比较 / Rule of 0|5 / `[[nodiscard]]` / span / 无裸 new / noexcept 移动 / RAII 锁。

clang-tidy：**`HeaderFilterRegex: '^(src|include)/.*'`** 只检查项目代码。bug/UB 设 WarningsAsErrors。

---

## 14. 输出

`std::print` 替代 iostream / printf。日志用 spdlog / fmt。iostream 时用 `'\n'` 不用 `endl`。

---

## 15. 工程配置

> 详见 `references/build.md`

通用原则：Debug 开 ASan+UBSan，Release `-O2`，始终 `-Wall -Wextra -Werror`，CI 加 `-Wconversion -Wshadow`。

---

## 16. 测试

> 详见 `references/testing.md`

- TDD：修 bug 前**必须先写复现测试**
- 隔离：依赖注入，无全局状态，每个测试独立
- 确定性：不用 `sleep`、不依赖真实时间/网络/文件系统
- Mock 适度：≤3 个，过多说明被测代码耦合太重
- CI 必跑 ASan + UBSan；并发代码加 TSan

---

## 17. 陷阱

> 详见 `references/pitfalls.md`

- **move 后使用** / **move const**（静默拷贝）/ **移动缺 noexcept**（vector 退化拷贝）
- **view/span 悬空** / **lambda 引用逃逸** / **range-for 临时对象**
- **未命名 lock_guard**（立即销毁）/ **volatile ≠ 同步**
- **const 成员阻止移动** / **cast away const = UB**

---

## 现代替代速查

| 旧 | 新（优先） | 原因 |
|-----|-----------|------|
| `std::thread` | `std::jthread` | 自动 join + `stop_token` 协作取消 |
| `std::function` | `std::move_only_function` | 支持 move-only callable，无拷贝开销 |
| `union` | `std::variant` | 类型安全，编译器检查 visit 完备性 |
| `void*` | `std::any` | 类型安全擦除，`any_cast` 有检查 |
| `new` / `delete` | `std::unique_ptr` / `make_unique` | RAII，零开销，无泄漏 |
| `T* + size` | `std::span<T>` | 边界安全，自带 size |
| `const string&` | `std::string_view` | 零拷贝，接受 literal/string/子串 |
| `const vector<T>&` | `std::span<const T>` | 接受 array/vector/C 数组 |
| C 数组 | `std::array` | 值语义，支持 STL 算法 |
| `printf` / `cout` | `std::print` / `std::format` | 类型安全 + 性能 |
| `atoi` / `strtol` | `std::from_chars` | 无分配、无 locale、报错清晰 |
| `sprintf` | `std::format_to` | 无缓冲区溢出 |
| `__FILE__` / `__LINE__` | `std::source_location` | 标准、可传参、consteval |
| 平台 backtrace | `std::stacktrace` | 跨平台（C++23） |
| `reinterpret_cast` 位转换 | `std::bit_cast` | constexpr、无 UB |
| 手写位操作 | `<bit>`: `popcount`/`countl_zero`/`byteswap` | 标准、编译器可优化 |
| 运行时字节序检测 | `std::endian` | 编译期常量 |
| `static_cast<int>(enum)` | `std::to_underlying` | 意图更清晰 |
| `find() != end()` | `.contains()` | 一行替两行（C++20 set/map, C++23 string） |
| `std::sort(v.begin(), v.end())` | `std::ranges::sort(v)` | 更简洁，约束更严 |
| `std::map`（小集合） | `std::flat_map` | cache 友好（C++23） |
| 手写 `ssize` | `std::ssize(container)` | 有符号 size，防混用警告 |
| `lock` + `unlock` | `std::scoped_lock` | RAII，防忘记 unlock |
| `std::bind` | lambda | 更可读、更高效、可内联 |
| `std::auto_ptr` | `std::unique_ptr` | 早已废弃，无歧义所有权 |
| `__builtin_unreachable()` | `std::unreachable()` | 标准、跨平台（C++23） |

---

## C++23 速查

| 特性 | 用途 |
|------|------|
| `expected` | 错误处理 |
| `print` | 替代 cout/printf |
| `deducing this` | 消灭重载 |
| `string::contains` | 替代 find!=npos |
| `mdspan` | 多维视图 |
| `zip/chunk` | ranges 增强 |
| `generator` | 协程序列 |
| `flat_map` | cache 友好字典 |
| `if consteval` | 编译/运行分支 |
| `auto(x)` | 强制拷贝 |

## C++26 速查

| 特性 | 行动 |
|------|------|
| `std::execution` | 可用 stdexec 库 |
| Reflection / Pattern Matching / Contracts | 观望 |
