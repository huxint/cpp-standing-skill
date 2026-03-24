# 智能指针深入参考

## 所有权模型

```
unique_ptr  — 独占所有权（默认选择）
shared_ptr  — 共享所有权（引用计数）
weak_ptr    — 不持有所有权的观察者（打破循环）
原始指针     — 仅用于"借用"，不表达所有权
```

## unique_ptr 进阶

### 自定义 deleter

```cpp
// 包装 C 资源
auto file = std::unique_ptr<FILE, decltype(&fclose)>(
    fopen("data.txt", "r"), &fclose
);

// lambda deleter（更灵活）
auto conn = std::unique_ptr<Connection, std::function<void(Connection*)>>(
    db_connect(uri),
    [](Connection* c) { db_disconnect(c); db_free(c); }
);

// 无状态 deleter（零开销 — 和裸指针同大小）
struct FileDeleter {
    void operator()(FILE* f) const { if (f != nullptr) fclose(f); }
};
using FilePtr = std::unique_ptr<FILE, FileDeleter>;
```

### unique_ptr 做 Type Erasure

`unique_ptr<Concept>` 是 Type Erasure 模式的核心构件——完整模式和代码见 `design-patterns.md`。`std::function` 就是这个模式的标准库实例。

### 工厂函数返回 unique_ptr

```cpp
// 工厂函数的标准返回类型
[[nodiscard]] std::unique_ptr<Shape> create_shape(ShapeType type) {
    switch (type) {
        case ShapeType::Circle: return std::make_unique<Circle>();
        case ShapeType::Rect:   return std::make_unique<Rect>();
    }
    std::unreachable();
}

// 调用方可以隐式转为 shared_ptr
std::shared_ptr<Shape> shared = create_shape(ShapeType::Circle);
```

## shared_ptr 注意事项

### enable_shared_from_this

```cpp
// 当对象需要把自己的 shared_ptr 交出去时
class Session : public std::enable_shared_from_this<Session> {
public:
    void start() {
        // 正确 — 从已有 shared_ptr 创建新的
        auto self = shared_from_this();
        async_read([self](auto data) { self->process(data); });
    }
};

// 必须由 shared_ptr 管理才能调 shared_from_this()
auto session = std::make_shared<Session>();
session->start();  // OK

// Session s; s.start();  // UB — 不是 shared_ptr 管理的
```

### weak_ptr 打破循环引用

```cpp
struct Node {
    std::shared_ptr<Node> next;
    std::weak_ptr<Node> prev;  // weak 打破循环，否则永不释放

    void use_prev() {
        if (auto p = prev.lock(); p != nullptr) {
            // p 是有效的 shared_ptr
        }
    }
};
```

### weak_ptr 做缓存

```cpp
class TextureCache {
    std::unordered_map<std::string, std::weak_ptr<Texture>> cache_;

public:
    std::shared_ptr<Texture> get(const std::string& path) {
        if (auto it = cache_.find(path); it != cache_.end()) {
            if (auto tex = it->second.lock(); tex != nullptr) {
                return tex;  // 缓存命中
            }
        }
        auto tex = std::make_shared<Texture>(load_from_disk(path));
        cache_[path] = tex;
        return tex;
    }
};
```

## 常见陷阱

```cpp
// 1. 从裸指针创建多个 shared_ptr — 双重释放
auto* raw = new Foo();
auto sp1 = std::shared_ptr<Foo>(raw);
auto sp2 = std::shared_ptr<Foo>(raw);  // UB — 双重 delete

// 正确：只创建一次，后续 copy
auto sp1 = std::make_shared<Foo>();
auto sp2 = sp1;

// 2. shared_ptr 循环引用 — 内存泄漏
// 解决：一端用 weak_ptr

// 3. 在构造函数中调 shared_from_this() — UB
// 解决：用工厂函数 + 两段初始化

// 4. make_shared 和自定义 deleter 不兼容
// make_shared 把对象和控制块分配在一起，自定义 deleter 需要用构造函数
auto p = std::shared_ptr<FILE>(fopen("f", "r"), &fclose);  // 不能用 make_shared
```

## 选择指南

| 场景 | 用 |
|------|-----|
| 默认、独占所有权 | `unique_ptr` |
| 所有权需要共享 | `shared_ptr`（慎用） |
| 观察但不拥有 | `weak_ptr` 或原始指针 |
| 缓存 | `weak_ptr` |
| C API 包装 | `unique_ptr` + 自定义 deleter |
| 不涉及所有权的函数参数 | 原始指针或引用 |
| 所有权转移的函数参数 | `unique_ptr` by value |
