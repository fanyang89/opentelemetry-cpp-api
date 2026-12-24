# OpenTelemetry C++ (API-only)

This repository is a physically slimmed version of OpenTelemetry C++ that only
contains the API headers and minimal CMake packaging for installation and
`find_package`/`pkg-config` integration.

The API headers track [OpenTelemetry C++ v1.30.0](https://github.com/open-telemetry/opentelemetry-cpp/tree/v1.30.0/api/include).

## Build and install

```bash
cmake -S . -B build -DOTELCPP_INSTALL=ON
cmake --build build
cmake --install build --prefix /your/prefix
```

## Consume from another CMake project

```cmake
find_package(opentelemetry-cpp CONFIG REQUIRED COMPONENTS api)
target_link_libraries(your_target PRIVATE opentelemetry-cpp::api)
```

## pkg-config

```bash
pkg-config --cflags opentelemetry_api
```
