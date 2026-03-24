# ABI 稳定性参考

## 什么是 ABI 问题

ABI（Application Binary Interface）决定了编译后的二进制如何交互。ABI 破坏 = 重新编译所有依赖方。

**ABI 包含**：函数签名 mangling、类布局（成员偏移、vtable）、异常传递、调用约定。

## 常见 ABI 破坏操作

| 操作 | 破坏 ABI？ | 原因 |
|------|-----------|------|
| 添加公共成员变量 | 是 | 改变 `sizeof` 和成员偏移 |
| 添加虚函数 | 是 | 改变 vtable 布局 |
| 修改虚函数顺序 | 是 | vtable 索引变化 |
| 删除/重命名公共成员 | 是 | 符号消失 |
| 添加非虚成员函数 | 否 | 不影响布局 |
| 修改函数实现 | 否 | 二进制兼容 |
| 添加枚举值（末尾） | 通常安全 | 不改变已有值 |
| 修改默认参数值 | 否（运行时） | 默认参数在调用方编译 |

## Pimpl — ABI 防火墙

```cpp
// widget.hpp — 公共头文件（ABI 稳定）
#pragma once
#include <memory>

class Widget {
public:
    Widget();
    ~Widget();
    Widget(Widget&&) noexcept;
    Widget& operator=(Widget&&) noexcept;

    void do_stuff();
    int get_value() const;

private:
    struct Impl;
    std::unique_ptr<Impl> impl_;  // 大小固定：一个指针
};

// widget.cpp — 实现（随便改，不影响 ABI）
#include "widget.hpp"
#include <vector>
#include <string>

struct Widget::Impl {
    std::vector<int> data;   // 添加成员不破坏 ABI
    std::string name;
    int cached_value = 0;

    void compute() { cached_value = /* ... */ 42; }
};

Widget::Widget() : impl_(std::make_unique<Impl>()) {}
Widget::~Widget() = default;
Widget::Widget(Widget&&) noexcept = default;
Widget& Widget::operator=(Widget&&) noexcept = default;

void Widget::do_stuff() { impl_->compute(); }
int Widget::get_value() const { return impl_->cached_value; }
```

### Pimpl 代价

- 每次调用多一次间接寻址（指针解引用）
- 堆分配（可用 PMR 缓解）
- 不能内联 Impl 的方法

**适用**：库的公共接口、编译防火墙、插件边界。
**不适用**：性能关键的内部类、header-only 库。

## inline namespace 版本化

```cpp
namespace mylib {

// 当前版本（调用方默认用这个）
inline namespace v2 {
    struct Config {
        std::string host;
        int port;
        int timeout;  // v2 新增
    };

    void connect(const Config& cfg);
}

// 旧版本仍可用（向后兼容）
namespace v1 {
    struct Config {
        std::string host;
        int port;
    };

    void connect(const Config& cfg);
}

}  // namespace mylib

// 用户代码
mylib::Config cfg;         // 自动用 v2::Config
mylib::v1::Config old_cfg; // 显式用旧版本
```

## Symbol Visibility

```cpp
// 默认隐藏所有符号，只导出标记的
// 编译参数: -fvisibility=hidden

#if defined(_WIN32)
    #define MY_API __declspec(dllexport)
#else
    #define MY_API __attribute__((visibility("default")))
#endif

class MY_API PublicClass {  // 导出
    // ...
};

class InternalClass {       // 隐藏（默认）
    // ...
};
```

好处：
- 减少符号表大小 → 更快的链接和加载
- 防止内部符号意外被外部依赖
- 更好的优化机会（编译器知道符号不会被覆盖）

## 库作者检查清单

- [ ] 公共头文件只有稳定的前向声明和纯接口
- [ ] Pimpl 隔离可能变化的实现
- [ ] 虚函数不随便加（改 vtable = 破坏 ABI）
- [ ] inline namespace 管理版本
- [ ] `-fvisibility=hidden` + 显式导出
- [ ] 不在公共头文件暴露 STL 类型（不同编译器/版本的 STL ABI 不同）
- [ ] 考虑 C 接口作为最稳定的 ABI 边界
