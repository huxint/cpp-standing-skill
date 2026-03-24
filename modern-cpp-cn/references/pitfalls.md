# 常见陷阱参考

## 移动语义陷阱

```cpp
// 1. move 后继续使用 — UB 或未定义状态
string s = "hello";
auto s2 = std::move(s);
s.size();  // 未定义状态，不要碰

// 2. move const 对象 — 静默退化为拷贝
const string cs = "hello";
auto s2 = std::move(cs);  // 实际是拷贝！const 阻止了移动

// 3. 移动构造/赋值忘记 noexcept — vector 不用移动
struct Bad {
    Bad(Bad&&);  // 没有 noexcept → vector 扩容时拷贝而非移动
};
struct Good {
    Good(Good&&) noexcept;  // vector 扩容时会移动
};
```

## 生命周期陷阱

```cpp
// 4. string_view / span 悬空
string_view dangling() {
    string s = "hello";
    return s;  // s 销毁，view 悬空
}

// 5. range-for 中临时对象销毁
for (auto x : get_vector()) {}  // OK — 临时对象活到循环结束
for (auto& x : get_obj().get_vec()) {}  // 危险！中间临时对象可能提前销毁

// 6. lambda 捕获引用逃逸
auto make_lambda() {
    int x = 42;
    return [&x] { return x; };  // x 已销毁，dangling
}
```

## 初始化陷阱

```cpp
// 7. {} 窄化转换被拒绝（这是好事，但要知道）
int x{3.14};   // 编译错误 — 窄化
int x = 3.14;  // 静默截断 — 不报错

// 8. auto + {} 推导不符合直觉
auto x = {1, 2, 3};  // initializer_list<int>，不是 vector

// 9. 未初始化的局部变量
int x;
if (x > 0) {}  // UB — x 值不确定
```

## optional / variant 陷阱

```cpp
// 10. optional 不检查就取值
optional<int> opt;
*opt;        // UB
opt.value(); // 抛 bad_optional_access

// 11. variant 类型不匹配
variant<int, string> v = "hello";
get<int>(v);  // 抛 bad_variant_access
```

## 并发陷阱

```cpp
// 12. detach 后对象生命周期失控
{
    vector<int> data = {1,2,3};
    thread t([&data] { process(data); });
    t.detach();
}  // data 已销毁，线程还在用 — UB

// 13. volatile ≠ 线程安全
volatile int counter = 0;
// 两个线程 ++counter — 仍然是数据竞争

// 14. 未命名 lock_guard 立即销毁
{
    lock_guard(mutex_);  // 临时对象，锁了就放了
    data_.push_back(x);  // 此时已无锁
}
// 正确：lock_guard lock(mutex_);
```

## const 陷阱

```cpp
// 15. const 成员阻止移动
struct Bad {
    const string name;  // 阻止移动构造/赋值
};
// 用 private + getter 替代

// 16. cast away const — 如果原对象是 const 则 UB
const int x = 42;
int* p = const_cast<int*>(&x);
*p = 100;  // UB — x 本身是 const

// 17. lambda 初始化 const — 正确做法（详见 tips.md IILE 节）
const auto config = [&] {
    Config c;
    c.timeout = 30;
    c.host = get_host();
    return c;
}();
```
