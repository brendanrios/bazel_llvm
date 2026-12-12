# `bazel_llvm`: LLVM libraries and binaries for bazel

[![CI](https://github.com/brendanrios/bazel_llvm/actions/workflows/ci.yaml/badge.svg)](https://github.com/brendanrios/bazel_llvm/actions/workflows/ci.yaml)


## Overview

Pre-built [LLVM releases](https://releases.llvm.org/download.html) to use
as dependencies in bazel projects:

 * `@llvm//<version>` provides a `cc_library` that can be used as
   `dep` for C++ apps in bazel that link against LLVM.
 * `@llvm//<version>:<bin>` provides pre-built LLVM binaries, e.g.
   `@llvm//10.0.0:clang` provides clang 10 binary. This can be used as
   a `data` dep of scripts.

Supported compiler / OS versions:

 * Ubuntu Linux 18.04 with clang / gcc >= 7.
 * macOS >= 10.15.

LLVM 16.0.0 is available on Linux only.

## Getting Started

Add the following to your WORKSPACE file:

```py
http_archive(
    name = "llvm",
    strip_prefix = "bazel_llvm-<stable-commit>",
    urls = ["https://github.com/brendanrios/bazel_llvm/archive/<stable-commit>.tar.gz"],
)

load("@llvm//tools/bzl:deps.bzl", "llvm_deps")
llvm_deps()
```

In your BUILD files, reference `@llvm//<version>:<target>`:

```py
# Link against LLVM 10.0.0 as a regular C++ dependency:
cc_library(
    name = "my_lib",
    srcs = ["my_lib.cc"],
    copts = ["-std=c++14", "-fno-rtti"],  # required
    deps = ["@llvm//10.0.0"],
)

# Use pre-compiled opt as a data dependency:
sh_binary(
    name = "my_script",
    srcs = ["my_script.sh"],
    data = ["@llvm//10.0.0:opt"],
)
```

See the [examples](examples/) directory for further usage.


## Known issues

* This uses LLVM releases archives, which are Release builds without
  assertions enabled. To use a debug build, or one with assertions
  enabled, you would need to provide your own build archive and update
  the archives in [tools/bzl/deps.bzl](tools/bzl/deps.bzl).
