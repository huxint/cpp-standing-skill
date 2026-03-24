# 实用技巧参考

## 无符号整数安全比较

```cpp
// 危险 — val.size() == 0 时，0 - 1 溢出为 size_t 最大值
for (std::size_t i = 0; i < val.size() - 1; ++i) {}

// 安全 — 加法不会溢出
for (std::size_t i = 0; i + 1 < val.size(); ++i) {}

// 同理，判断距离
if (a + margin < b) {}   // 安全
if (a - margin > 0) {}   // 危险（无符号下溢）
```

## std::midpoint — 防溢出取中

```cpp
// 危险 — a + b 可能溢出
auto mid = (a + b) / 2;

// 安全
auto mid = std::midpoint(a, b);
```

## std::exchange — 移动并重置

```cpp
// 手动写
auto old = ptr_;
ptr_ = nullptr;
return old;

// 一行搞定
return std::exchange(ptr_, nullptr);

// 移动构造中特别有用
Node(Node&& other) noexcept
    : data_(std::exchange(other.data_, nullptr))
    , size_(std::exchange(other.size_, 0)) {}
```

## IILE — 复杂 const 初始化

```cpp
// const 对象需要复杂初始化时，用立即调用 lambda
const auto config = [&] {
    Config c;
    c.host = get_env("HOST");
    c.port = parse_port(get_env("PORT"));
    c.timeout = std::chrono::seconds(30);
    return c;
}();
// config 是 const，但构造过程可以任意复杂
```

## if 语句初始化（C++17）

```cpp
// 旧：变量泄漏到外层作用域
auto it = map.find(key);
if (it != map.end()) { use(it->second); }

// 新：变量限定在 if 作用域内
if (auto it = map.find(key); it != map.end()) {
    use(it->second);
}

// 配合 expected / optional
if (auto result = parse(input); result.has_value()) {
    process(*result);
}
```

## 结构化绑定（C++17）

```cpp
// map 遍历
for (const auto& [key, value] : my_map) {
    std::print("{}: {}\n", key, value);
}

// 多返回值
auto [iter, inserted] = map.try_emplace(key, value);

// pair / tuple 解包
auto [x, y, z] = get_coordinates();
```

## 指定初始化（C++20）

```cpp
struct Options {
    int timeout = 30;
    bool verbose = false;
    std::string host = "localhost";
};

// 清晰、自文档化、顺序安全
auto opts = Options{.timeout = 60, .verbose = true};
```

## std::erase_if（C++20）— 替代 erase-remove

```cpp
// 旧：erase-remove 惯用法
v.erase(std::remove_if(v.begin(), v.end(), pred), v.end());

// 新：一行
std::erase_if(v, [](int x) { return x < 0; });

// 也支持 map / set / unordered_map 等所有容器
std::erase_if(my_map, [](const auto& pair) { return pair.second == 0; });
```

## reserve 预分配

```cpp
// 差 — 多次重分配
std::vector<int> result;
for (auto& item : source) {
    result.push_back(transform(item));
}

// 好 — 一次分配
std::vector<int> result;
result.reserve(source.size());
for (auto& item : source) {
    result.push_back(transform(item));
}

// 更好 — 直接用 ranges
auto result = source | views::transform(transform_fn) | ranges::to<std::vector>();
```

## emplace_back vs push_back

```cpp
// push_back — 先构造临时对象，再移动
vec.push_back(MyStruct{arg1, arg2});

// emplace_back — 直接在容器内原地构造，无临时对象
vec.emplace_back(arg1, arg2);
```

## std::as_const — 不用 const_cast 就能加 const

```cpp
// 场景：强制调用 const 重载
for (auto& item : std::as_const(container)) {
    // 调用 const begin() / end()，不会触发 COW 或修改
}
```

## 字面量后缀

```cpp
using namespace std::literals;

auto sv = "hello"sv;              // std::string_view
auto s  = "hello"s;               // std::string
auto dur = 100ms;                 // std::chrono::milliseconds
auto complex = 3.0 + 4.0i;       // std::complex

// 自定义强类型
consteval Meter operator""_m(long double v) { return Meter{static_cast<double>(v)}; }
auto height = 1.75_m;
```

## fold 表达式（C++17）

```cpp
// 求和
template<typename... Args>
auto sum(Args... args) { return (args + ...); }

// 全部打印
template<typename... Args>
void print_all(Args&&... args) {
    (std::print("{} ", args), ...);
}

// 全部满足条件
template<typename... Args>
bool all_positive(Args... args) { return ((args > 0) && ...); }
```

## if constexpr — 编译期分支消除

```cpp
template<typename T>
auto serialize(const T& value) {
    if constexpr (std::is_arithmetic_v<T>) {
        return std::to_string(value);
    } else if constexpr (requires { value.to_string(); }) {
        return value.to_string();
    } else {
        static_assert(false, "Unsupported type");
    }
}
```

## static_assert — 编译期约束检查

```cpp
template<typename T>
class Buffer {
    static_assert(std::is_trivially_copyable_v<T>, "Buffer requires trivially copyable type");
    static_assert(sizeof(T) <= 64, "Element too large for Buffer");
    // ...
};
```

## auto&& 在 range-for 中

```cpp
// 当不确定容器返回值类型时，auto&& 最安全
for (auto&& item : get_items()) {
    // 无论返回值是 T&、const T& 还是 T&&，都能正确绑定
}
```

## std::clamp — 替代手写 min/max

```cpp
// 手写
int clamped = std::max(lo, std::min(val, hi));

// 清晰
int clamped = std::clamp(val, lo, hi);
```

## try_emplace — 条件插入不浪费构造

```cpp
// emplace — 即使 key 已存在也会构造 value（浪费）
map.emplace(key, expensive_value());

// try_emplace — key 已存在时不构造 value
map.try_emplace(key, arg1, arg2);

// 配合结构化绑定
auto [it, inserted] = map.try_emplace(key, create_value());
if (inserted == false) {
    // key already existed, it->second is the old value
}
```

## scope guard — 确保清理

```cpp
// C++26 有 std::scope_exit，当前可简单实现
struct ScopeGuard {
    std::function<void()> fn;
    ~ScopeGuard() { fn(); }
} scope_guard{[&] { close(fd); }};
```

也可用 `unique_ptr` + 自定义 deleter，详见 `smart-pointers.md`。
