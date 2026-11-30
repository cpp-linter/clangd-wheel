# clangd-wheel

[![PyPI](https://img.shields.io/pypi/v/clangd-bin?labelColor=454a63&color=007ec6)](https://pypi.org/project/clangd-bin/)
[![ci](https://img.shields.io/github/actions/workflow/status/cpp-linter/clangd-wheel/test.yml?branch=main&label=ci&labelColor=454a63)](https://github.com/cpp-linter/clangd-wheel/actions/workflows/test.yml)
[![part of cpp-linter](https://img.shields.io/badge/part%20of-cpp--linter-ffc20a?labelColor=454a63)](https://cpp-linter.github.io/)

[clangd](https://clangd.llvm.org), the C and C++ language server from LLVM, as Python wheels
on PyPI. One `pip install` gives editors and coding agents code completion, go-to-definition,
diagnostics and clang-tidy checks, on Linux, macOS and Windows, x86_64 and arm64, with no LLVM
installation.

The package is named `clangd-bin` because the name `clangd` on PyPI belongs to another
project. It installs the `clangd` command.

[Website](https://cpp-linter.github.io/) ·
[PyPI](https://pypi.org/project/clangd-bin/) ·
[clangd documentation](https://clangd.llvm.org/) ·
[Discussions](https://github.com/orgs/cpp-linter/discussions)

## Quick start

```bash
pip install clangd-bin    # or: uv tool install clangd-bin
clangd --version
```

Pin a version to match the rest of your LLVM tools:

```bash
pip install "clangd-bin==21.*"
```

## Usage

clangd needs to know how each file is compiled. Generate a `compile_commands.json` with your
build system, for example with CMake:

```bash
cmake -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
```

Then point your editor at the `clangd` on PATH, or give it the full path from `which clangd`:

- **VS Code**: the [clangd extension](https://marketplace.visualstudio.com/items?itemName=llvm-vs-code-extensions.vscode-clangd)
  uses the `clangd` on PATH, or set `"clangd.path"`.
- **Neovim**: `vim.lsp.enable("clangd")` with [nvim-lspconfig](https://github.com/neovim/nvim-lspconfig).
- **Coding agents** and other LSP clients start `clangd` from PATH.

To check one file from the command line, the way the language server parses it:

```bash
clangd --check=src/main.cpp
```

`clangd` is installed straight into the environment's `bin/` (`Scripts\` on Windows), with no
Python wrapper in between. clang's builtin headers (`stddef.h`, `stdarg.h` and others) are
installed in `lib/clang/<version>/include` next to it, where clangd looks for them.

## Supported platforms

| Platform | Architecture | Wheel tag |
|----------|-------------|-----------|
| **Linux** (glibc 2.17+ and musl) | x86_64 | `manylinux_2_17_x86_64.manylinux2014_x86_64.musllinux_1_1_x86_64` |
| **Linux** (glibc 2.17+ and musl) | aarch64 | `manylinux_2_17_aarch64.manylinux2014_aarch64.musllinux_1_1_aarch64` |
| **macOS** 15+ | Intel (x86_64) | `macosx_15_0_x86_64` |
| **macOS** 11+ | Apple Silicon (arm64) | `macosx_11_0_arm64` |
| **Windows** | x86_64 | `win_amd64` |
| **Windows** | ARM64 | `win_arm64` |

The Linux binaries are fully static, so one wheel works on both glibc and musl distributions.
The macOS tags carry the minimum macOS version that the binaries declare. Wheels are available
for LLVM 18 and later.

The wheel version is the LLVM version, for example `23.1.6`. A packaging-only fix is released as
`23.1.6.1`.

## Where the binaries come from

The wheels contain clangd and clang's builtin headers from the
[clang-tools-static-binaries](https://github.com/cpp-linter/clang-tools-static-binaries) releases,
unchanged. Those are built from the official LLVM source releases, with build provenance
attestations. `sources.json` pins the SHA-512 of every file, and the build refuses any download
that does not match.

This is not an official LLVM project, so report problems with clangd itself
[upstream](https://github.com/clangd/clangd/issues).

## Contributing

See the [contributing guide](https://github.com/cpp-linter/clangd-wheel/blob/main/CONTRIBUTING.md)
and [open an issue](https://github.com/cpp-linter/clangd-wheel/issues) for packaging bugs and
feature requests.

## License

The build scripts and workflows in this repository are released under the
[MIT License](https://github.com/cpp-linter/clangd-wheel/blob/main/LICENSE). LLVM, and so the
wheels, are under the
[Apache License 2.0 with LLVM Exceptions](https://llvm.org/LICENSE.txt); the wheels carry its
license file.
