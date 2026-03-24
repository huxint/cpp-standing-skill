# 命名规范与代码风格参考

## 总则

选一种风格，全项目统一。以下是主流 C++ 项目（STL、Boost、Google、LLVM）的共识区：

## 类型与变量

| 元素 | 风格 | 示例 |
|------|------|------|
| 类 / 结构体 / 枚举 | `PascalCase` | `HttpClient`、`OrderStatus` |
| 函数 / 方法 | `snake_case` 或 `camelCase` | `find_user()` / `findUser()` |
| 变量 | `snake_case` | `user_count`、`max_retry` |
| 成员变量 | `snake_case` + 后缀 `_` | `name_`、`data_` |
| 常量 / constexpr | `kPascalCase` 或 `ALL_CAPS` | `kMaxRetry` / `MAX_RETRY` |
| 模板参数 | `PascalCase` | `typename ValueType` |
| 概念 (concept) | `PascalCase` | `Hashable`、`Serializable` |
| 命名空间 | `snake_case`，短 | `net`、`io`、`detail` |
| 宏（尽量不用） | `ALL_CAPS` + 项目前缀 | `MYLIB_ASSERT(x)` |
| 枚举值 | `PascalCase` | `Color::DarkRed` |
| 文件名 | `snake_case` | `http_client.hpp`、`http_client.cpp` |

## 关键规则

```cpp
// 类型 vs 变量 — 一眼能分清
class UserService {};       // PascalCase = 类型
UserService user_service;   // snake_case = 变量

// 成员变量带尾缀 — 和局部变量不混
class Foo {
    int count_;             // 成员
    void bar(int count) {   // 参数，不撞名
        count_ = count;
    }
};

// 概念首字母大写 + 形容词化
template<typename T>
concept Printable = requires(T t) { std::print("{}", t); };

// 命名空间短而准，避免 utils / misc / common 这种垃圾桶命名
namespace http {}
namespace db {}
namespace detail {}  // 仅内部实现
```

## 不要

- `m_` 前缀（Java 遗风，C++ 社区倾向后缀 `_`）
- 匈牙利命名（`iCount`、`strName`）— 类型系统已经够强
- 缩写除非是领域共识（`ctx` OK、`usrSvc` 不行）
- 单字母变量除了循环变量 `i,j,k` 和 lambda 短参数

## 头文件扩展名

| 扩展名 | 含义 |
|--------|------|
| `.hpp` | C++ header（推荐，和 C 的 `.h` 区分） |
| `.h` | 也行，很多项目用 |
| `.ipp` / `.tpp` | 模板实现文件（可选） |

## 显式比较（禁止隐式 bool / 取反）

**不用** `!` 取反和隐式 bool 转换，**始终用 `==` / `!=` 显式比较**：

```cpp
// 指针
if (ptr != nullptr) {}     // OK
if (ptr == nullptr) {}     // OK
if (ptr) {}                // 不要 — 隐式 bool
if (!ptr) {}               // 不要 — 取反

// optional
if (opt.has_value()) {}              // OK
if (opt == std::nullopt) {}          // OK
if (!opt) {}                         // 不要

// expected
if (result.has_value()) {}           // OK
if (result.has_value() == false) {}  // OK
if (!result) {}                      // 不要

// 容器
if (vec.empty() == false) {}  // OK
if (vec.size() != 0) {}      // OK
if (!vec.empty()) {}          // 不要

// error_code
if (ec == std::error_code{}) {}  // OK — 显式比较无错误
if (!ec) {}                      // 不要

// 整数 / 枚举
if (count != 0) {}    // OK
if (count) {}         // 不要
```

原因：显式比较意图更清晰，在 code review 时一眼可读，减少类型转换歧义。

## 类型转换：禁止 C 风格，用 C++ cast

```cpp
// C 风格 — 禁止（绕过类型系统，什么都能转，出事没警告）
int x = (int)3.14;
void* p = (void*)&obj;

// C++ cast — 每种有明确语义，编译器能检查
int x = static_cast<int>(3.14);          // 值转换（已知安全的类型间）
Base* b = dynamic_cast<Base*>(derived);  // 多态向下转（运行时检查）
const int* cp = &x;
int* mp = const_cast<int*>(cp);          // 去 const（极少用，通常是设计问题）
auto* rp = reinterpret_cast<char*>(&x);  // 底层位重解释（仅底层场景）
```

选择顺序：`static_cast` > `dynamic_cast` > `const_cast` > `reinterpret_cast`。
能用 `static_cast` 解决的不要用后面的。`reinterpret_cast` 只在序列化/网络/硬件交互时才需要。

## std:: 前缀

`size_t`、`int32_t`、`uint64_t` 等固定宽度类型**始终带 `std::` 前缀**：

```cpp
std::size_t count = vec.size();      // OK
std::int32_t code = get_code();      // OK
std::uint64_t id = get_id();         // OK

size_t count = vec.size();           // 不要 — 依赖全局命名空间泄漏
int32_t code = get_code();           // 不要
```

原因：`size_t` 等在 C 头文件中被引入全局命名空间是实现细节，不是标准保证。`std::size_t` 才是正确、可移植的写法。
