# 并发参考

## 轻量同步：atomic wait/notify

```cpp
std::atomic<int> flag{0};

// 等待方
flag.wait(0);  // 阻塞直到值变化

// 通知方
flag.store(1);
flag.notify_one();
```

比 mutex + condition_variable 更轻量，适合简单信号场景。

## 锁的正确用法

```cpp
// 单锁 — lock_guard
{
    std::lock_guard lock(mutex_);
    data_.push_back(value);
}  // 自动解锁

// 多锁 — scoped_lock（防死锁）
void transfer(Account& from, Account& to, double amount) {
    std::scoped_lock lock(from.mtx_, to.mtx_);  // 同时锁两个，无死锁风险
    from.balance_ -= amount;
    to.balance_ += amount;
}

// 需要手动控制 — unique_lock
std::unique_lock lock(mutex_);
cv_.wait(lock, [&] { return queue_.empty() == false; });
```

规则：**绝不手动 `lock()` / `unlock()`**，全用 RAII。

## 协程（C++20）

```cpp
task<string> fetch_data(string url) {
    auto response = co_await http_get(url);
    co_return response.body;
}
```

## std::execution（P2300）— sender/receiver 模型

C++26 最重要的并发特性。核心思想：**描述"做什么"而非"怎么做"**。

**三个核心概念：**

| 概念 | 角色 | 类比 |
|------|------|------|
| Sender | 描述一个异步操作（惰性，不立即执行） | Promise / Future 的"生产端" |
| Receiver | 接收操作结果（value / error / stopped） | 回调的类型安全版 |
| Scheduler | 决定在哪里执行（线程池 / GPU / IO线程） | Executor |

**与 ASIO 的本质区别：**

```cpp
// ASIO — 回调驱动："当完成时调用我"
socket.async_read(buf, [](error_code ec, size_t n) {
    if (ec == error_code{}) async_write(buf, [](error_code ec2, size_t) { /*...*/ });
});

// stdexec — 数据流驱动："先读，再写"
auto work = just(socket)
    | let_value([](auto& s) { return async_read(s); })
    | then([](auto data) { return process(data); })
    | let_value([&](auto result) { return async_write(socket, result); });

sync_wait(on(pool.get_scheduler(), std::move(work)));
```

**核心 sender 算法（stdexec 库）：**

```cpp
#include <stdexec/execution.hpp>
namespace ex = stdexec;

// just — 立即产生值
auto s1 = ex::just(42);

// then — 对值做变换（类似 transform）
auto s2 = ex::just(3, 4) | ex::then([](int a, int b) { return a + b; });

// let_value — 返回新的 sender（类似 and_then / flatmap）
auto s3 = ex::just(42) | ex::let_value([](int x) {
    return ex::just(x * 2);
});

// when_all — 并行执行多个 sender，全部完成后合并结果
auto s4 = ex::when_all(
    ex::just(1) | ex::then([](int x) { return x + 10; }),
    ex::just(2) | ex::then([](int x) { return x + 20; })
);
// 结果: (11, 22)

// on — 指定在哪个 scheduler 上执行
auto s5 = ex::on(pool.get_scheduler(),
    ex::just() | ex::then([] { return heavy_compute(); })
);

// sync_wait — 阻塞等待 sender 完成（入口点）
auto [result] = ex::sync_wait(s2).value();
```

**错误处理 — 三通道模型：**

每个 sender 可以产出三种信号：
- `set_value` — 成功，携带结果
- `set_error` — 失败，携带错误
- `set_stopped` — 被取消

```cpp
auto work = ex::just(input)
    | ex::then([](auto x) -> int {
        if (x < 0) throw std::runtime_error("negative");
        return x * 2;
    })
    | ex::upon_error([](auto err) {
        log_error(err);
        return 0;  // fallback
    })
    | ex::upon_stopped([] {
        return -1;  // cancelled
    });
```

**实战：线程池 + 并行任务：**

```cpp
exec::static_thread_pool pool(4);
auto sched = pool.get_scheduler();

auto pipeline = ex::when_all(
    ex::on(sched, ex::just() | ex::then([] { return fetch_users(); })),
    ex::on(sched, ex::just() | ex::then([] { return fetch_orders(); }))
) | ex::then([](auto users, auto orders) {
    return merge(users, orders);
});

auto [merged] = ex::sync_wait(std::move(pipeline)).value();
```

**当前可用实现：**

| 实现 | 状态 | 备注 |
|------|------|------|
| [stdexec](https://github.com/NVIDIA/stdexec) | 参考实现 | NVIDIA 维护，最完整 |
| libunifex | Meta 维护 | stdexec 前身，逐步迁移 |
| Boost.Asio | 部分对齐 | co_await 可过渡 |

**现阶段策略：**
- 新项目：可直接用 stdexec 库（header-only，CMake/Meson/Bazel 均可集成）
- 存量 ASIO 项目：用 `co_await` + `use_awaitable` 过渡
- 关注 GCC/Clang/MSVC 的 `<execution>` 标准库落地进度
