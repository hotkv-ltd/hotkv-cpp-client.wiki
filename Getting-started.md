This page repeats the install and first-use steps from the [README](https://github.com/hotkv-ltd/hotkv-cpp-client#readme). The README is the full guide and is always the most current.

## Install

hotkv-cpp is a CMake package. Add it as a subdirectory or fetch it (with
`FetchContent`/`ExternalProject`), then:

```cmake
find_package(hotkv-cpp CONFIG REQUIRED)   # if installed system-wide / via a package manager

add_executable(myapp main.cpp)
target_link_libraries(myapp PRIVATE hotkv::hotkv-cpp)
```

Or build and install it yourself:

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
cmake --install build --prefix /path/to/prefix
```

A pkg-config file (`hotkv-cpp.pc`) is also installed, for non-CMake build systems
(`pkg-config --cflags --libs hotkv-cpp`, add `--static` for a static library). The
install tree is relocatable. Release archives (static and shared, Linux, macOS,
Windows) are built by `.github/workflows/publish.yml`; an overlay vcpkg port is in
`ports/hotkv-cpp-client` (use it with `--overlay-ports`; its `tls` feature, on by
default, pulls in OpenSSL).

Requirements: CMake 3.20 or newer and a C++20 compiler (gcc 13, clang 16 or newer, or
MSVC 2022). With TLS on, OpenSSL is a private implementation detail: no public header
includes it, and `find_package(hotkv-cpp)` resolves it for static consumers.
`scripts/verify-install.sh <workdir> [cmake args]` builds, installs, moves the install
tree and compiles `tests/consumer` against it through both `find_package` and
pkg-config. Windows release packages are built without TLS (the runner has no OpenSSL);
for TLS on Windows, install OpenSSL (for example through vcpkg) and configure with its
toolchain file.

### CMake options

| Option | Default | Purpose |
|---|---|---|
| `HOTKV_CPP_WITH_TLS` | `ON` (if OpenSSL is found) | Build with TLS support |
| `HOTKV_CPP_BUILD_TESTS` | `ON` when top-level | Build the unit/integration test binaries |
| `BUILD_SHARED_LIBS` | `OFF` | Build a shared library instead of a static one |

## Quick start

```cpp
#include <hotkv/hotkv.hpp>
#include <iostream>

int main() {
    hotkv::Client client = hotkv::Client::connect("hotkv://127.0.0.1:6379");

    client.set("greeting", "hello, hotkv");
    std::optional<std::string> value = client.get("greeting");
    if (value) {
        std::cout << *value << "\n";
    }

    client.expire("greeting", 60);
    std::cout << "ttl: " << client.ttl("greeting") << "\n";
}
```

`hotkv::Client` is a small, cheaply-copyable handle around a shared connection
pool: copy it freely and use it from multiple threads.
