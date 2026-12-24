# Copyright The OpenTelemetry Authors
# SPDX-License-Identifier: Apache-2.0

cmake_minimum_required(VERSION 3.16)

set(OPENTELEMETRY_VERSION_NUMBER "1.30.0")
set(OPENTELEMETRY_VERSION_SUFFIX "")
set(OPENTELEMETRY_VERSION
    "${OPENTELEMETRY_VERSION_NUMBER}${OPENTELEMETRY_VERSION_SUFFIX}")

set(OPENTELEMETRY_ABI_VERSION_DEFAULT "1")

project(
  opentelemetry-cpp
  VERSION "${OPENTELEMETRY_VERSION_NUMBER}"
  LANGUAGES CXX)

include("${opentelemetry-cpp_SOURCE_DIR}/cmake/tools.cmake")

otelcpp_option_flag(OTELCPP_WITH_ABI_VERSION_1 "ABI version 1" ON)
otelcpp_option_flag(OTELCPP_WITH_ABI_VERSION_2
                    "EXPERIMENTAL: ABI version 2 preview" OFF)

if(OTELCPP_WITH_ABI_VERSION_1 AND OTELCPP_WITH_ABI_VERSION_2)
  message(
    FATAL_ERROR "Set either OTELCPP_WITH_ABI_VERSION_1 or OTELCPP_WITH_ABI_VERSION_2, not both")
endif()

if(OTELCPP_WITH_ABI_VERSION_2)
  set(OPENTELEMETRY_ABI_VERSION_NO "2")
elseif(OTELCPP_WITH_ABI_VERSION_1)
  set(OPENTELEMETRY_ABI_VERSION_NO "1")
else()
  set(OPENTELEMETRY_ABI_VERSION_NO "${OPENTELEMETRY_ABI_VERSION_DEFAULT}")
endif()

otelcpp_option_flag(OTELCPP_WITH_NO_DEPRECATED_CODE
                    "Do not include deprecated code" OFF)
otelcpp_option_variable(OTELCPP_WITH_STL "OFF" STRING
                        "Which version of the Standard Library for C++ to use")
otelcpp_option_flag(OTELCPP_WITH_GSL "Use Guidelines Support Library" OFF)
otelcpp_option_flag(OTELCPP_WITH_NO_GETENV "Disable environment access" OFF)
otelcpp_option_flag(OTELCPP_WITH_ASYNC_EXPORT_PREVIEW "Enable async export" OFF)
otelcpp_option_flag(OTELCPP_WITH_METRICS_BOUND_INSTRUMENTS_PREVIEW
                    "Enable bound synchronous metric instruments" OFF)
if(OTELCPP_WITH_METRICS_BOUND_INSTRUMENTS_PREVIEW AND NOT OTELCPP_WITH_ABI_VERSION_2)
  message(FATAL_ERROR
          "OTELCPP_WITH_METRICS_BOUND_INSTRUMENTS_PREVIEW requires OTELCPP_WITH_ABI_VERSION_2")
endif()
otelcpp_option_flag(OTELCPP_WITH_METRICS_EXEMPLAR_PREVIEW
                    "Enable exemplar within metrics" OFF)
otelcpp_option_flag(OTELCPP_WITH_THREAD_INSTRUMENTATION_PREVIEW
                    "Enable thread instrumentation" OFF)
otelcpp_option_flag(OTELCPP_WITH_OTLP_GRPC_CREDENTIAL_PREVIEW
                    "Enable gRPC credentials option" OFF)
otelcpp_option_flag(OTELCPP_WITH_OTLP_HTTP_COMPRESSION
                    "Include gzip compression for OTLP HTTP" OFF)
otelcpp_option_flag(OTELCPP_WITH_ETW "Include ETW compile definitions" OFF
                    AVAILABLE_CONDITION WIN32)

set(OPENTELEMETRY_INSTALL_default ON)
if(NOT CMAKE_SOURCE_DIR STREQUAL CMAKE_CURRENT_SOURCE_DIR)
  set(OPENTELEMETRY_INSTALL_default OFF)
endif()
otelcpp_option_flag(OTELCPP_INSTALL "Whether to install opentelemetry targets"
                    ${OPENTELEMETRY_INSTALL_default})

include(GNUInstallDirs)
include("${opentelemetry-cpp_SOURCE_DIR}/cmake/otel-install-functions.cmake")

if(OTELCPP_WITH_GSL)
  include("${opentelemetry-cpp_SOURCE_DIR}/cmake/ms-gsl.cmake")
endif()

add_subdirectory(api)
include(CMakePackageConfigHelpers)

if(OTELCPP_INSTALL)
  otel_install_cmake_config()
  otel_install_components()
  otel_install_thirdparty_definitions()
endif()

set(OPENTELEMETRY_ABI_VERSION_NO
    "${OPENTELEMETRY_ABI_VERSION_NO}"
    CACHE STRING "opentelemetry-cpp ABI version" FORCE)
set(OPENTELEMETRY_VERSION
    "${OPENTELEMETRY_VERSION}"
    CACHE STRING "opentelemetry-cpp version" FORCE)
