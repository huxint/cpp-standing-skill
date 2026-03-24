# 测试参考

框架由项目决定（GoogleTest、Catch2、doctest、Boost.Test 均可）。本文关注**测试思维**。

## TDD 循环

```
RED → GREEN → REFACTOR
 ↑                 ↓
 └─────────────────┘
```

1. **RED**：先写一个失败的测试，描述期望行为
2. **GREEN**：写最少的代码让测试通过
3. **REFACTOR**：在测试保护下重构，保持绿灯

不必每次都严格 TDD，但**修 bug 时必须先写复现测试**——否则你不知道修好没有。

## 测试分层

```
tests/
├── unit/            # 纯逻辑，无 IO，毫秒级
├── integration/     # 涉及文件/网络/数据库
├── fuzz/            # 模糊测试（可选）
└── testdata/        # 测试数据/fixtures
```

| 层级 | 特征 | 运行频率 |
|------|------|----------|
| 单元测试 | 无外部依赖、确定性、快（<1s） | 每次提交 |
| 集成测试 | 真实 IO、可能慢 | CI / 合并前 |
| 模糊测试 | 随机输入、探索边界 | 定期 / 专项 |

## 核心原则

### 隔离

```cpp
// 差 — 依赖全局状态，测试之间互相污染
static Database& global_db();

// 好 — 依赖注入，每个测试独立实例
class OrderService {
    std::function<expected<Order, Error>(int)> find_;
public:
    explicit OrderService(auto find) : find_(std::move(find)) {}
};

// 测试时注入 fake
auto svc = OrderService([](int id) -> expected<Order, Error> {
    return Order{.id = id, .status = Status::Active};
});
```

### 确定性

测试必须**每次运行结果一致**。违反确定性的常见原因：

| 问题 | 解决 |
|------|------|
| 依赖系统时钟 | 注入 clock 接口或 fake time |
| 依赖文件系统 | 每个测试用独立临时目录，测后清理 |
| 依赖网络 | 单元测试用 fake；集成测试隔离环境 |
| 随机输入 | 固定 seed，可复现 |
| 并发时序 | 用 latch / condition_variable，不用 `sleep` |

### Mock vs Fake

```
Mock  — 验证交互："这个函数被调了几次？参数对吗？"
Fake  — 提供行为："我是一个内存数据库，功能和真的一样但更快"
Stub  — 返回固定值："不管问什么都返回 42"
```

**选择原则：**
- 验证"做了什么" → Mock
- 需要真实行为但不想要外部依赖 → Fake
- 简单值对象 → 不要 mock，直接用真实对象
- **过度 mock 是代码异味**——如果一个测试需要 mock 5 个依赖，说明被测代码耦合太重

## 测试设计

### Arrange-Act-Assert（AAA）

```cpp
// Arrange — 准备数据和依赖
auto store = InMemoryUserStore();
store.add(User{.name = "alice"});

// Act — 执行被测操作
auto result = store.find("alice");

// Assert — 验证结果
ASSERT(result.has_value());
EXPECT(result->name == "alice");
```

每个测试只测**一个行为**。多个断言可以，但必须围绕同一个行为。

### 测试命名

```
Test_<被测单元>_<场景>_<期望结果>

FindUser_ExistingUser_ReturnsUser
FindUser_NonExistent_ReturnsNotFound
Parse_EmptyInput_ReturnsError
Transfer_InsufficientBalance_DoesNotModifyAccounts
```

名字要能在失败时直接告诉你**什么坏了**。

### 边界条件必测

```
- 空输入 / 空容器
- 单元素
- 最大值 / 最小值 / 溢出边界
- 负数 / 零
- 重复值
- 并发下的竞态
- 错误路径（不只测 happy path）
```

## 防止 Flaky 测试

| 规则 | 说明 |
|------|------|
| 不用 `sleep` | 用条件变量 / latch / future 等待 |
| 独立临时目录 | 避免测试间文件冲突 |
| 不依赖执行顺序 | 每个测试独立可跑 |
| 不依赖真实时间 | 注入可控的 clock |
| 隐藏全局状态 | fixture 中重置或完全消除 |

## Sanitizer 配合测试

Debug 构建下**必须**配合 sanitizer 跑测试：

| Sanitizer | 检测 | 互斥 |
|-----------|------|------|
| ASan | 内存越界、use-after-free、泄漏 | 不能和 TSan 同时 |
| UBSan | 未定义行为（溢出、空引用等） | 可和 ASan 同时 |
| TSan | 数据竞争 | 不能和 ASan 同时 |
| MSan | 未初始化内存读取 | 仅 Clang |

CI 中至少跑 ASan + UBSan。并发代码加跑 TSan。

## 覆盖率

覆盖率是**必要非充分**指标——100% 覆盖率不代表没 bug，但 20% 覆盖率说明有大量代码没被测到。

关注点：
- 分支覆盖比行覆盖更有意义
- 核心业务逻辑 > 80%
- 工具函数 / 胶水代码可以低一些
- 不要为了凑覆盖率写无意义的测试

## 模糊测试（可选）

当函数接受**外部输入**（解析器、协议处理、序列化）时值得做：

```cpp
// libFuzzer 入口（框架无关的概念）
// 输入：随机字节流
// 目标：不崩溃、不触发 sanitizer
extern "C" int LLVMFuzzerTestOneInput(const uint8_t* data, size_t size) {
    auto input = std::string_view(reinterpret_cast<const char*>(data), size);
    parse(input);  // 不应崩溃
    return 0;
}
```

## 测试审查检查项

- [ ] 测试了 happy path **和** error path
- [ ] 边界条件有覆盖
- [ ] 没有 `sleep` 同步
- [ ] 无共享全局状态
- [ ] 测试名能说明失败原因
- [ ] mock 数量合理（≤3 个，否则考虑重构被测代码）
- [ ] CI 配 sanitizer
