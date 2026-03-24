# 序列化与类型双关参考

## std::bit_cast（C++20）— 安全的位级转换

```cpp
#include <bit>

// 安全：编译期可用，无 UB
float f = 3.14f;
auto bits = std::bit_cast<std::uint32_t>(f);  // 查看 float 的位表示

// 反向
auto f2 = std::bit_cast<float>(bits);  // bits → float

// 要求：源和目标类型必须大小相同且可平凡拷贝
static_assert(sizeof(float) == sizeof(std::uint32_t));
```

### 替代了什么

```cpp
// 旧方法 1: reinterpret_cast — 违反 strict aliasing（UB）
float f = 3.14f;
auto bits = *reinterpret_cast<uint32_t*>(&f);  // UB

// 旧方法 2: memcpy — 安全但啰嗦，不能 constexpr
float f = 3.14f;
uint32_t bits;
std::memcpy(&bits, &f, sizeof(bits));  // 安全但运行时

// 新方法: bit_cast — 安全 + constexpr
constexpr auto bits = std::bit_cast<uint32_t>(3.14f);  // 编译期！
```

## 网络字节序

```cpp
#include <bit>

// 编译期检测字节序
if constexpr (std::endian::native == std::endian::little) {
    // x86/ARM（大多数平台）
} else if constexpr (std::endian::native == std::endian::big) {
    // 网络字节序 / 部分嵌入式
}

// C++23: std::byteswap
#include <bit>
std::uint32_t host_val = 0x12345678;
std::uint32_t net_val = std::byteswap(host_val);  // 字节翻转

// 网络序转换函数（替代 htonl / ntohl）
constexpr auto to_network(std::uint32_t val) -> std::uint32_t {
    if constexpr (std::endian::native == std::endian::little) {
        return std::byteswap(val);
    } else {
        return val;
    }
}
```

## 二进制序列化模式

### 简单 POD 序列化

```cpp
// 仅适用于 trivially copyable 类型，且不跨平台
struct Header {
    std::uint32_t magic;
    std::uint32_t version;
    std::uint64_t payload_size;
};
static_assert(std::is_trivially_copyable_v<Header>);

// 写
void write(std::ostream& os, const Header& h) {
    os.write(reinterpret_cast<const char*>(&h), sizeof(h));
}

// 读
Header read_header(std::istream& is) {
    Header h;
    is.read(reinterpret_cast<char*>(&h), sizeof(h));
    return h;
}
```

### 跨平台安全序列化

```cpp
// 手动控制字节序和对齐
void serialize(std::span<std::byte> buf, const Header& h) {
    auto write_u32 = [&](std::size_t offset, std::uint32_t val) {
        val = to_network(val);
        std::memcpy(buf.data() + offset, &val, sizeof(val));
    };
    auto write_u64 = [&](std::size_t offset, std::uint64_t val) {
        // 按网络字节序写入
        for (int i = 7; i >= 0; --i) {
            buf[offset + (7 - i)] = static_cast<std::byte>(val >> (i * 8));
        }
    };

    write_u32(0, h.magic);
    write_u32(4, h.version);
    write_u64(8, h.payload_size);
}
```

## std::start_lifetime_as（C++23）

```cpp
// 从原始字节创建对象，无需 placement new
// 仅适用于 implicit-lifetime types
auto* header = std::start_lifetime_as<Header>(buffer.data());
```

## 选择指南

| 场景 | 方法 |
|------|------|
| 查看浮点数位表示 | `std::bit_cast` |
| 结构化数据序列化 | Protocol Buffers / FlatBuffers / Cap'n Proto |
| 简单二进制协议 | 手动序列化 + 明确字节序 |
| 本机 IPC（同架构） | `memcpy` / `bit_cast`（注意对齐） |
| 网络传输 | 大端字节序（`std::byteswap` 辅助） |
| 类型双关 | `std::bit_cast`（禁止 `reinterpret_cast`） |
