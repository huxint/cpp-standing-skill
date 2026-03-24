# 项目架构参考

## 典型目录结构

```
project/
├── src/                  # 源码
│   ├── core/             # 核心业务逻辑（纯逻辑，无 IO）
│   ├── infra/            # 基础设施（网络、数据库、文件系统）
│   ├── api/              # 对外接口层
│   └── main.cpp
├── include/project/      # 公共头文件（对外暴露）
├── tests/
│   ├── unit/
│   └── integration/
├── benchmarks/
├── third_party/ 或 deps/
├── tools/                # 脚本、代码生成器
└── CMakeLists.txt / meson.build / xmake.lua
```

## 分层原则

```
┌─────────────┐
│    api       │  ← 对外接口，类型转换，序列化
├─────────────┤
│   service    │  ← 业务编排，组合 core 逻辑
├─────────────┤
│    core      │  ← 纯业务逻辑，无副作用，可测试
├─────────────┤
│   infra      │  ← IO / DB / 网络 / 文件系统
├─────────────┤
│   common     │  ← 类型定义、工具函数、错误类型
└─────────────┘
```

**依赖方向严格向下**：上层依赖下层，下层不知道上层存在。
**core 不依赖 infra**：通过接口（concept / 函数对象 / template）反转。

## 依赖反转示例

```cpp
// core/order_service.hpp — 不依赖具体数据库
template<typename Repository>
concept OrderRepo = requires(Repository r, int id) {
    { r.find(id) } -> std::same_as<std::expected<Order, Error>>;
    { r.save(Order{}) } -> std::same_as<std::expected<void, Error>>;
};

class OrderService {
    std::function<std::expected<Order, Error>(int)> find_;
    std::function<std::expected<void, Error>(Order)> save_;
public:
    OrderService(auto find, auto save) : find_(find), save_(save) {}

    std::expected<Order, Error> process(int id) {
        return find_(id).transform([](Order o) {
            o.status = Status::Processed;
            return o;
        });
    }
};

// main.cpp — 组装
auto repo = PgRepository(conn_string);
auto svc = OrderService(
    [&](int id) { return repo.find(id); },
    [&](Order o) { return repo.save(o); }
);
```

## 构建 target 拆分

每个层一个独立 target，明确依赖：

```
common  ← 无依赖
core    ← common
infra   ← common
service ← core, infra
api     ← service
app     ← api
tests   ← core, service（直接测试，不经过 api）
```

好处：改 infra 不重编 core，改 core 不重编 infra。

## 头文件管理

```cpp
// public header（include/project/order.hpp）
// 只暴露接口，用前向声明
#pragma once
#include <expected>
#include <string>

namespace project {
class Order;  // 前向声明
std::expected<Order, std::string> create_order(int user_id);
}

// private header（src/core/order_impl.hpp）
// 实现细节，heavy include 放这里
#include <vector>
#include <map>
#include "project/order.hpp"
```
