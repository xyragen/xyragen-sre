# Xyragen SRE (Software Reverse Engineering Framework)

Xyragen SRE is a CLI software reverse engineering framework written in C. It parses multiple architecture binaries into Apache Parquet maps, lifts machine code into compilable C and assembly using mathematical IR passes, transpiles output using KDL indexed TableGen definitions, and runs parallel cost scheduled unpacking.

## Features

### Multiple architecture binary loader and parquet mapping
Parses ELF, PE, and Mach-O executables across x86_64, ARM64, RISC-V, and MIPS, exporting sections, symbols, relocations, and basic block layouts into `.parquet` binary maps.
[not started]

### Multiple arch lifter
Disassembles mapped machine bytes into multiple architecture assembly and lifts C-compatible logic into Static Single Assignment (SSA) IR while preserving unliftable instructions as raw assembly blocks.
[not started]

### Human readable C from the decompiled binary
Simplifies raw lifted IR into clean, compilable C (`if/else`, `while`, `switch`) using constant folding, algebraic simplification, dead store elimination, and dominator tree structuring without relying on built in neural networks.
[not started]

### Transpiler
Uses `index.kdl` and unified LLVM TableGen (`.td`) definitions inside `maps/` (such as `asm.td`, `c.td`, `cpp.td`, and `rust.td`) to iteratively rewrite cleaned C into target languages, handling multiple architecture predicates and rules directly inside TableGen while isolating incompatible blobs into lightweight FFI fallbacks when needed.
[not started]

### Unpacker and deobfuscator
Scans lifted output for high Shannon entropy or faulty code patterns and schedules parallel worker threads using a longest job first algorithm so heavy decoders run alongside lightweight transforms until payloads are recovered.
[not started]

### Binary differ
Compares two binary versions by matching control flow graph topology and normalized SSA hashes to report exact instruction, branch, constant, and memory offset deltas.
[not started]

### CLI and .yml config
Provides a terminal only multi module command interface configured via `~/.config/xyragen-sre/config.yml` for managing workspaces, output paths, thread counts, and external scripting integration.
[not started]

## Building

```bash
git clone --recursive https://github.com/xyragen/xyragen-sre
cd xyragen-sre
make
```

## Usage

### Decompile the target binary to the default language (C)
```bash
xsre decompile ./target_bin --name my_project
```

### Decompile the target binary to a specific language (this example decompiles to Rust)
```bash
xsre decompile ./target_bin --name my_project --lang rust
```

### Unpack the packed binary
```bash
xsre unpack ./packed_bin --name unpacked_project
```

### Find the difference between 2 binaries
```bash
xsre diff ./binary_v1 ./binary_v2
```
