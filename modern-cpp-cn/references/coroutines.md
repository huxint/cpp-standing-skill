# 协程深入参考

## 协程核心机制

C++20 协程是**编译器变换**——编译器把协程函数拆成状态机。

```
协程函数
    ↓ 编译器变换
协程帧（堆分配） + 状态机
    ↓ 包含
promise_type → 控制协程行为
    ↓ 返回
协程返回类型（task / generator / ...）
    ↓ 通过
co_await / co_yield / co_return 挂起/恢复
```

### 三个关键字

| 关键字 | 作用 |
|--------|------|
| `co_await expr` | 挂起，等待 awaitable 完成后恢复 |
| `co_yield expr` | 挂起，产出一个值（语法糖：`co_await promise.yield_value(expr)`） |
| `co_return expr` | 结束协程，返回最终值 |

## 自定义 task 类型

最小可用 task——理解原理后可直接用库（cppcoro、stdexec）：

```cpp
#include <coroutine>
#include <optional>

template<typename T>
class Task {
public:
    struct promise_type {
        std::optional<T> result;
        std::exception_ptr exception;

        Task get_return_object() {
            return Task{std::coroutine_handle<promise_type>::from_promise(*this)};
        }
        std::suspend_always initial_suspend() { return {}; }  // 惰性启动
        std::suspend_always final_suspend() noexcept { return {}; }

        void return_value(T value) { result = std::move(value); }
        void unhandled_exception() { exception = std::current_exception(); }
    };

private:
    std::coroutine_handle<promise_type> handle_;

public:
    explicit Task(std::coroutine_handle<promise_type> h) : handle_(h) {}
    ~Task() { if (handle_) handle_.destroy(); }

    Task(Task&& other) noexcept : handle_(std::exchange(other.handle_, nullptr)) {}
    Task& operator=(Task&&) = delete;
    Task(const Task&) = delete;

    // 手动驱动（实际用 executor 调度）
    T get() {
        handle_.resume();
        if (handle_.promise().exception) {
            std::rethrow_exception(handle_.promise().exception);
        }
        return std::move(*handle_.promise().result);
    }
};

// 使用
Task<int> compute() {
    co_return 42;
}

int main() {
    auto task = compute();
    auto result = task.get();  // 42
}
```

## Generator

```cpp
#include <coroutine>

template<typename T>
class Generator {
public:
    struct promise_type {
        T current;

        Generator get_return_object() {
            return Generator{std::coroutine_handle<promise_type>::from_promise(*this)};
        }
        std::suspend_always initial_suspend() { return {}; }
        std::suspend_always final_suspend() noexcept { return {}; }
        std::suspend_always yield_value(T value) {
            current = std::move(value);
            return {};
        }
        void return_void() {}
        void unhandled_exception() { std::terminate(); }
    };

    // iterator 支持（range-for 可用）
    struct iterator {
        std::coroutine_handle<promise_type> handle;

        iterator& operator++() { handle.resume(); return *this; }
        T& operator*() { return handle.promise().current; }
        bool operator==(std::default_sentinel_t) const { return handle.done(); }
    };

    iterator begin() { handle_.resume(); return {handle_}; }
    std::default_sentinel_t end() { return {}; }

private:
    std::coroutine_handle<promise_type> handle_;
    explicit Generator(std::coroutine_handle<promise_type> h) : handle_(h) {}
public:
    ~Generator() { if (handle_) handle_.destroy(); }
    Generator(Generator&& o) noexcept : handle_(std::exchange(o.handle_, nullptr)) {}
};

// C++23 可直接用 std::generator
Generator<int> fibonacci() {
    int a = 0, b = 1;
    while (true) {
        co_yield a;
        auto next = a + b;
        a = b;
        b = next;
    }
}

// 使用
for (auto val : fibonacci()) {
    if (val > 1000) break;
    std::print("{} ", val);
}
```

## co_await 机制

`co_await expr` 需要 expr 是一个 **awaitable**，必须提供三个方法：

```cpp
struct MyAwaitable {
    bool await_ready() { return false; }        // true = 不挂起
    void await_suspend(std::coroutine_handle<> h) {
        // 挂起后做什么（如：提交到线程池，注册 IO 回调）
        // 可以：h.resume() 立即恢复、保存 h 稍后恢复、返回另一个 handle
    }
    T await_resume() { return result; }         // 恢复后的返回值
};
```

### 实用：切换到线程池

```cpp
struct SwitchToThread {
    bool await_ready() { return false; }
    void await_suspend(std::coroutine_handle<> h) {
        std::jthread([h] { h.resume(); }).detach();
    }
    void await_resume() {}
};

Task<int> work() {
    // 在调用者线程开始
    co_await SwitchToThread{};
    // 现在在新线程中
    co_return heavy_compute();
}
```

## 协程堆分配优化

编译器可能消除堆分配（HALO — Heap Allocation eLision Optimization），但不保证。

```cpp
struct promise_type {
    // 自定义 operator new 控制分配
    void* operator new(std::size_t size) {
        return my_pool.allocate(size);
    }
    void operator delete(void* ptr, std::size_t size) {
        my_pool.deallocate(ptr, size);
    }
};
```

## 当前生态

| 库 | 提供 | 状态 |
|----|------|------|
| `std::generator` | 同步 generator | C++23 标准 |
| cppcoro | task、generator、async_generator | 社区维护 |
| stdexec | sender/receiver（非协程但可互操作） | NVIDIA 维护 |
| Boost.Asio | co_await 集成 | 生产就绪 |

**建议**：C++23 用 `std::generator`；异步 task 用 Boost.Asio 或 cppcoro；新项目评估 stdexec。
