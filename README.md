# OpenTelemetry C++ (API-only)

Use this header-only package to instrument a C++ library without adding an SDK
dependency. The application can supply an OpenTelemetry SDK and exporters
separately. Without a configured provider, tracing uses a no-op implementation.

The headers match [OpenTelemetry C++ v1.30.0](https://github.com/open-telemetry/opentelemetry-cpp/tree/v1.30.0/api/include).
This fork tracks stable upstream releases. Upstream does not designate an LTS
branch.

## Install

From the repository root, use CMake 3.16 or newer and a C++ compiler:

```bash
prefix="$PWD/build/install"
cmake -S . -B build -DCMAKE_INSTALL_PREFIX="$prefix" -DCMAKE_INSTALL_LIBDIR=lib
cmake --install build
```

Installation is enabled by default for standalone builds. There is no library
binary to compile.

## Use with CMake

After defining your target, add:

```cmake
find_package(opentelemetry-cpp CONFIG REQUIRED COMPONENTS api)
target_link_libraries(your_target PRIVATE opentelemetry-cpp::api)
```

Pass `-DCMAKE_PREFIX_PATH="$prefix"` when configuring the consuming project.
To try this with the included C++14 example:

```bash
cmake -S check -B build/check -DCMAKE_PREFIX_PATH="$prefix"
cmake --build build/check
./build/check/opentelemetry_cpp_api_check
```

## Use with pkg-config

```bash
export PKG_CONFIG_PATH="$prefix/lib/pkgconfig${PKG_CONFIG_PATH:+:$PKG_CONFIG_PATH}"
pkg-config --modversion opentelemetry_api
pkg-config --cflags opentelemetry_api
```

## Compatibility

- ABI v1 is the default. For the experimental ABI v2, configure with
  `-DOTELCPP_WITH_ABI_VERSION_1=OFF -DOTELCPP_WITH_ABI_VERSION_2=ON`.
  Use the same ABI version across the application, libraries, and SDK.
- Prefer `OTELCPP_INSTALL` and `OTELCPP_WITH_STL` over the deprecated
  `OPENTELEMETRY_INSTALL` and `WITH_STL` options.
- When upgrading from the previous `1.25.0-dev` snapshot, check for includes
  under `opentelemetry/plugin/` and `opentelemetry/semconv/`. Upstream removed
  the plugin headers and several metric headers. Install into a fresh prefix
  to avoid picking up obsolete files.
