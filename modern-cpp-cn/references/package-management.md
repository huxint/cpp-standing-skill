# 包管理参考

## 四大方案对比

| 工具 | 模式 | 优势 | 劣势 |
|------|------|------|------|
| **vcpkg** | manifest（`vcpkg.json`） | 微软维护，包多，CMake 集成好 | 全局安装模式易冲突（推荐 manifest） |
| **Conan** | `conanfile.py` / `conanfile.txt` | 灵活，支持多构建系统，版本管理强 | 学习曲线稍高 |
| **FetchContent** | CMake 内置 | 零额外工具，源码集成 | 仅 CMake，大依赖编译慢 |
| **xmake** | `add_requires()` | 内置包管理，语法最简洁，可对接 vcpkg/Conan | 生态相对较小 |

**选择原则**：项目已用 CMake → vcpkg manifest 或 FetchContent；需要多构建系统 → Conan；小依赖 → FetchContent 最简。

## vcpkg（manifest 模式）

```json
// vcpkg.json
{
    "name": "myproject",
    "version-string": "1.0.0",
    "dependencies": [
        "fmt",
        "spdlog",
        { "name": "boost-asio", "version>=": "1.83.0" }
    ]
}
```

```cmake
# CMakeLists.txt — 设置 toolchain
cmake_minimum_required(VERSION 3.20)
set(CMAKE_TOOLCHAIN_FILE "$ENV{VCPKG_ROOT}/scripts/buildsystems/vcpkg.cmake"
    CACHE STRING "Vcpkg toolchain file")
project(myproject LANGUAGES CXX)

find_package(fmt CONFIG REQUIRED)
find_package(spdlog CONFIG REQUIRED)
target_link_libraries(myapp PRIVATE fmt::fmt spdlog::spdlog)
```

```bash
# 自动安装依赖
cmake -B build -S .
# vcpkg 在 configure 阶段自动读取 vcpkg.json 安装
```

## Conan

```ini
# conanfile.txt
[requires]
fmt/10.2.1
spdlog/1.13.0
boost/1.83.0

[generators]
CMakeDeps
CMakeToolchain

[layout]
cmake_layout
```

```bash
conan install . --output-folder=build --build=missing
cmake -B build -S . -DCMAKE_TOOLCHAIN_FILE=build/conan_toolchain.cmake
cmake --build build
```

```python
# conanfile.py — 更灵活
from conan import ConanFile

class MyProject(ConanFile):
    requires = "fmt/10.2.1", "spdlog/1.13.0"
    generators = "CMakeDeps", "CMakeToolchain"

    def requirements(self):
        if self.settings.os == "Windows":
            self.requires("wil/1.0.230629.1")
```

## FetchContent（CMake 内置）

```cmake
include(FetchContent)

FetchContent_Declare(fmt
    GIT_REPOSITORY https://github.com/fmtlib/fmt.git
    GIT_TAG        10.2.1
)
FetchContent_Declare(json
    URL https://github.com/nlohmann/json/releases/download/v3.11.3/json.tar.xz
)

FetchContent_MakeAvailable(fmt json)

target_link_libraries(myapp PRIVATE fmt::fmt nlohmann_json::nlohmann_json)
```

适合小依赖。大依赖（Boost、LLVM）用 FetchContent 编译太慢。

## xmake 包管理

```lua
add_requires("fmt 10.2.1", "spdlog 1.13.0")
add_requires("boost", {configs = {asio = true}})

target("myapp")
    set_kind("binary")
    add_packages("fmt", "spdlog", "boost")
    add_files("src/*.cpp")
```

xmake 有自己的包仓库，也可对接 vcpkg 和 Conan。

## 最佳实践

- **锁定版本**：生产代码锁定依赖版本，不用 `latest` 或 `*`
- **manifest 模式**：vcpkg 用 `vcpkg.json`，不用全局安装
- **CI 缓存**：缓存 vcpkg/Conan 的下载和构建产物（`~/.cache/vcpkg`、`~/.conan2`）
- **最小依赖**：能用标准库解决的不引入第三方
- **审计安全**：定期检查依赖的 CVE（`conan audit`、vcpkg 的 port 版本）
- **vendor 策略**：关键依赖考虑 vendor 到仓库（FetchContent + 固定 hash）
