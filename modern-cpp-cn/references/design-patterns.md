# 现代设计模式参考

传统 GoF 模式在现代 C++ 中有更轻量的替代。优先用值语义、函数对象、模板。

## variant + visit 替代 visitor 模式

```cpp
// 不需要基类、不需要 accept()
using Expr = std::variant<Literal, BinOp, UnaryOp>;

int eval(const Expr& e) {
    return std::visit(overloaded{
        [](const Literal& l) { return l.value; },
        [](const BinOp& b)   { return eval(b.lhs) + eval(b.rhs); },
        [](const UnaryOp& u) { return -eval(u.operand); },
    }, e);
}

// overloaded 辅助（C++17 起）
template<class... Ts> struct overloaded : Ts... { using Ts::operator()...; };
```

适用：类型集合编译期已知。不适用：插件系统等运行时扩展场景。

## 函数对象 / lambda 替代 strategy 模式

```cpp
template<typename Policy>
class Compressor {
    Policy compress_;
public:
    explicit Compressor(Policy p) : compress_(std::move(p)) {}

    std::vector<std::byte> run(std::span<const std::byte> data) {
        return compress_(data);
    }
};

auto c1 = Compressor([](auto data) { return zstd_compress(data); });
auto c2 = Compressor([](auto data) { return lz4_compress(data); });
```

## CRTP → deducing this（C++23 升级）

```cpp
// 旧：CRTP（模板重，阅读困难）
template<typename Derived>
struct Printable {
    void print() const {
        static_cast<const Derived*>(this)->to_string();
    }
};

// 新：deducing this（清晰自然）
struct Printable {
    void print(this auto const& self) {
        std::print("{}\n", self.to_string());
    }
};

struct User : Printable {
    std::string name;
    std::string to_string() const { return "User:" + name; }
};
```

## Type Erasure — 运行时多态但无继承

当你需要运行时多态但不想暴露基类 / 虚函数：

```cpp
class AnyDrawable {
    struct Concept {
        virtual void draw() const = 0;
        virtual ~Concept() = default;
    };
    template<typename T>
    struct Model : Concept {
        T obj;
        Model(T o) : obj(std::move(o)) {}
        void draw() const override { obj.draw(); }
    };
    std::unique_ptr<Concept> impl_;
public:
    template<typename T>
    AnyDrawable(T obj) : impl_(std::make_unique<Model<T>>(std::move(obj))) {}

    void draw() const { impl_->draw(); }
};

// 任何有 draw() 的类型都能放进去，无需继承
Circle c; Rect r;
std::vector<AnyDrawable> shapes;
shapes.push_back(c);
shapes.push_back(r);
```

用于：插件接口、回调存储、异构容器。`std::function` 就是这个模式。

## Builder（deducing this 版）

```cpp
struct QueryBuilder {
    std::string table_;
    std::string where_;
    int limit_ = -1;

    auto&& from(this auto&& self, std::string t) {
        self.table_ = std::move(t);
        return std::forward<decltype(self)>(self);
    }
    auto&& where(this auto&& self, std::string w) {
        self.where_ = std::move(w);
        return std::forward<decltype(self)>(self);
    }
    auto&& limit(this auto&& self, int n) {
        self.limit_ = n;
        return std::forward<decltype(self)>(self);
    }
    std::string build(this auto&& self) {
        return std::format("SELECT * FROM {} WHERE {} LIMIT {}",
            self.table_, self.where_, self.limit_);
    }
};

auto sql = QueryBuilder{}.from("users").where("age > 18").limit(10).build();
```

## Singleton — 尽量不用，必须用时

```cpp
// Meyer's Singleton — 线程安全（C++11 起保证）
class Config {
public:
    static Config& instance() {
        static Config cfg;
        return cfg;
    }
    Config(const Config&) = delete;
    Config& operator=(const Config&) = delete;
private:
    Config() { /* load from file */ }
};
```

更好的替代：在 main() 创建，引用传递到各模块。Singleton 是隐式全局状态，阻碍测试。

## Observer — 现代轻量版

```cpp
template<typename... Args>
class Signal {
    std::vector<std::function<void(Args...)>> slots_;
public:
    void connect(std::function<void(Args...)> slot) {
        slots_.push_back(std::move(slot));
    }
    void emit(Args... args) const {
        for (auto& slot : slots_) slot(args...);
    }
};

Signal<int, std::string> on_message;
on_message.connect([](int id, std::string msg) {
    std::print("#{}: {}\n", id, msg);
});
on_message.emit(42, "hello");
```

## 模式选择速查

| 需求 | 旧模式 | 现代替代 |
|------|--------|----------|
| 多态分派 | virtual + 继承 | `variant` + `visit` |
| 算法替换 | Strategy 基类 | 模板参数 / lambda |
| Mixin 复用 | CRTP | `deducing this` |
| 运行时多态无继承 | — | Type Erasure |
| 链式构造 | Builder（多重载） | `deducing this` Builder |
| 事件通知 | Observer 基类 | `Signal<Args...>` |
| 全局唯一 | Singleton | 构造 + 引用注入 |
| 类型适配 | Adapter 继承 | lambda / 函数包装 |
| 对象创建 | Factory virtual | `variant` / `expected` + 函数 |
| 装饰器 | Decorator 继承 | ranges 管道 / 函数组合 |
