# UNAVI

To build the main UNAVI app you need the following dependencies. These are installed automatically when using the Nix flake.

- A [Rust](https://www.rust-lang.org/) nightly toolchain, following to the provided `rust-toolchain.toml`
- Any required [Bevy dependencies](https://bevyengine.org/learn/quick-start/getting-started/setup/#installing-os-dependencies)

## Linux

- The [mold](https://github.com/rui314/mold) linker is used by default when targeting Linux

# WASM

Beyond the base UNAVI app, you will need to build the runtime-required WASM assets.

These can be built by running the `scripts/build-wasm.nu` [Nushell](https://www.nushell.sh/) script, and require an additional set of dependencies:

- The [wasm32-wasip2](https://doc.rust-lang.org/nightly/rustc/platform-support/wasm32-wasip2.html) rustc target (already installed if using `rust-toolchain.toml`)
- [binaryen](https://github.com/WebAssembly/binaryen) for optimizations
- [wasm-tools](https://github.com/bytecodealliance/wasm-tools) for component conversion
- [wac](https://github.com/bytecodealliance/wac) for linking components