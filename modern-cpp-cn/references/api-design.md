# API 设计参考

## 参数传递规则

| 类型大小 | 传法 | 示例 |
|----------|------|------|
| 小且廉价拷贝（≤2 words） | by value | `int`、`double`、`char`、`string_view`、`span` |
| 大且只读 | `const&` | `const string&`、`const vector<T>&` |
| 要"吃掉"（sink） | by value + move | `void set_name(string name) { name_ = move(name); }` |
| 可选/可空 | `optional<T>` 或 `T*`（非拥有） | `optional<int> limit` |
| 只读连续数据 | `span<const T>` | 替代 `const vector<T>&` / `T* + size` |

## class vs struct

```cpp
// struct — 所有成员独立，无不变量，纯数据聚合
struct Point { double x; double y; };
struct Config { int timeout; string host; };

// class — 有不变量需要维护，成员间有约束关系
class Date {
    int year_, month_, day_;  // 需要确保合法日期
public:
    Date(int y, int m, int d);
};
```

规则：**struct = 数据包，class = 有行为/约束的抽象**。

## explicit 单参构造函数

```cpp
struct Meter {
    explicit Meter(double v) : value(v) {}
    double value;
};

Meter m = 3.0;     // 编译错误 — 防止意外隐式转换
Meter m(3.0);      // OK
Meter m{3.0};      // OK
```

除非你**刻意**要支持隐式转换（如 `string_view` 从 `const char*`），否则单参构造函数必须 `explicit`。

## Rule of Zero / Five

```cpp
// Rule of Zero — 优先。不管理资源，让编译器生成全部特殊成员
struct Employee {
    string name;
    int id;
    // 编译器自动生成：析构、拷贝构造/赋值、移动构造/赋值
};

// Rule of Five — 管理资源时，五个全写
class Buffer {
    unique_ptr<char[]> data_;
    size_t size_;
public:
    ~Buffer();
    Buffer(const Buffer&);
    Buffer& operator=(const Buffer&);
    Buffer(Buffer&&) noexcept;              // 移动构造必须 noexcept
    Buffer& operator=(Buffer&&) noexcept;   // 移动赋值必须 noexcept
};
```

注意：移动构造/赋值**必须标 `noexcept`**，否则 `vector` 扩容时不会用移动而用拷贝。

## 参数类型选择

| 场景 | 用 | 不用 |
|------|-----|------|
| 只读连续数据 | `std::span<const T>` | `const vector<T>&` / `T* + size` |
| 只读字符串 | `std::string_view` | `const string&` |
| 可空值 | `std::optional<T>` | `T*` / `bool + T` |
| 所有权转移 | `std::unique_ptr<T>` | 裸指针 |
| 共享所有权 | `std::shared_ptr<T>`（慎用） | 全局变量 |

## 类型安全：强类型包装

```cpp
struct UserId { int value; };
struct OrderId { int value; };

// 不会混淆参数
void process(UserId user, OrderId order);
```

## deducing this（C++23）— 消灭重复重载

当你需要同时支持 const / non-const / rvalue 时，用 deducing this 替代 4 份重载：

```cpp
struct Container {
    std::vector<int> data;

    // 一份替代四份重载
    decltype(auto) get(this auto&& self, int i) {
        return std::forward<decltype(self)>(self).data[i];
    }

    // 链式 API
    auto&& add(this auto&& self, int x) {
        self.data.push_back(x);
        return std::forward<decltype(self)>(self);
    }
};
```

适用：getter、链式 API、wrapper、mixin、iterator facade。
不适用：简单函数、不关心 const/ref 差异的场景。

## 递归 lambda

```cpp
auto fib = [](this auto&& self, int n) -> int {
    if (n <= 1) return n;
    return self(n - 1) + self(n - 2);
};
```

## 类型别名（using）

复杂类型名不直观时，用 `using` 声明语义清晰的别名。**用 `using`，不用 `typedef`。**

```cpp
// 让回调类型可读
using OnComplete = std::function<void(std::expected<Response, Error>)>;
using UserId = std::int64_t;
using Timestamp = std::chrono::steady_clock::time_point;
using Headers = std::flat_map<std::string, std::string>;

// 模板别名
template<typename T>
using Vec = std::vector<T>;

template<typename T>
using Result = std::expected<T, Error>;
```

### 项目级类型别名管理

集中定义在一个头文件中，带命名空间隔离：

```cpp
// include/project/types.hpp
#pragma once
#include <cstdint>
#include <expected>
#include <functional>
#include <string>

namespace project {

// 基础类型别名
using Id = std::int64_t;
using Bytes = std::vector<std::byte>;

// 错误处理
enum class Error { NotFound, InvalidInput, Timeout };

template<typename T>
using Result = std::expected<T, Error>;

// 回调
using Callback = std::function<void(Result<void>)>;

}  // namespace project
```

规则：
- 一个项目一个 `types.hpp`，全局共享的别名放这里
- 模块私有的别名放在模块自己的头文件中，不进 `types.hpp`
- 别名必须带命名空间，不要在全局作用域定义

### std:: 前缀

> 详见 `naming-style.md` — `std::size_t`、`std::int32_t` 等固定宽度类型始终带 `std::` 前缀。
