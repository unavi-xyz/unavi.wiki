When using the [Nix](https://nixos.org/) flake, dependencies are installed automatically and the app can be built with:

```nu
nix build .#unavi
```

If not using Nix, follow these steps:

# 1. Install Dependencies

## UNAVI

- A [Rust](https://www.rust-lang.org/) nightly toolchain, following to the provided `rust-toolchain.toml`
- Any required [Bevy dependencies](https://bevyengine.org/learn/quick-start/getting-started/setup/#installing-os-dependencies)

### Linux

- The [mold](https://github.com/rui314/mold) linker is used by default when targeting Linux

## WASM

- The [wasm32-wasip2](https://doc.rust-lang.org/nightly/rustc/platform-support/wasm32-wasip2.html) rustc target (already installed if using `rust-toolchain.toml`)
- [lld](https://lld.llvm.org/) for Rust linking
- [binaryen](https://github.com/WebAssembly/binaryen) for WASM optimizations
- [wasm-tools](https://github.com/bytecodealliance/wasm-tools) for component conversion
- [wac-cli](https://github.com/bytecodealliance/wac) for component composition

# 2. Build

Build required WASM assets using the provided [Nushell](https://www.nushell.sh/) script:

```nu
nu scripts/build-wasm.nu
```

Then build the app with cargo:

```nu
cargo build -p unavi --release
```