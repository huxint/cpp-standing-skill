# 文档参考

## 注释原则

- **代码说 what，注释说 why**——不要注释显而易见的代码
- 好的命名和结构减少注释需求
- 注释必须和代码同步更新，过时注释比没注释更有害

```cpp
// 差 — 注释重复代码
int count = 0;  // 初始化 count 为 0

// 好 — 解释不明显的决策
int count = 0;  // 从 0 开始因为协议要求首包序号为 0

// 好 — 解释 workaround
// GCC 13 在 -O2 下误优化此循环，手动展开规避
// See: https://gcc.gnu.org/bugzilla/show_bug.cgi?id=12345
```

## Doxygen 风格

### 函数文档

```cpp
/// @brief 在用户列表中查找指定 ID 的用户
///
/// 时间复杂度 O(log n)。线程安全。
///
/// @param id 用户 ID，必须 > 0
/// @return 找到则返回用户，否则返回 NotFound 错误
/// @throws 无（noexcept 语义通过 expected 表达）
///
/// @code
/// auto user = find_user(42);
/// if (user.has_value()) { process(*user); }
/// @endcode
[[nodiscard]] std::expected<User, Error> find_user(int id);
```

### 类文档

```cpp
/// @brief 线程安全的有界任务队列
///
/// 生产者-消费者模式。队列满时 push 阻塞，空时 pop 阻塞。
/// 调用 close() 后不再接受新任务，消费者取完剩余任务后退出。
///
/// @tparam T 任务类型，必须 MoveConstructible
///
/// @note 最大容量在构造时确定，不可更改
/// @warning 不要在持有外部锁时调用 push/pop，可能死锁
template<typename T>
class BoundedQueue { /* ... */ };
```

### 何时写 / 何时不写

| 场景 | 写文档？ |
|------|---------|
| 公共 API / 库接口 | **必须** |
| 不明显的算法 / 数学公式 | **必须** |
| Workaround / hack | **必须**（附 issue 链接） |
| 内部简单函数 | 不需要（好名字足够） |
| getter / setter | 不需要 |
| 测试代码 | 通常不需要 |

## 文件头

```cpp
/// @file order_service.hpp
/// @brief 订单服务核心接口
///
/// 处理订单创建、查询、状态流转。不包含持久化逻辑。
```

文件头说明**这个文件的职责范围**，帮助读者判断"我要找的东西在不在这里"。

## TODO / FIXME / HACK 标记

```cpp
// TODO(author): 支持批量查询，当前逐条效率低
// FIXME(author): 并发下可能丢失更新，需要加锁
// HACK(author): 绕过库 bug，升级到 v2.0 后移除
```

规则：
- 必须带作者标识
- TODO = 已知的改进点
- FIXME = 已知的 bug
- HACK = 临时方案，必须有移除条件

## Doxygen 配置要点

```
# Doxyfile 关键配置
EXTRACT_ALL            = NO       # 只生成有文档的
INPUT                  = include/ src/
FILE_PATTERNS          = *.hpp *.cpp
RECURSIVE              = YES
EXCLUDE_PATTERNS       = */third_party/* */build/*
GENERATE_LATEX         = NO
WARN_IF_UNDOCUMENTED   = YES      # 公共 API 缺文档时警告
WARN_AS_ERROR          = FAIL_ON_WARNINGS  # CI 中强制
```

## README 结构（项目级）

```
# 项目名
一句话描述

## 快速开始
构建 + 运行的最少步骤

## 依赖
列出所有外部依赖和版本

## 构建
详细构建步骤，覆盖主要平台

## 使用
核心 API 示例

## 架构
高层结构说明，链接到详细文档

## 贡献
代码风格、PR 流程、测试要求
```
