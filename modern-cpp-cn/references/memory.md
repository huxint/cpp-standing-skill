# 内存管理参考

## 分配器层次

```
std::allocator (默认)
    ↓ 不够用时
std::pmr::polymorphic_allocator (运行时可换)
    ↓ 性能敏感时
自定义 arena / pool allocator
```

## PMR（Polymorphic Memory Resource）

标准库内置的分配器框架，**运行时**切换内存来源，无需模板参数：

```cpp
#include <memory_resource>

// 栈上 buffer → monotonic 分配（只分配不释放，最快）
std::array<std::byte, 4096> buf;
std::pmr::monotonic_buffer_resource pool(buf.data(), buf.size());

// 使用 pmr 容器
std::pmr::vector<int> vec(&pool);
vec.reserve(100);
for (int i = 0; i < 100; ++i) {
    vec.push_back(i);  // 从栈上 buf 分配，零 malloc
}
```

### PMR 内存资源类型

| 资源 | 特点 | 适用 |
|------|------|------|
| `monotonic_buffer_resource` | 只分配不释放，析构时一次性回收 | 帧分配、请求处理 |
| `unsynchronized_pool_resource` | 固定大小块池，单线程 | 频繁分配/释放同类大小 |
| `synchronized_pool_resource` | 同上，线程安全 | 多线程场景 |
| `null_memory_resource` | 永远抛异常 | 测试、确保不分配 |

### 嵌套容器自动传播

```cpp
std::pmr::monotonic_buffer_resource pool(1024 * 1024);

// string 内部的分配也走 pool
std::pmr::vector<std::pmr::string> names(&pool);
names.emplace_back("alice");  // string 内容也从 pool 分配
```

### 链式 fallback

```cpp
std::array<std::byte, 1024> stack_buf;
std::pmr::monotonic_buffer_resource stack_pool(stack_buf.data(), stack_buf.size());

// 栈 buffer 不够时回退到 heap
std::pmr::monotonic_buffer_resource pool(
    1024 * 1024,
    std::pmr::new_delete_resource()  // upstream fallback
);
```

## Arena Allocator 概念

```cpp
// 核心思想：大块预分配，线性分配，批量回收
class Arena {
    std::vector<std::byte> buf_;
    std::size_t offset_ = 0;

public:
    explicit Arena(std::size_t size) : buf_(size) {}

    void* allocate(std::size_t bytes, std::size_t align = alignof(std::max_align_t)) {
        auto aligned = (offset_ + align - 1) & ~(align - 1);
        if (aligned + bytes > buf_.size()) throw std::bad_alloc();
        offset_ = aligned + bytes;
        return buf_.data() + aligned;
    }

    void reset() { offset_ = 0; }  // 一次性"释放"全部
    // 单个 deallocate 是 no-op
};
```

适用：游戏帧分配、请求处理、编译器 AST 节点。

## SSO（Small String Optimization）

```cpp
// 大多数 std::string 实现内联存储小字符串（通常 15-22 字节）
std::string s1 = "hello";          // 栈上，无堆分配
std::string s2 = "this is a much longer string";  // 堆分配

// 认知：
// - 短字符串（< ~22 字节）本质上是"免费"的
// - std::string move 对短字符串和 copy 一样快（都是 memcpy 栈数据）
// - 如果需要大量小字符串，std::string 已经很高效
```

## 内存对齐

```cpp
// alignas — 指定对齐要求
struct alignas(64) CacheLine {  // 对齐到缓存行
    int data[16];
};

// 避免 false sharing
struct alignas(64) Counter {
    std::atomic<int> value{0};
    // padding 自动填充到 64 字节
};
std::array<Counter, 4> counters;  // 每个在不同缓存行

// aligned allocation
auto* p = static_cast<CacheLine*>(
    std::aligned_alloc(alignof(CacheLine), sizeof(CacheLine))
);
// C++17: new 自动尊重 alignas
auto* p2 = new CacheLine;  // 自动 64 字节对齐
```

## 何时关心内存管理

| 场景 | 策略 |
|------|------|
| 一般业务代码 | `std::allocator` 够用，不要过早优化 |
| 帧/请求生命周期 | `pmr::monotonic_buffer_resource` |
| 频繁分配释放同大小对象 | `pmr::pool_resource` |
| 超低延迟 | 自定义 arena + 预分配 |
| 嵌入式 / 无 heap | `pmr` + `null_memory_resource` 做 upstream 兜底 |
| 多线程共享数据 | `alignas(64)` 避免 false sharing |
