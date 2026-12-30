# Multi-Hardware Compilation & Portability Gap Analysis for LngN

**Document ID:** `02-hardware-compilation-gaps`  
**Status:** Research Baseline (Wave 1)  
**Target Audience:** LngN Language Design Spec & Compiler Architecture (Wave 2)  
**Last Updated:** December 2026

---

## 1. Executive Summary

Modern programming languages do not struggle to compile across diverse hardware because CPUs, WebAssembly runtimes, consoles, or GPUs are fundamentally incompatible. They struggle because **legacy language semantics leak host-machine accidents** (pointer width, endianness, undefined behavior, platform `libm` drift, JIT assumptions, implicit CPU-only execution models) directly into user code, while **monolithic compiler backends** force teams into a painful trilemma between:

1. **Sub-second debug iteration speed** (essential for game feel tuning and AI-assisted edit-compile-test loops),
2. **Peak release performance** (SIMD auto-vectorization, LTO, instruction scheduling), and
3. **Universal & NDA target reach** (WebAssembly, mobile, RISC-V, GPUs, and closed-SDK consoles like PS5, Xbox Series X|S, and Nintendo Switch/Switch 2-class hardware).

Because **LngN** is co-authored by **Gemini (AI)** and a **human systems/game developer** with three core pillars — *(1) effortless multi-hardware compilation, (2) best-in-class game industry capability, and (3) simplicity for AI accuracy and human auditability* — LngN cannot adopt either extreme:
- It **must not** attempt Zig's multi-year path of hand-writing optimizing native machine-code backends for every ISA from scratch at Stage 0.
- It **must not** adopt MLIR's massive C++/TableGen complexity or lock itself exclusively to slow LLVM debug pipelines or JIT-dependent runtimes.

### Core Architectural Recommendation

LngN should compile through a **single, small, strictly typed SSA Mid-Level IR (`MIR`)** partitioned into two cleanly verified dialects sharing one canonical data-layout engine:
- **`CpuMIR`**: Deterministic, zero-UB SSA IR with explicit overflow semantics, lexical floating-point determinism modes (`@fp(strict)` vs `@fp(fast)`), explicit alignment/endianness, and first-class portable vector/SIMD operations.
- **`GpuMIR`**: A statically enforced subset of `CpuMIR` (no recursion, no dynamic heap allocation, structured control flow, uniformity/barrier checks, explicit GPU address spaces, and bit-identical `layout(gpu)` structs shared with CPU code).

From this IR, LngN executes a **staged multi-tier backend architecture**:
- **Stage 0 (Bootstrap & Universal Reach):** Emit **strict, UB-free C11** (for universal CPU + immediate NDA console SDK compatibility via parallel split-unit Clang `-O0` + PCH for dev, Clang/MSVC `-O3` for release, and an optional scalarized-SIMD TinyCC bootstrap mode on Linux/Win64-x64) and **WGSL + Naga** (for zero-C++-dependency portable GPU compilation to Vulkan SPIR-V, Metal MSL, DirectX HLSL, and WebGPU WGSL).
- **Stage 1 (Sub-Second Dev + Peak Native Release + Native Web):** Add a **fast native dev backend** (**Cranelift** if Stage-0 host is Rust, or parallel split-unit Clang `-O0` + PCH fallback otherwise), direct **LLVM 22+ IR emission** for `-O3`/LTO/SIMD release builds, and a **direct WebAssembly 2.0/3.0 binary emitter** (~3–5 kLOC) bypassing Emscripten bloat.
- **Stage 2 (AAA GPU & Self-Hosting Maturity):** Add direct **SPIR-V binary emission** + a **Slang / DXC / PTX bridge** from `GpuMIR` for AAA Shader Model 6.10, ray tracing, mesh shaders, cooperative vectors, CUDA PTX, and console shader toolchains.

> **Wave 2 Coordination Note:** Adopting **Cranelift** as the Stage-1 fast dev backend creates a direct host-language coupling with Rust (or requires a thin C FFI shim around `cranelift-jit`/`cranelift-object`). Wave 2 must align the Stage-0 compiler host choice (`04-prior-art-and-benchmarks.md`) with the dev-backend choice here.

---

## 2. Target Hardware Landscape & Constraints (2026 Baseline)

A game-ready language in 2026 must treat heterogeneous hardware as a first-class design constraint rather than an afterthought bolted on via `#ifdef` macros.

| Hardware Class | Representative Targets | Execution & Memory Constraints | ABI / Toolchain Constraints | Critical Game-Dev Pitfalls |
| :--- | :--- | :--- | :--- | :--- |
| **x86_64 Desktop / Handheld** | Windows 11, Linux (SteamOS / Steam Deck), legacy macOS | **TSO** (strong) memory model; 4 KiB pages; microarch tiers `x86-64-v1` (SSE2) through `v3` (AVX2+FMA) and `v4` (AVX-512 / AVX10.2) | Divergent ABIs: **System V AMD64** (Linux/macOS) vs **Win64** (MSVC/MinGW: `long` is 32-bit, shadow space, XMM callee-saves) | Code developed on x86_64 silently hides data races (TSO masks missing Acquire/Release fences) and breaks on ARM64; AVX2/AVX-512 binaries crash with `SIGILL` on older CPUs without runtime dispatch. |
| **ARM64 / AArch64** | Apple Silicon (M1–M4+), iOS, Android, Windows-on-ARM, Nintendo Switch-class | **Weakly ordered** memory model; **16 KiB pages** on Apple Silicon/iOS (and 4 KiB/16 KiB on Android 15+); iOS enforces strict **W^X (no JIT)**; Pointer Authentication (PAC); big.LITTLE thermal throttling | AAPCS64 variants (Apple Darwin deviates on variadics, `x18` reserved register, stack alignment); Android NDK API-level pinning | `sdiv` by zero returns `0` instead of trapping; weak ordering exposes race conditions in lock-free job systems; unaligned atomic ops trap; thermal throttling punishes GC/excessive memory traffic. |
| **RISC-V (`riscv64`)** | Open silicon SBCs, emerging Linux handhelds, edge compute (RVA22/RVA23 profiles) | **RVWMO** (weakly ordered); optional extensions (`G`, `C`, `V` / RVV 1.0); vector register length `VLEN` unknown at compile time (128–1024+ bits) | LP64D ABI; nascent OS/graphics driver ecosystem; strict extension gating via profiles | Fixed-width SIMD assumptions fail on RVV; `div` by zero returns `-1` silently; unaligned loads may trap or emulate slowly in firmware on low-end cores. |
| **WebAssembly (WASM 2.0 / 3.0)** | Chrome, Firefox, Edge, Safari 26+/27+, WASI 0.2/0.3 edge runtimes | Sandboxed 32-bit linear memory (4 GiB cap) or **Memory64** (up to 16 GiB in browsers, but loses 32-bit guard-page bounds-check elision -> measurable perf hit); no raw syscalls; structured control flow only | Fixed-width **128-bit SIMD** universal (Chrome 91+, Firefox 89+, Safari 16.4+); **Relaxed SIMD** standardized in Wasm 3.0 (non-deterministic by design, Safari lagging behind flag); **Threads** need `SharedArrayBuffer` + COOP/COEP headers; **WebGPU** shipped across all 4 engines by late 2025/2026 (platform-conditional on Android/mobile, iOS tab RAM cap ~1.5–2 GiB) | COOP/COEP headers break itch.io/portal embeds unless single-threaded fallback exists; large runtimes (Go/C# Blazor) bloat download sizes; Godot 4 C# still cannot export to web as of late 2026; blocking main thread freezes browser tab. |
| **Consoles (NDA)** | PlayStation 5, Xbox Series X\|S, Nintendo Switch / Switch 2-class | **Strict AOT-only (no JIT / no W+X pages)** enforced by OS hypervisor & TRC/XR/Lotcheck certification; fixed unified RAM pools (e.g., 16 GiB shared CPU/GPU); hard OOM kills (no swap) | **NDA-gated SDKs**: Sony Prospero (Clang/LLVM-derived), Xbox GDK (MSVC & Clang/LLVM `Gaming.Xbox.*x64`), Nintendo SDK (LLVM-based since 2016; upstream LLVM target RFC posted Oct 2026). Proprietary graphics APIs (AGC/GNM, DirectX 12.X, NVN). Mandatory **C/C++ ABI entrypoints**. | Open-source compilers cannot legally distribute NDA SDK headers/linkers or console-specific patches in public repos; any language that cannot emit standard C/C++ or target LLVM cleanly is effectively barred from consoles. |
| **Vector / SIMD ISAs** | x86 SSE4.2 / AVX2 / AVX-512 / **AVX10.2**; ARM **NEON** / **SVE2** / **SME**; RISC-V **RVV 1.0**; WASM `v128` | Fundamental architectural split: **Fixed-width** (128/256/512-bit: SSE/AVX/NEON/WASM) vs **Vector-Length-Agnostic (VLA)** (SVE2, RVV 1.0) vs **2D Matrix Tiles** (ARM SME, Intel AMX) | Mask registers (`k0–k7` in AVX-512/AVX10, predicate regs `p0–p15` in SVE, `v0` mask in RVV); FMA rounding differences; lane-shuffle cost asymmetries | Hand-written intrinsics (`_mm256_*`, `vaddq_f32`) create 4x code duplication and AI hallucination traps; naive auto-vectorization is fragile and silently degrades by 4–8x on minor loop edits. |
| **GPU Compute & Graphics** | Vulkan (**SPIR-V**), WebGPU (**WGSL**), Apple Metal (**MSL / AIR v2.8+**), Direct3D 12 (**DXIL SM 6.x–6.10**), NVIDIA CUDA (**PTX -> SASS**), Console shader compilers | SIMT wavefront/warp lockstep execution (32 or 64 lanes); no recursion; no general heap `malloc`; distinct memory spaces (`uniform`, `storage`, `workgroup`/`shared`, `private`); strict **uniformity** requirements for barriers & texture derivatives (`ddx`/`ddy`) | Fragmented target IRs (SPIR-V, DXIL, AIR, PTX, WGSL) + proprietary console binaries; divergent coordinate systems (Y-flip, depth `[0,1]` vs `[-1,1]`), binding models (descriptor sets vs root signatures vs argument buffers), and struct alignment (`std140` vs `std430` vs C ABI) | CPU/GPU struct padding mismatches cause silent visual corruption; writing shaders in a separate language (HLSL/GLSL/WGSL) splits math types, constants, and validation across two worlds. |

---

## 3. Backend & Target Comparison Matrices

### 3A. CPU Backend & IR Strategy Matrix

Ratings reflect 2026 production status and the constraints of a **1-human + AI (Gemini)** core team.

| Backend Strategy | Debug Compile Speed | Release Runtime Perf (vs Clang `-O3`) | Target & Console Coverage | SIMD & Debug Info (DWARF / PDB) | Engineering Effort (1 Human + AI) | Deterministic Cross-Compile & Auditability |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **LLVM (v22/23)** | **Slow** (1x baseline; heavy IR verification & pass pipeline, 50–300 ms/file even at `-O0`) | **100%** (gold standard: LTO, PGO, SLP/loop vectorizers, AVX10/SVE2/RVV) | **Excellent** (x86_64, ARM64, RISC-V, WASM, SPIR-V official, DirectX/DXIL official as of Sept 2026; consoles via LLVM bitcode or vendor forks, though version-pinning friction exists) | **Full** (all vector ISAs + DWARF v5 + CodeView/PDB) | **Medium** (~3–5 person-months for MIR->LLVM emitter; high build/packaging tax: multi-GB C++ lib, ABI churn across LLVM versions) | **Medium** (good determinism with flags, but opaque C++ black box; hard for AI/human to debug miscompiles) |
| **Cranelift** (Bytecode Alliance, Rust) | **Very Fast** (~2–4x faster than LLVM `-O0`, ~5–10x faster than LLVM `-O2` codegen; ~17–40% faster end-to-end Rust builds) | **~65–85%** (good register alloc + e-graph mid-end; lacks full loop vectorization, LTO, and aggressive inlining) | **Partial** (`x86_64`, `aarch64`, `riscv64`, `s390x`, Pulley bytecode; **NO WebAssembly output**, **NO NDA console targets** without custom ABI/object work) | **Partial** (128-bit SIMD on x86_64/aarch64/riscv64; basic DWARF/unwind, weaker PDB/Windows debug UX than LLVM) | **Low–Medium** (~2–4 person-months if compiler host is Rust; +2 months C-FFI overhead if host is non-Rust) | **High** (clean Rust library, deterministic output, actively fuzzed via CLIR, easy to embed in a single binary) |
| **QBE 1.3** (Pure C99, May 2026) | **Ultra-Fast** (~5–15x faster than LLVM `-O0`; streaming per-function SSA) | **~60–65%** (>63% of `gcc -O2` on vanilla CoreMark in v1.3; ~70% with manual inlining; no automatic inlining) | **Limited** (`x86_64` SysV + Win64 ABI added in 1.3, `aarch64` Linux/Apple, `riscv64`; **NO WASM**, **NO consoles**, emits text `.s` needing external assembler) | **Poor for Games** (**NO SIMD / vector types**, **NO full DWARF/PDB** debug info beyond basic location directives) | **Very Low** (~1–2 person-months; ~14–15 kLOC readable C99, full C ABI lowering built in!) | **High** (trivial to read/audit, but external assembler dependency breaks pure single-binary hermeticity unless bundled) |
| **Strict C11 Emission** (+ Clang `-O0`/PCH, MSVC, or optional TCC) | **Medium w/ Split-Clang `-O0`+PCH** (~1–1.5x, parallelized per module); **Fast w/ TCC** (~3–8x, but Linux/Win64-x64 scalarized fallback only) | **92–100%** (via Clang/GCC/MSVC `-O3` + LTO; minor gap on explicit tail-calls or custom calling conventions) | **Unmatched (100%)** — compiles to **every CPU, WASM (Emscripten/WASI), and EVERY NDA Console SDK** (PS5 Prospero, Xbox GDK, Switch LLVM) day one! | **Good w/ Clang/MSVC** (SIMD via vector extensions/intrinsics, `<stdatomic.h>`, `#line` -> GDB/LLDB/PDB); **Poor w/ TCC** (no `vector_size`, incomplete `<stdatomic.h>`, no PDB, weak macOS ARM64) | **Very Low** (~1–2 person-months for clean MIR->C11 emitter; zero backend maintenance across new CPUs) | **Very High Auditability** (both human & Gemini can read exact emitted C11!), **Medium-High Determinism** (requires UB scrubbing + per-compiler CLI flags & guarded pragmas) |
| **MLIR** (LLVM Project) | **Very Slow** (multi-dialect lowering + LLVM codegen; massive C++ compile times for compiler itself) | **95–100%** (excellent for polyhedral tensor/AI compute kernels; overkill for general gameplay control flow) | **Good for AI/CPU** (inherits LLVM CPU + NVPTX/AMDGPU/SPIR-V), **Poor for Graphics** (no turnkey WGSL/MSL/DXIL graphics shader stack) | **Full** (via LLVM lowering), but steep debug-info preservation effort across dialect passes | **Extreme** (12–24+ person-months; TableGen, dialect conversion churn, huge C++ dependency) | **Low** for a small team (high cognitive load; opaque pass interactions) |
| **Custom Native SSA Backend** (e.g., Zig x86_64/ARM64) | **Ultra-Fast** (~5x faster than LLVM `-O0` in Zig 0.15–0.17; ~228–288 ms incremental rebuilds on `x86_64-linux` in Zig 0.17) | **~50–75%** (for years; matching LLVM `-O3` takes decades & dozens of engineers) | **Very Narrow initially** (each ISA + OS object format + ABI + unwinder must be hand-built; Zig 0.17 incremental ELF linker is still `x86_64-linux`-only) | **High Risk** (Zig 0.15–0.17 required years of funded work to reach usable x86_64 ELF DWARF; `aarch64`/Mach-O/COFF still trail) | **Prohibitive** (24–60+ person-months per major ISA with SIMD + DWARF/PDB + ABI compliance) | **High** once mature, **Catastrophic** schedule risk for a 1-human + AI team |
| **Custom Direct WASM 2.0/3.0 Emitter** | **Ultra-Fast** (10–30x faster than Clang/Emscripten; single linear pass) | **~80–95%** (browser V8/SpiderMonkey/JSC JITs do the heavy machine-code register alloc & instruction selection!) | **Web & WASI Only** (pairs naturally with native CPU backends) | **Good** (direct `v128` SIMD emission; standard WASM DWARF/name sections) | **Low** (~1.5–3 person-months; ~3–5 kLOC because WASM needs no register allocator or scheduler!) | **Very High** (zero Emscripten/Node/Python glue; deterministic binary output) |

### 3B. GPU Kernel Lowering Strategy Matrix

| GPU Lowering Path | Supported GPU Targets | AAA Graphics / Compute Features (2026) | Compiler Footprint & Dependencies | Engineering Effort (1 Human + AI) | Key Limitation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`GpuMIR` -> WGSL + Naga** (Rust `wgpu/naga` or Go `gogpu/naga`) | **WGSL** (WebGPU), **SPIR-V** (Vulkan), **MSL** (Metal), **HLSL** (DX12 via DXC), **GLSL** (OpenGL/ES) | Compute, vertex, fragment, storage/uniform buffers, subgroups, basic bindless; **lags** on RT pipelines, mesh shaders, SM 6.10 cooperative vectors, CUDA | **Small & Pure** (~40–60 kLOC Rust or Go; **zero C++ / LLVM dependency**; embeddable in single binary) | **Very Low** (~1–2 person-months; WGSL is human-readable, strictly typed, and 1:1 with `GpuMIR`) | No CUDA PTX; no direct console binaries; trails bleeding-edge DX12/Vulkan extensions by 6–18 months. |
| **`GpuMIR` -> Direct SPIR-V + SPIRV-Cross / Naga** | **SPIR-V** native, plus translated MSL, HLSL, WGSL, GLSL | Full Vulkan compute & graphics (mesh shaders, ray queries, `VK_KHR_shader_abort`, bindless) | **Small–Medium** (direct SPIR-V emitter is ~4–6 kLOC; optional `spirv-val`/`spirv-opt` C++ tools) | **Medium** (~3–5 person-months; SPIR-V structured CFG & decoration rules require strict validation) | Translation from advanced Vulkan SPIR-V down to WebGPU WGSL or Metal MSL can break if extensions exceed target subset; no direct PTX. |
| **`GpuMIR` -> Slang Bridge** (Khronos-governed, 2024–2026) | **SPIR-V**, **DXIL** (via DXC), **MSL**, **WGSL**, **GLSL**, **CUDA / PTX**, **C++ CPU** | **Best-in-Class** (ray tracing, mesh shaders, bindless, neural cooperative vectors, autodiff, HLSL/Vulkan parity) | **Heavy** (~300k+ LOC C++ compiler + DXC for DXIL; best invoked as optional bundled/external toolchain) | **Low–Medium** (~2–3 person-months to emit clean Slang source or link `libslang` C API) | Large C++ binary footprint; two-hop diagnostics require source-map translation back to LngN lines. |
| **LLVM SPIR-V + DirectX (DXIL) Backends** | **SPIR-V** (official 2025), **DXIL** (promoted to official LLVM target Sept 2026; `clang-dxc` default in LLVM 24), **NVPTX**, **AMDGPU** | Compute-strong; graphics & ray-tracing shader pipelines still actively maturing via `clang-dxc` | **Massive** (full LLVM monorepo + Clang HLSL intrinsics) | **High** (~6–12 person-months; GlobalISel/SPIR-V address space and graphics-metadata edge cases) | No native Apple MSL/AIR or WebGPU WGSL output; slow shader compile times; heavy memory footprint. |
| **MLIR GPU Dialects** (`gpu`, `spirv`, `nvvm`, `rocdl`) | **PTX**, **AMDGPU**, **SPIR-V** (compute-centric) | Excellent for AI/ML tensor fusion & HPC compute; **weak** for graphics rasterization pipelines | **Extreme** (MLIR + LLVM C++ stack) | **Extreme** (12+ person-months) | Poor fit for game graphics shaders (MSL, DXIL, WGSL, descriptor/render-pass bindings). |

---

## 4. Deep-Dive Analyses

### 4.1 Toolchain Fragmentation, Sysroot Hell & Existing Language Gaps

#### The Gap
Across current mainstream languages, compiling the *same* game or systems library for Windows x64, macOS ARM64, Linux x64/ARM64, Android, iOS, WebAssembly, and a console devkit requires an unmaintainable tangle of OS-specific build tools, Docker images, SDK sysroots, and language-specific workarounds:

- **C and C++:** Suffer from **build-system and sysroot hell** (CMake, Ninja, MSBuild, Xcode, Meson, Bazel, pkg-config) paired with preprocessor header parsing (`O(translation_units × headers)`) and macro namespace pollution (`<windows.h>` defining `min`/`max`/`near`/`far`). Cross-compiling Linux binaries ties outputs to the host's `glibc` symbol versions unless routed through containers or custom sysroots. Struct layouts and primitive widths vary silently across platforms (`long` is 64-bit on Linux/macOS LP64 and 32-bit on Windows LLP64; `char` signedness varies between x86 and ARM). C++ name mangling and standard library ABIs (`libstdc++` vs `libc++` vs MSVC STL) break binary compatibility across compiler versions.
- **Rust:** Solves build-system uniformity with Cargo, yet suffers **slow LLVM compile times** driven by aggressive generic monomorphization and bloated unoptimized LLVM IR passed through LLVM's heavy pass pipeline. Even in late 2026, `rustc_codegen_cranelift` remains an opt-in nightly/dev-only backend (with active 2026 Rust Project Goals still targeting a 2x internal speedup), and `rustc_codegen_gcc` (made `rustup`-installable in Jan 2026) targets GCC-dominated Linux/embedded niches rather than fast game iteration. Cross-compilation still requires external C linkers and target sysroots (leading developers to wrap Cargo in `cargo-zigbuild` or `cross`). Worse for game studios, **NDA consoles are Tier 3 / out-of-tree targets**, forcing studios to maintain private `rustc` forks synchronized with Sony/Nintendo proprietary LLVM branches.
- **C# (.NET / Unity / Godot):** Trapped in a **JIT vs AOT schism**. Desktop editors rely on JIT (CoreCLR RyuJIT), while iOS and consoles forbid JIT under OS W^X security policies, requiring Unity IL2CPP (C# IL -> C++ -> native) or .NET NativeAOT. Even by late 2026, **Unity 6.7 LTS** (Dec 9, 2026) kept Mono in the Editor with only an *experimental* CoreCLR desktop player (`.NET 10`), while the full CoreCLR Editor + `.NET 10`/C# 14 debuted only in **Unity 7.0 beta (`7000.0.0b1`, Dec 14, 2026)** — and iOS/consoles remain IL2CPP/AOT! While .NET NativeAOT ships real console titles, the split fractures semantics: NativeAOT restricts runtime reflection, dynamic code emission, and arbitrary generic instantiation over value types, while breaking legacy AppDomain-style editor hot-reload. Achieving native SIMD speed in Unity requires opting into a *separate* restricted language subset (**Unity Burst**, backed by LLVM). Meanwhile, Godot 4 C# still cannot export to WebAssembly as of late 2026 due to runtime/AOT web packaging friction.
- **Go:** Excels at fast compilation and single-binary cross-compilation *only when `CGO_ENABLED=0`* — which is impossible for games that must call Vulkan, Metal, Direct3D, SDL, audio APIs, or console SDKs. Although **Go 1.26 (Feb 2026)** introduced the **Green Tea GC** (10–40% lower GC overhead) and cut baseline **CGO overhead by ~30%**, Go still imposes (a) mandatory tracing GC write barriers and background marking jitter incompatible with strict 8.3 ms (120 fps) frame budgets, (b) goroutine-to-OS-thread stack/scheduler switches across every C/GPU API call, (c) no first-class portable SIMD intrinsics, and (d) zero official NDA console OS targets — forcing Go game engines like **Ebitengine** to resort to transpiling Go -> WebAssembly -> C++ (`go2cpp`) or maintaining custom Cgo/runtime shims just to ship on Nintendo Switch.
- **Zig:** Demonstrated the gold standard for **hermetic single-binary cross-compilation** (`zig cc` shipping musl, glibc ABI stubs, MinGW-w64 `.def` import libraries, macOS `libSystem` stubs, and LLD/native linkers in one ~50–100 MB archive). However, Zig also taught a crucial cautionary lesson on **self-hosted native backends**: even with a funded full-time core team and hundreds of contributors, it took years to make the self-hosted `x86_64` backend the Debug-mode default (Zig 0.15 in late 2025, expanded in Zig 0.16 in April 2026), unfinished backends had to be pruned (issue #23933), and even with **Zig 0.17.0 / 0.17.1 (Oct/Nov 2026)** shipping a split `configurer`/`maker` build system, the **Build Server Protocol**, and practical opt-in incremental compilation with the new ELF linker on `x86_64-linux` (~228–288 ms rebuilds on a ~36s project), incremental mode remains `x86_64-linux`-only and off by default, `aarch64` self-hosted still trails `x86_64`, `-fllvm` remains an escape hatch, and **LLVM 22 remains mandatory for Release builds**.
- **Mojo / MLIR:** In August 2026, Modular shipped **Mojo 1.0** and open-sourced its compiler (Apache 2.0 w/ LLVM exceptions), validating MLIR for heterogeneous CPU/GPU AI and HPC kernels. However, MLIR's multi-dialect infrastructure (C++ template-heavy APIs, TableGen, dialect-conversion frameworks, tight LLVM monorepo coupling) entails massive compiler build times, steep cognitive overhead for human/AI contributors, slow debug compilation, and poor out-of-the-box integration with real-time graphics shader targets (WGSL, MSL, DXIL).

#### Root Cause
Existing toolchains conflate **host system environment discovery** with **compilation**, couple **frontend semantics to a single monolithic backend** (LLVM, CoreCLR, or Go's GC runtime), and assume either *dynamic JIT availability* (broken on consoles/iOS) or *POSIX/C system headers installed on disk* (broken for hermetic cross-compilation).

#### LngN Architecture Proposal
1. **Single-Binary Hermetic Cross-Compiler (`lngn`):** Adopt Zig's sysroot-stub architecture directly. Bundle minimal, license-clean target artifacts inside the `lngn` toolchain distribution:
   - `musl` libc sources/prebuilts + versioned `glibc` ABI stub libraries (targeting any `glibc` version down to 2.17 without installing Linux containers),
   - MinGW-w64 `.def` import library generator (no Windows SDK required to cross-compile Windows `.exe`/`.dll` from Linux/macOS),
   - Apple Darwin `.tbd` stub definitions for `libSystem`/Metal/CoreAudio (allowing macOS/iOS object/binary linking or clean Xcode handoff),
   - Embedded **LLD** (or compact target linkers) + WASI/WebGPU runtime shim (<100 KB).
2. **Zero-Config Build Manifest (`lngn.toml` or declarative `build.lngn`):** Replace CMake/Autotools with one declarative, statically analyzable manifest readable by both Gemini and humans. Target triples are first-class CLI flags:
   - `lngn build --target=x86_64-windows`
   - `lngn build --target=aarch64-macos`
   - `lngn build --target=wasm32-webgpu`
   - `lngn build --target=c11-console --emit-bundle=./out/ps5_bundle`
3. **First-Class NDA Console Bundle Export (`--emit-bundle`):** Instead of fighting NDA walls with private compiler forks, LngN emits a **self-contained, deterministic C11 bundle** (`.c` + `.h` + `compile_commands.json` + SHA-256 manifest) that drops directly into Sony Prospero (Clang), Xbox GDK (MSVC/Clang), or Nintendo SDK (LLVM) projects as a static library with clean C ABI headers.
4. **Reproducible Builds by Default:** Canonicalize all embedded file paths, zero archive timestamps, sort symbol emission deterministically, and hash MIR inputs so CI and human/AI developer builds are bit-for-bit identical across host OSes.

#### Trade-Offs
- **Toolchain download size:** Bundling libc/ABI stubs + LLD + optional Clang/LLVM increases the full `lngn` SDK download to ~80–180 MB (though a lightweight dev-only distribution without LLVM can stay ~25–40 MB).
- **Stub maintenance burden:** Apple Darwin SDKs, Windows APIs, and glibc symbol tables evolve annually; LngN must automate stub updates (e.g., leveraging open-source Zig/LLVM-libc/MinGW-w64 metadata) rather than curating them manually.
- **NDA console profiling/linking:** Final console linking and platform-specific SDK calls still require the developer's licensed NDA devkit machine; LngN solves portable game-logic/engine compilation, not legal bypass of console signing/packaging.

---

### 4.2 The Compile-Speed vs Runtime-Performance vs Console-Reach Trilemma

#### The Gap
Game developers iterate thousands of times a day (tweaking physics, UI, shaders, AI behaviors), and Gemini-assisted coding thrives on rapid edit-compile-verify loops (<1 second). Yet shipping games demand every drop of CPU throughput (SIMD vectorization, devirtualization, inlining, LTO) across desktop, mobile, web, and consoles. No single existing compiler backend satisfies all three simultaneously:
- **LLVM** delivers 100% release speed and wide ISA reach, but hurts debug iteration times and pulls in a multi-gigabyte C++ dependency.
- **Cranelift** delivers 2–10x faster codegen than LLVM, but leaves 15–35% release performance on the table and lacks WebAssembly and console outputs.
- **QBE 1.3** is tiny (~15 kLOC) and ultra-fast, but lacks SIMD, WASM, inlining, and full debug info — disqualifying it as a primary game backend.
- **C11 emission** reaches 100% of targets (including every NDA console), but invoking a full optimizing C compiler on every edit is slower than direct native codegen unless paired with parallel split-unit Clang `-O0` + precompiled runtime headers (PCH), and lightweight C compilers like TinyCC (`tcc`) lack vector extensions, full `<stdatomic.h>`, PDB symbols, and reliable macOS ARM64 support.

#### Root Cause
Conflating **development compilation** (where latency dominates and 60–75% of peak speed is plenty for 60 fps editor testing) with **release compilation** (where 100% peak throughput dominates and 10–60s CI build times are acceptable) inside one rigid backend pipeline.

#### LngN Architecture Proposal
Decouple the frontend completely from code generation via a **clean, frozen, typed SSA IR (`CpuMIR`)**, enabling pluggable backends chosen automatically by build profile (`dev`, `release`, `web`, `console`) with a **strictly staged engineering roadmap**:

1. **Tier 1 — Portable Universal & Console Backend (Strict C11 Emitter — Stage 0):**
   - Lower `CpuMIR` to clean, readable, UB-free C11 with `#line` directives mapping directly back to `.lngn` source lines.
   - Scrub every C undefined behavior and FP-contraction trap across **Clang, GCC, and MSVC** simultaneously:
     - **Wrapping & aliasing:** Emit explicit unsigned arithmetic casts for wrapping ops (`(int32_t)((uint32_t)a + (uint32_t)b)` — avoiding reliance on `-fwrapv`, which MSVC rejects), `memcpy`-based bitcasts (eliminating strict-aliasing TBAA traps across all compilers), explicit `_Alignas(N)` attributes, and explicit divide-by-zero/shift guards.
     - **Strict FP / FMA contraction:** Because **GCC** ignores `#pragma STDC FP_CONTRACT` (emitting `-Wunknown-pragmas` and still contracting FMA under its default `-ffp-contract=fast`) and **MSVC** lacks `#pragma STDC FP_CONTRACT` (using `#pragma fp_contract(off)` + `/fp:precise`), the C11 emitter MUST output **both** compiler-guarded pragmas (`#if defined(_MSC_VER)` -> `#pragma fp_contract(off)` / `#elif defined(__clang__)` -> `#pragma STDC FP_CONTRACT OFF` / `#endif`) **and** mandatory per-compiler CLI flags pinned in `compile_commands.json` and the bundle manifest (`-ffp-contract=off -fno-strict-aliasing` on GCC/Clang; `/fp:precise` on MSVC).
   - **Primary Stage-0 dev driver:** Invoke **parallel split-unit Clang `-O0` with a precompiled runtime header (PCH)** across Linux, macOS ARM64, and Windows (preserving full `<stdatomic.h>`, vector extensions, and DWARF/PDB). **TinyCC (`tcc`)** is strictly constrained to an *optional, scalarized-SIMD, single-threaded Linux/Win64-x64 bootstrap/fallback mode* (never the primary cross-platform dev driver, avoiding the `tcc` Mach-O ARM64, atomic, and PDB gaps hit by Zig's C backend).
   - Remains permanently supported as the **NDA Console & Exotic Hardware backend** (compiling cleanly under Sony Prospero Clang, Xbox GDK MSVC/Clang, and Nintendo LLVM SDK).
2. **Tier 2 — Fast Native Dev Backend (Cranelift — Stage 1):**
   - Emit `CpuMIR` directly to **Cranelift IR** (if Stage-0 host is Rust; or via a thin static `liblngn_cranelift` C-ABI crate if Stage-0 host is Zig/Go) for sub-second native `x86_64`, `aarch64`, and `riscv64` debug builds with 128-bit SIMD and hot-reloadable shared libraries (`.so`/`.dylib`/`.dll`).
   - *Contingency if host avoids Rust completely:* Keep parallelized split-unit **Clang `-O0` + PCH** as the primary cross-platform dev tier (with optional `tcc` scalarized fallback on Linux/Win64-x64), accepting ~2x slower incremental codegen in exchange for zero Rust/Cranelift dependency.
3. **Tier 3 — Peak Release Native Backend (LLVM 22+ — Stage 1):**
   - Lower `CpuMIR` directly to LLVM IR (bypassing C parsing overhead and preserving exact aliasing/noalias/vector/alignment/fast-math metadata that C loses).
   - Enables `-O3`, ThinLTO, PGO, AVX2/AVX-512/AVX10.2/NEON/SVE2/RVV auto-vectorization, and full DWARF v5 / Windows PDB debug symbols.
4. **Tier 4 — Direct WebAssembly 2.0/3.0 Backend (Stage 1):**
   - Emit `.wasm` binary modules directly from `CpuMIR` (~3–5 kLOC) without Emscripten, Python, or Node glue. Because browser engines (V8, SpiderMonkey, JavaScriptCore) perform register allocation and instruction selection themselves, direct WASM emission delivers sub-100ms compile times and ~85–95% of LLVM WASM runtime speed (with optional `wasm-opt` / LLVM release pass for final shipping builds).

#### Trade-Offs
- **Multi-backend parity risk:** Maintaining C11 + Cranelift + LLVM + Direct WASM risks semantic divergence between debug (`dev`) and release (`release`) builds. **Mitigation:** Build a **differential MIR fuzzer** (modeled on Zig 0.16's Smith fuzzer and Cranelift's CLIR fuzzer) in Stage 0 that compiles random valid `CpuMIR` programs through every active backend and asserts bit-identical stdout/memory checksums on every CI commit.
- **C11 emission performance ceiling:** Strict C11 cannot easily express guaranteed tail calls (`musttail`), custom register-based calling conventions, or inline assembly without compiler extensions. **Mitigation:** Keep C11 focused on portable game/engine code and console builds; rely on LLVM for peak x86_64/ARM64 desktop/mobile optimization.
- **Explicit Non-Goal:** LngN **will not** build custom optimizing native x86_64/ARM64 code generators in Stages 0–2. Replicating Zig's multi-year self-hosted backend investment would starve language design, tooling, and game-library quality.

---

### 4.3 Vector ISA Fragmentation (Fixed-Width vs VLA SIMD)

#### The Gap
High-performance games rely on SIMD for skinning, physics broadphase/narrowphase, particle updates, audio DSP, and math kernels (`vec4`/`mat4`). Yet 2026 vector hardware is fractured across two incompatible paradigms:
- **Fixed-width SIMD:** x86 SSE4.2 (128-bit), AVX2 (256-bit), AVX-512 & **Intel AVX10.2** (converged 128/256/512-bit across P-cores and E-cores), ARM **NEON** (128-bit), and WebAssembly `v128` (128-bit).
- **Vector-Length-Agnostic (VLA) SIMD:** ARM **SVE / SVE2** (128–2048-bit hardware-determined) and RISC-V **RVV 1.0** (variable `VLEN`, strip-mined via `vsetvl`).

Existing languages force an ugly choice:
- Rely on **compiler auto-vectorization** (fragile: adding one bounds check or pointer alias silently kills vectorization with zero compiler warning, dropping throughput 4–8x).
- Write **architecture-specific intrinsics** (`_mm256_fmadd_ps`, `vfmaq_f32`, `wasm_f32x4_add`) wrapped in `#ifdef` macros (4x maintenance burden, impossible to verify on all hosts, and notoriously error-prone for AI code generation).
- Ship lowest-common-denominator binaries (`x86-64-v1` SSE2), leaving 2–4x throughput unused on modern AVX2/AVX10.2 CPUs because manual CPUID runtime dispatch is tedious and error-prone.

#### Root Cause
Most languages lack first-class vector types with portable semantics and treat CPU feature detection/multiversioning as a manual runtime hack rather than a compiler-managed lowering primitive.

#### LngN Architecture Proposal
Adopt a **3-Layer Portable Vector Model** built into `CpuMIR`:

1. **Layer 1 — First-Class Game Math Types (`vec2<T>`, `vec3<T>`, `vec4<T>`, `mat4<T>`):**
   - Built into the language with clean swizzling, deterministic componentwise ops, and identical semantics on CPU and GPU. Lower directly to 128-bit SSE/NEON/WASM `v128` registers (with explicit padding rules for `vec3` vs `vec4` when stored in `layout(gpu)` buffers).
2. **Layer 2 — Portable Fixed-Width Packs (`simd<T, N>` where `N` ∈ `{2, 4, 8, 16}`):**
   - Explicit portable vector operations: elementwise arithmetic, `fma`, lane `shuffle` (compile-time index masks only — no slow dynamic indices on NEON/WASM), predicated `select(mask, a, b)`, saturating integer ops (critical for audio/pixel processing), and **deterministic tree-ordered horizontal reductions** (`reduce_add_ordered` vs opt-in `reduce_add_fast`).
   - Compiles cleanly to native hardware vectors (splitting `simd<f32, 8>` into 2×128-bit ops on NEON/WASM `v128`, 1×256-bit op on AVX2, or predicated 8-lane ops on SVE2/RVV 1.0) with **zero `#ifdef`s**.
   - On the C11 backend, lowers to Clang/GCC `__attribute__((vector_size(N)))` or clean scalarized unrolled loops with `#pragma` hints on MSVC.
3. **Layer 3 — Structured VLA Loops (`simd_for`) & First-Class Runtime Dispatch (`@dispatch`):**
   - For bulk SoA data processing (particles, ECS physics arrays), provide a structured data-parallel loop construct (`simd_for i in 0..len`) that guarantees no cross-iteration loop-carried dependencies, allowing LLVM to lower directly to **SVE2/RVV VLA strip-mining** or **AVX2/AVX-512/AVX10.2** wide vectors — and emit a **hard compiler diagnostic** if a `simd_for` body cannot be vectorized!
   - Built-in `@dispatch(auto)` or `@dispatch(x86_avx2, x86_avx10, arm_sve2, fallback)` function annotation generates multi-versioned target clones plus an automatic once-initialized CPU feature dispatch table (using `CPUID`/`XGETBV` on x86, `getauxval`/`sysctl` on ARM64/RISC-V).

#### Trade-Offs
- **Peak hand-tuned micro-optimization gap:** Portable `simd<T, N>` cannot expose every exotic ISA-specific instruction (e.g., x86 `vpternlogd` or ARM `vqtbl4q_u8` 64-byte table lookup) without an escape hatch. **Mitigation:** Allow an isolated `std.arch.<isa>` unsafe intrinsic module strictly gated behind `@dispatch` target blocks so 98% of code stays portable while 2% extreme-hot codecs can tune per-ISA.
- **Binary size bloat from `@dispatch`:** Cloning hot functions for 3–4 x86 microarch tiers increases code size. **Mitigation:** Make `@dispatch` explicit per kernel function (never global), keeping binary growth negligible (<1–3%).
- **Strict reduction ordering cost:** Deterministic left-to-right or balanced-tree horizontal float reduction (`reduce_add_ordered`) prevents arbitrary accumulator reordering, costing ~5–15% on reduction-bound loops compared to `@fp(fast)` reductions.

---

### 4.4 Cross-Platform GPU Compute & Graphics Shader Fragmentation

#### The Gap
Game engines in 2026 must target **five incompatible GPU shader ecosystems**:
- **Vulkan** (Windows, Linux, Android, Steam Deck) -> **SPIR-V**
- **Direct3D 12** (Windows, Xbox) -> **DXIL** (Shader Model 6.x–6.10, signed bitcode via DXC)
- **Apple Metal** (macOS, iOS, visionOS) -> **MSL** -> Apple **AIR** (v2.8+ IR)
- **WebGPU** (Chrome, Firefox, Edge, Safari 26+) -> **WGSL**
- **Compute / AI / Consoles** -> NVIDIA **PTX**, Sony **PSSL/AGC**, Nintendo **NVN**

Developers currently pay a brutal "Two-World Tax":
1. Writing game logic in C++/Rust/C# and shaders in HLSL/GLSL/WGSL duplicates math types, constants, and struct definitions.
2. **Struct layout drift** (`std140` 16-byte `vec3` alignment vs C++ 12-byte `struct Vec3`) silently corrupts GPU buffers with zero compile-time error.
3. Transpiler chains (HLSL -> DXC -> SPIR-V -> SPIRV-Cross -> MSL/GLSL) suffer brittle bugs, lost debug names, and broken uniform-buffer reflection.
4. Attempting to compile an *unrestricted* CPU language directly to GPUs (e.g., early `rust-gpu` or arbitrary C++ via LLVM SPIR-V) runs straight into fundamental hardware walls: GPUs lack call stacks for recursion, reject irreducible control flow, crash or miscompile on non-uniform workgroup barriers (`workgroupBarrier()` inside a divergent `if`), and require explicit memory address spaces.

#### Root Cause
GPU architectures are **SIMT (Single Instruction, Multiple Threads)** machines with explicit address spaces, structured control-flow reconvergence, and static descriptor binding models — not symmetric multicore CPUs. Treating GPU kernels as either "an external text string" (HLSL/GLSL) or "arbitrary CPU code magically offloaded" fails on opposite sides of the same hardware boundary.

#### LngN Architecture Proposal
Unify CPU and GPU authoring **at the type and MIR level**, while statically enforcing GPU hardware rules at compile time:

1. **Shared `layout(gpu)` Data Types:** Any struct marked `layout(gpu)` uses one deterministic, compiler-verified memory layout (matching Vulkan `std430` / WGSL storage / Metal / DX12 structured-buffer rules with explicit stride and padding checks — forbidding silent `vec3` packing traps by requiring explicit padding fields or `vec4`). Both CPU and GPU code import the exact same struct definition; **host/device layout drift becomes a compile-time impossibility**.
2. **Verified `GpuMIR` Kernel Subset (`@gpu(compute|vertex|fragment)`):**
   - Functions annotated `@gpu(...)` are checked by a dedicated, small static verifier (~1–2 kLOC) that enforces GPU hardware invariants with crystal-clear AI/human-readable diagnostics:
     - No recursion, no dynamic heap allocation, no function pointers (unless resolved at compile time),
     - Explicit address-space qualifiers (`uniform`, `storage`, `workgroup`, `private`),
     - **Static uniformity analysis** (borrowed from WGSL / Bento): workgroup barriers and implicit-derivative texture samples (`sample()`) must occur in statically uniform control flow,
     - Structured CFG only (natural loops and `if`/`switch` trees — trivially valid in WGSL, SPIR-V, MSL, and DXIL).
   - Bonus for AI & human debugging: Any `@gpu` kernel can also be compiled by `CpuMIR` into a **CPU software-emulation test harness** (running workgroups sequentially on CPU with bounds checks and `println`/assertions) so Gemini can unit-test GPU compute math without even needing a GPU driver!
3. **Staged GPU Codegen Pipeline:**
   - **Stage 0 (Immediate Portability, Zero C++ Deps):** Lower `GpuMIR` -> **WGSL** (clean, 1:1 structured syntax) and feed into **Naga** (embedded Rust crate or Go `gogpu/naga` / CLI) to emit validated **SPIR-V**, **MSL**, **HLSL**, **GLSL**, and **WGSL** + JSON reflection metadata for automatic CPU pipeline binding generation.
   - **Stage 2 (AAA & Compute Expansion):** Add direct **SPIR-V binary emission** (for zero-loss Vulkan extensions like mesh shaders, ray queries, `VK_KHR_shader_abort`) and a **Slang / DXC / PTX bridge** (emitting clean Slang IR/source for Direct3D 12 SM 6.10 cooperative vectors, ray tracing, NVIDIA CUDA PTX, and console shader toolchains).

#### Trade-Offs
- **Two-subset cognitive model:** Developers (and Gemini) must respect `@gpu` restrictions inside kernel functions (no arbitrary pointers, no dynamic allocations, uniformity rules). **Mitigation:** Clear, local compiler errors with exact suggested fixes — far simpler than debugging silent GPU driver hangs or learning a separate shading language.
- **Stage-0 AAA feature ceiling:** Going through WGSL/Naga in Stage 0 limits Stage-0 shaders to the WebGPU-compatible portable subset (compute, vertex, fragment, subgroups, storage buffers) — excluding hardware ray tracing, mesh shaders, and CUDA PTX until Stage 2's direct SPIR-V/Slang bridge lands.
- **Driver-compiler opaque stage:** Even with valid SPIR-V/DXIL/MSL, vendor GPU drivers (NVIDIA, AMD, Intel, Qualcomm Adreno, ARM Mali, Apple AGX) perform the final ISA compilation and still have driver quirks. LngN mitigates this by emitting canonical, validated IR (checked by Naga/`spirv-val`) rather than clever obfuscated constructs.

---

### 4.5 Undefined Behavior, Hardware ISA Divergences & ABI Traps

#### The Gap
Programs written in C/C++ (and FFI boundaries in Rust/Zig) silently produce different results or crash when moved between `x86_64`, `ARM64`, `RISC-V`, and `WebAssembly` because hardware ISAs disagree on edge cases that languages leave undefined or implementation-defined:

| Operation | `x86_64` Hardware Behavior | `ARM64` (`AArch64`) Hardware Behavior | `RISC-V` (`riscv64`) Hardware Behavior | `WebAssembly` Spec Behavior | C/C++ Standard |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Signed Int Div by `0`** | Hardware trap (`#DE` / `SIGFPE`) | **Returns `0` silently** (`sdiv` never traps!) | **Returns `-1` silently** (`div` never traps!) | Traps (`unreachable`) | **Undefined Behavior** |
| **`INT_MIN / -1`** | Hardware trap (`#DE` / `SIGFPE`) | **Returns `INT_MIN` silently** | **Returns `INT_MIN` silently** | Traps | **Undefined Behavior** |
| **Shift by `>= bitwidth`** | Masks count mod **32** (for 8/16/32-bit!) or **64** (so `u8(1) << 8 == 0`, not `1`) | Register shifts (`lslv`) mask mod **32/64** (8/16-bit promoted to 32-bit); ARM32 saturates to 0 | Masks count mod **32/64** (`sllw`/`sll`) | Masks count mod **32/64** (`i32`/`i64`) | **Undefined Behavior** |
| **Float -> Int Overflow / NaN** | Returns `0x80000000` (`INT_MIN` indefinite) | **Saturates** (`fcvtzs` clamps to `INT_MIN`/`INT_MAX`, NaN -> `0`) | **Saturates** (`fcvt.w.s` clamps, NaN -> `INT_MAX`!) | `trunc_sat` saturates (NaN -> `0`); `trunc` traps | **Undefined Behavior** |
| **Unaligned Multi-Byte Load** | Succeeds (small cache-line split penalty) | Succeeds for normal loads (unless `SCTLR.A=1`), **traps on exclusives/atomics** | May trap to slow M-mode firmware emulation on low-end cores | Succeeds (explicit alignment hint) | **Undefined Behavior** |
| **Memory Ordering (Plain vs Atomic)** | **TSO**: loads/stores rarely reorder (only Store-Load) | **Weak**: Load-Load, Store-Store, Load-Store freely reorder | **RVWMO (Weak)**: aggressive reordering | Sequentially consistent atomics | Data race = **UB** |
| **Size of `long`** | 64-bit (Linux/macOS), **32-bit (Windows)** | 64-bit (Linux/macOS), **32-bit (Win-ARM64)** | 64-bit | 32-bit (`wasm32`) | Implementation-defined |

#### Root Cause
C/C++ inherited 1970s hardware-dependent types and turned hardware edge cases into "undefined behavior" as an optimization license. Modern optimizing compilers (LLVM/GCC) aggressively exploit UB to delete null checks, delete overflow checks, and invent time-travel miscompilations — creating catastrophic traps for both AI code generation (which frequently emits edge-case C patterns) and cross-ISA portability.

#### LngN Architecture Proposal
Eliminate **all** hardware-dependent undefined behavior from safe and core LngN semantics:

1. **Exact Fixed-Width Primitive Types Only:**
   - Integers: `i8`, `i16`, `i32`, `i64`, `u8`, `u16`, `u32`, `u64`. Floats: `f16` (storage/compute), `f32`, `f64`. Boolean: `bool` (guaranteed 1 byte, bit values `0` or `1` only).
   - Platform pointer-width integers `usize`/`isize` exist **strictly** for memory indexing and pointer arithmetic; they cannot be implicitly coerced to/from `u32`/`u64` and are **forbidden** inside `layout(packed)` or `layout(gpu)` structs.
   - No C `int`, `long`, `short`, or ambiguous signedness `char`.
2. **Total, Deterministic Edge-Case Semantics (Zero UB):**
   - **Integer Overflow:** Never UB. Explicit operator families make intent obvious to both Gemini and human reviewers:
     - Standard `+`, `-`, `*`: **Checked trap in `dev` & `release-safe`**; configurable to two's-complement wrap in `release-fast` (or always trap unless elided by range analysis — never UB!).
     - Explicit wrapping `+%`, `-%`, `*%` (always defined two's-complement wrap on every hardware target).
     - Explicit saturating `+|`, `-|`, `*|` (clamps to min/max; lowers directly to NEON `sqadd`/`uqadd`, x86 `paddsw` in SIMD, or branchless `cmov` in scalar).
   - **Division & Remainder:** Always trap deterministically on `divisor == 0` or `INT_MIN / -1` across x86_64, ARM64, RISC-V, and WASM (compiler emits a 1-instruction `cbz` branch guard on ARM64/RISC-V unless divisor is proven non-zero at compile time, e.g., `NonZero<u32>` or constant).
   - **Bit Shifts:** Always mask shift counts modulo exact type bitwidth (`n & (bits - 1)` — zero overhead on `i32`/`u32`/`i64`/`u64`, 1-cycle `and` mask on `i8`/`u8`/`i16`/`u16`) OR provide checked `shl_checked` — zero divergence across x86/ARM/RISC-V/WASM.
   - **Float-to-Int Conversions:** Always **saturating** (`NaN -> 0`, out-of-range clamps to `MIN`/`MAX`, matching WebAssembly `trunc_sat` and ARM64 `fcvtzs`), with an explicit `try_cast` when trapping/erroring is desired.
3. **Explicit Memory Layout, Alignment & Endianness:**
   - Four explicit struct layout modes:
     - `layout(default)`: Compiler may reorder fields to minimize padding; deterministic within a compiler version; never exposed raw over FFI/wire.
     - `layout(c)`: Exact C ABI field ordering and target natural alignment for zero-overhead C FFI.
     - `layout(packed)`: Zero internal padding; compiler **automatically emits safe unaligned loads/stores** (never raw misaligned pointers that trigger `SIGBUS` on strict-alignment hardware or atomics).
     - `layout(gpu)`: Standardized `std430`/WGSL-compatible layout with compile-time alignment verification.
   - **Endian-Tagged Wire Types:** `le_u16`, `le_u32`, `le_u64`, `le_f32`, `be_u16`, `be_u32`, `be_u64`, `be_f32` — zero-cost pass-through on matching-endian CPUs, automatic `bswap`/`rev` instruction on opposite-endian CPUs. Eliminates manual `htonl`/`ntohl` bugs in networking and save-file loaders.
   - **Explicit Initialization & Zero Padding Leakage:** Variables must be definitely assigned before read; struct equality/hashing operates per-field rather than raw `memcmp` over indeterminate padding bytes.
4. **Explicit Atomic Memory Orderings:**
   - All shared-memory atomics require explicit ordering (`Relaxed`, `Acquire`, `Release`, `AcqRel`, `SeqCst`) — no implicit "volatile means atomic" myth. Provide a built-in `dev` mode weak-memory stress test / TSan integration so x86_64 developers catch missing fences before testing on ARM64 or RISC-V.

#### Trade-Offs
- **Guard overhead on weak/non-trapping ISAs:** Emitting explicit divide-by-zero and `INT_MIN / -1` checks on ARM64/RISC-V adds 1–2 instructions per dynamic integer division (negligible in practice because hardware `sdiv` takes 5–20 cycles and branch prediction hides the never-taken trap branch; zero cost for compile-time constants or `NonZero` types).
- **Checked arithmetic overhead:** Keeping integer overflow trapping enabled in `release-safe` costs ~2–5% CPU time on tight integer loops (physics broadphase, compression, codecs). Providing explicit `+%` wrapping ops and `release-fast` (defined wrap, still zero UB) eliminates this tax in audited hot loops without reintroducing C-style UB.
- **Explicitness verbosity:** Banning implicit `usize` <-> `u32` coercions and requiring explicit wrapping/endian types adds slight typing friction, but drastically reduces AI hallucination bugs and makes cross-platform code trivially auditable for humans.

---

### 4.6 Cross-Platform Floating-Point Non-Determinism (Multiplayer & Physics)

#### The Gap
Competitive multiplayer games (fighting games using rollback netcode, RTS lockstep simulations, racing/physics replays, deterministic procedural world generation) require **bit-for-bit identical floating-point results** across Intel x86_64, AMD x86_64, Apple Silicon ARM64, Android ARM64, consoles, and WebAssembly. In C++, Rust, C#, and Go, achieving cross-platform float determinism is notoriously broken because **five separate hardware/toolchain layers silently break IEEE-754 identity**:

1. **Implicit FMA Contraction:** Compilers on ARM64 (`fmadd`) or x86 AVX2+FMA (`vfmadd213ss`) silently contract `a * b + c` into a single-rounding Fused Multiply-Add (`fma(a, b, c)`), whereas x86 SSE2 or WebAssembly MVP performs two roundings (`round(round(a * b) + c)`). One 1-ULP difference diverges a physics simulation within seconds.
2. **Algebraic Reassociation & Fast-Math Leakage:** Flags like `-ffast-math` (or MSVC `/fp:fast`) allow `(a + b) + c -> a + (b + c)`, reciprocal approximations (`rcpss` / `vrecpeq_f32` accurate to only 12 bits!), and unsafe NaN/infinity assumptions. Worse, in C/C++, `-ffast-math` is a **translation-unit or link-time flag** (`crtfastmath.o` in GCC/Clang even silently mutates the process-wide MXCSR register to enable FTZ/DAZ globally whenever *any* linked shared library was built with `-ffast-math`!).
3. **NaN Payload & `min`/`max` ISA Divergence:** IEEE-754 does not prescribe a single NaN payload bit pattern when combining two NaNs. Meanwhile, x86 `minss`/`maxss` returns the second operand when either input is NaN (and behaves asymmetrically on `-0.0` vs `+0.0`), ARM64 `fminnm` returns the non-NaN operand, and WASM `f32.min` propagates NaN!
4. **Subnormal (Denormal) & Rounding-Mode Register State:** Audio plugins, third-party C++ DLLs, or GPU drivers occasionally toggle Flush-To-Zero (FTZ) or Denormals-Are-Zero (DAZ) in `MXCSR`/`FPCR`, silently altering physics math on one OS while leaving another untouched.
5. **System `libm` Transcendental Drift:** `sin()`, `cos()`, `tan()`, `exp()`, `log()`, `pow()`, and `atan2()` are **not required by C/POSIX to be correctly rounded**. GNU `glibc`, Apple `libSystem`, Microsoft UCRT, `musl`, Android Bionic, and browser JS math routinely differ by **1–4 ULP** for identical inputs — guaranteeing lockstep desync across Windows, macOS, Linux, and WebAssembly!

#### Root Cause
Languages defer floating-point semantics to global compiler flags (`-ffast-math`, `-ffp-contract`) and delegate transcendental math to whatever OS-supplied `libm` happens to sit on the target machine.

#### LngN Architecture Proposal
Make floating-point determinism a **lexical, first-class language contract** rather than a fragile build flag:

1. **Two Explicit Lexical Modes (`@fp(strict)` Default vs `@fp(fast)` Opt-In):**
   - **`@fp(strict)` (Default for all gameplay/simulation code):**
     - Strict IEEE-754 binary32/binary64 round-to-nearest-even (`FE_TONEAREST`) with subnormals preserved.
     - **Forbids** implicit FMA contraction (`a * b + c` ALWAYS performs separate multiply + round + add). When hardware single-rounding FMA is desired deterministically, users call explicit `fma(a, b, c)` (lowered to hardware FMA on AVX2/ARM64/RISC-V/GPU, or deterministic software IEEE-754 `fma` fallback on SSE2/WASM MVP).
     - **Forbids** algebraic reassociation, reciprocal approximations, and linking `crtfastmath`-style global MXCSR mutators.
     - **Canonical `min`/`max` & NaN Rules:** Explicit `min_num`/`max_num` (IEEE-754-2019 `minimumNumber`/`maximumNumber` semantics) and `min_nan`/`max_nan` (NaN-propagating) lowered consistently across x86, ARM64, RISC-V, and WASM; canonical quiet NaN (`0x7FC0_0000` / `0x7FF8_0000_0000_0000`) enforced at explicit bitcast/serialization boundaries.
   - **`@fp(fast)` (Lexical opt-in per function, block, or rendering module):**
     - Explicitly permits FMA contraction, reassociation, reciprocal estimates, and fast approximate transcendentals for rendering, lighting, particle physics, and audio DSP where visual/perceptual quality matters more than bit-identity.
     - **Crucially:** `@fp(fast)` is strictly **scoped** to the annotated block/function and is **forbidden from mutating global CPU FP control registers (MXCSR/FPCR)** — guaranteeing zero silent contamination of neighboring `@fp(strict)` simulation modules.
2. **Built-In Correctly-Rounded Transcendental Math Library (`std.math`):**
   - **Never delegate `@fp(strict)` transcendentals to OS `libm`.**
   - Ship a pure-LngN (or vendored C11/LLVM-libc derived) **correctly rounded (≤ 0.5 ULP)** implementation of `sin`, `cos`, `tan`, `asin`, `acos`, `atan2`, `exp`, `log`, `pow`, `cbrt` built on the **CORE-MATH / LLVM-libc** algorithms — which as of **2026** (culminating in ARITH 2026 worst-case bounds and MSVC's Sept 2026 adoption of LLVM-libc math) have exhaustively proven worst-case rounding bounds for all standard **univariate** `f32`/`f64` elementary functions at production speed, while **bivariate** `f64` functions (`pow`, `atan2`, `hypot`) achieve identical bit-exact correct rounding via multi-precision Ziv/exact fallback paths!
   - Because correctly rounded functions have a **mathematically unique bit-for-bit output**, every CPU architecture, OS, console, and WebAssembly target returns the *exact* same bits automatically!
   - Provide `std.math.fast` (for `@fp(fast)` scopes and GPU shaders) using fast polynomial/hardware approximations when 1–3 ULP error is acceptable.
3. **FFI Control-Register Guard:** Provide an opt-in `@fp_guard` wrapper around untrusted third-party C/C++ FFI calls that verifies/restores default IEEE-754 rounding & subnormal mode on return (costing ~2–5 ns only at coarse FFI boundaries).

#### Trade-Offs
- **Throughput gap in `@fp(strict)`:** Disabling reassociation and implicit FMA contraction costs **~10–35% throughput** on dense linear algebra and auto-vectorized float loops compared to `@fp(fast)`. Making `@fp(fast)` an effortless lexical annotation on rendering/VFX/audio modules captures full speed where determinism isn't needed, while keeping simulation/netcode 100% deterministic by default.
- **Binary size of built-in math library:** Embedding correctly-rounded `f32` + `f64` lookup tables adds ~30–80 KB to stripped binaries (unused functions are dead-code-eliminated by LTO/linker; trivial on desktop/console and minor on WASM).
- **Transcendental worst-case latency:** Correctly rounded univariate `f64` routines use a fast path comparable to `glibc`/`musl` on >99.9% of inputs, with a bounded slower fallback (~10–20x slower) on rare hard-to-round inputs; **bivariate `f64` functions (`pow`, `atan2`)** lack closed worst-case bounds and can occasionally hit deeper multi-precision Ziv/exact slow paths. For ultra-hot non-deterministic inner loops (e.g., millions of particles/sec), developers explicitly opt into `std.math.fast` or `@fp(fast)`.
- **WASM Relaxed SIMD incompatibility:** WebAssembly 3.0's Relaxed SIMD proposal explicitly permits hardware-dependent FMA and NaN behavior; therefore, LngN **must forbid Relaxed SIMD instructions inside `@fp(strict)`** and only emit them inside `@fp(fast)` WASM blocks when explicitly enabled by the target profile.

---

### 4.7 WebAssembly & Console-Specific Runtime Constraints

#### The Gap
Two of the most strategically important gaming targets — **Web browsers (WebAssembly + WebGPU)** and **Game Consoles (PS5 / Xbox Series / Switch-class)** — share a brutal hostility toward traditional managed runtimes and POSIX assumptions, while imposing conflicting operational quirks:
- **Consoles** forbid JIT compilation (`W^X`), enforce fixed unified memory ceilings with zero swap, mandate C/C++ NDA SDK integration, and require certification compliance (deterministic suspend/resume, memory leak limits, strict file I/O quotas).
- **WebAssembly** enforces sandboxed linear memory, has no direct OS filesystem/sockets, cannot block the browser main thread, suffers a measurable performance penalty if **Memory64** is turned on blindly (losing 32-bit virtual-memory guard-page bounds-check elision), and requires **`Cross-Origin-Opener-Policy` (COOP) + `Cross-Origin-Embedder-Policy` (COEP)** HTTP headers for `SharedArrayBuffer` multithreading — headers that many web game portals, embedded iframes, and static hosts cannot set!

#### Root Cause
Languages that bake a heavyweight OS-thread scheduler, tracing garbage collector, JIT engine, or blocking POSIX `main()` event loop into their core runtime break whenever deployed to a browser sandbox or a locked-down console hypervisor.

#### LngN Architecture Proposal
1. **Strictly AOT-First, Zero-GC, Zero-JIT Core Runtime:**
   - LngN produces self-contained AOT machine code / WASM / C11 with **zero mandatory runtime garbage collector** and **zero JIT dependency** (memory safety is handled statically/deterministically at compile time — aligned with `04-prior-art-and-benchmarks.md`).
   - Core runtime footprint is **< 32 KB** (minimal panic handler, allocator interface, deterministic math helpers), keeping bare WASM game shells under ~100 KB gzipped and giving consoles 100% deterministic memory budgets.
2. **Pluggable Explicit Allocators & OS/IO Capability Layer:**
   - Following Zig 0.16's explicit `std.Io` / allocator-as-interface model, all heap allocation, filesystem access, threading, and clock queries flow through explicit interface handles rather than hidden POSIX globals.
   - Enables trivial swapping of fixed-size console memory arenas, browser IndexedDB/Fetch async backends, and deterministic replay virtual clocks without `#ifdef` forks.
3. **First-Class Browser Ergonomics (Frame-Callback Entry & Threading Degradation):**
   - Provide a portable game-loop entry signature (`init` / `tick(dt)` / `render` / `shutdown`) that lowers natively to a blocking loop on Desktop/Consoles and cleanly to `requestAnimationFrame` on WebAssembly (never requiring Emscripten Asyncify stack-unwinding bloat!).
   - **Dual WASM Threading Profile:** Default `wasm32-webgpu` builds compile job-system calls to a **zero-COOP/COEP single-threaded cooperative fallback** so games run immediately on any static host or iframe; `--wasm-threads` opts into `SharedArrayBuffer` Web Worker pools when the host controls COOP/COEP headers.
   - **32-bit Default WASM Addressing:** Default to `wasm32` (4 GiB linear memory, full browser guard-page bounds-check elision) with opt-in `wasm64` only for large-dataset apps exceeding 4 GiB.

#### Trade-Offs
- **No built-in runtime JIT / `eval`:** Games wanting user-created runtime mods on Desktop/Consoles must use an embedded bytecode/WASM sandbox interpreter (e.g., LngN compiling mods to WASM or a tiny portable bytecode VM) rather than native runtime JIT. This is actually an advantage on iOS/consoles where native JIT is illegal anyway.
- **Single-threaded WASM performance ceiling:** Without COOP/COEP `SharedArrayBuffer`, heavy parallel job systems degrade to single-threaded execution on web — mitigated by offloading heavy compute (particles, culling, skinning) to **WebGPU compute shaders** via LngN's `GpuMIR`, which run massively parallel on the GPU without needing COOP/COEP!
- **Explicit IO/Allocator plumbing:** Passing allocator/IO context explicitly adds signature surface area compared to ambient globals. Wave 2 can evaluate Odin-style implicit scoped `context` pointers (`04-prior-art-and-benchmarks.md`) to keep ergonomics clean while retaining 100% console/WASM pluggability.

---

## 5. Recommended Multi-Tier Compiler Architecture & Staged Roadmap

### 5.1 Unified Compiler Pipeline

```mermaid
flowchart TD
    SRC["LngN Source (.lngn) — Fixed-width types, explicit layouts, @fp(strict|fast), @gpu, @dispatch"]
    FE["Frontend: Lexer -> Parser -> Type/Ownership Checker -> Shared Data Layout Engine"]
    CPUMIR["CpuMIR (Typed SSA IR: zero-UB ops, SIMD, @fp modes, debug metadata)"]
    GPUMIR["GpuMIR (Verified GPU Subset: structured CFG, uniformity, address spaces, layout(gpu))"]

    SRC --> FE
    FE --> CPUMIR
    FE --> GPUMIR

    CPUMIR --> B_C11["Stage 0: Strict C11 Emitter — Universal + NDA Consoles (PS5 / Xbox / Switch)"]
    CPUMIR --> B_DEV["Stage 1: Fast Dev Backend — Cranelift Native (x86_64/ARM64/RISC-V) or Split-Clang -O0+PCH"]
    CPUMIR --> B_LLVM["Stage 1: LLVM 22+ Backend — Peak Release -O3, ThinLTO, AVX10/SVE2/RVV, PDB/DWARF"]
    CPUMIR --> B_WASM["Stage 1: Direct WASM 2.0/3.0 Emitter — Sub-100ms Web Builds, v128 SIMD, Zero Emscripten"]

    GPUMIR --> G_WGSL["Stage 0: WGSL Emitter + Naga — Zero-C++ to WGSL, SPIR-V, MSL, HLSL, GLSL"]
    GPUMIR --> G_CPU["Stage 0: CpuMIR Lowering — CPU GPU-Kernel Unit Test Emulator"]
    GPUMIR --> G_AAA["Stage 2: Direct SPIR-V + Slang/DXC/PTX Bridge — SM 6.10, RT, Mesh Shaders, CUDA PTX, Consoles"]

    B_C11 --> OUT_CON["Console Static Libs / Exotic Targets"]
    B_DEV --> OUT_DEV["Sub-Second Dev Binaries & Hot-Reload Dylibs"]
    B_LLVM --> OUT_REL["Shipping Desktop / Mobile Native Binaries"]
    B_WASM --> OUT_WEB["Compact .wasm + WebGPU Bundles"]
    G_WGSL --> OUT_SHD["Validated Cross-API Shaders + Binding Reflection"]
    G_CPU --> OUT_TEST["CPU Shader Unit Tests (No GPU Driver Required)"]
    G_AAA --> OUT_AAA["AAA Vulkan / D3D12 / Metal / CUDA / Console Shaders"]
```

### 5.2 Staged Implementation Roadmap (Tailored for 1 Human + AI Team)

| Stage & Timeline | Deliverables | Engineering Effort | Immediate Value Unlocked | Key Risk & Mitigation |
| :--- | :--- | :--- | :--- | :--- |
| **Stage 0: Bootstrap & Universal Reach** *(Months 1–4)* | • Frontend + Shared Layout Engine + `CpuMIR` & `GpuMIR` verifier<br>• **Strict C11 Backend** (w/ `#line` debug info, UB-free codegen, parallel split-unit **Clang `-O0` + PCH** primary dev driver, Clang/MSVC `-O3` release driver, optional scalarized `tcc` Linux/Win64-x64 bootstrap mode)<br>• **WGSL Emitter + Naga** shader pipeline + CPU kernel test harness<br>• Built-in CORE-MATH `f32`/`f64` `@fp(strict)` math module<br>• Differential MIR test suite | ~3–4 person-months (accelerated by Gemini) | **Compiles on Day 1** to x86_64, ARM64, RISC-V, WASM (via Clang/Emscripten), Android/iOS, **all NDA consoles**, and WebGPU/Vulkan/Metal/DX12 — with 100% human/AI-auditable generated C11 & WGSL! | *Risk:* C11 dev builds slower than native JIT/Cranelift; GCC ignores `#pragma STDC FP_CONTRACT` and MSVC rejects `-fwrapv`/`-fno-strict-aliasing`.<br>*Mitigation:* Parallel split-unit Clang `-O0` + PCH; emit UB-free unsigned wrap casts + `memcpy` bitcasts + compiler-guarded pragmas (`#pragma fp_contract(off)` on MSVC, `STDC FP_CONTRACT OFF` on Clang) AND pin mandatory flags in `compile_commands.json` (`-ffp-contract=off -fno-strict-aliasing` on GCC/Clang, `/fp:precise` on MSVC). |
| **Stage 1: Sub-Second Dev, Peak Release & Native Web** *(Months 5–12)* | • **Fast Dev Backend:** **Cranelift** (if host is Rust; else parallel split-unit Clang `-O0` + PCH) for <500 ms native incremental builds + hot-reload dylibs<br>• **Direct LLVM 22+ Backend** from `CpuMIR` (`-O3`, ThinLTO, PGO, `@dispatch` multiversioning, AVX2/AVX10.2/NEON/SVE2/RVV, DWARF/PDB)<br>• **Direct WASM 2.0/3.0 Emitter** (~3–5 kLOC, zero Emscripten)<br>• Hermetic cross-compilation bundle (musl/glibc stubs, MinGW `.def`, Darwin `.tbd`, LLD)<br>• Continuous **Differential MIR Fuzzer** across all 4 CPU backends | ~6–9 person-months | True **sub-second dev iteration**, **100% C++-parity release speed**, **<100 KB native WASM builds**, and **one-command cross-compilation** from any OS without Docker. | *Risk:* Backend divergence between Cranelift, C11, LLVM, and WASM.<br>*Mitigation:* Automated differential fuzzing (AST/MIR smith) gating every PR; freeze `CpuMIR` semantics strictly before adding backends. |
| **Stage 2: AAA GPU & Ecosystem Maturity** *(Year 2+)* | • **Direct SPIR-V Binary Emitter** from `GpuMIR` (mesh shaders, ray queries, bindless, `VK_KHR_shader_abort`)<br>• **Slang / DXC / PTX Bridge** (DirectX SM 6.10 cooperative vectors, hardware ray tracing, CUDA PTX, console shaders)<br>• Incremental function-level compilation cache & watch mode<br>• Optional self-hosting of LngN frontend in LngN (retaining proven LLVM/Cranelift/C11/Naga backends!) | ~8–12 person-months | Full **AAA graphics & GPU compute parity** alongside indie/web portability, without ever taking on Zig's 50+ person-month native ISA backend maintenance tax. | *Risk:* Slang/DXC C++ toolchain bloat.<br>*Mitigation:* Keep Stage-0 WGSL/Naga as the zero-dependency built-in default; install Slang/DXC on-demand via `lngn toolchain add gpu-aaa`. |

### 5.3 Host Language Coupling Note (Interface to `04-prior-art-and-benchmarks.md`)
- **If Wave 2 selects Rust as the Stage-0 compiler host:** LngN gets native, zero-FFI in-process access to **Cranelift** (`cranelift-codegen`/`cranelift-object`), **Naga** (`naga`), **LLVM** (`inkwell`/`llvm-sys`), and WASM encoding (`wasm-encoder`) inside one statically linked binary — making Stage 1 dramatically cheaper.
- **If Wave 2 selects Go or Zig as the Stage-0 compiler host:** Stage 0 (Strict C11 + WGSL + pure-Go `gogpu/naga` or Naga CLI) and Direct WASM remain equally clean and fast to build, while Stage 1's fast dev tier must either bridge to Cranelift via a static C-ABI crate or lean on parallel split-unit Clang `-O0` + PCH (with optional scalarized `tcc` on Linux/Win64-x64) plus the LLVM C API (`LLVM-C`) for release builds.

---

## 6. Top 8 Non-Negotiable Compiler & Hardware Requirements for LngN

Wave 2 (Language Design Specification) **must** treat these 8 invariants as hard architectural constraints:

1. **Single Frozen, Strictly Typed SSA `MIR` (`CpuMIR` + `GpuMIR`):**  
   *Requirement:* All frontend type checking, ownership verification, macro/comptime expansion, and struct layout calculation MUST resolve completely before emitting `MIR`, with zero backend-specific leakage in the AST or type checker.  
   *Acceptance Criterion:* Any valid `CpuMIR` program compiles through C11, Cranelift, LLVM, and Direct WASM with bit-identical execution results verified by automated differential fuzzing.  
   *Known Cost:* Requires disciplined IR versioning and forbids backend-specific compiler magic leaking into language syntax.

2. **Permanent Strict-C11 Universal & NDA-Console Backend:**  
   *Requirement:* LngN MUST maintain a first-class, UB-free C11 emission backend (`--emit-bundle`) capable of exporting self-contained `.c`/`.h` static library bundles with clean C ABI headers and zero runtime dependencies.  
   *Acceptance Criterion:* A real 3D game core compiles cleanly with zero warnings under Clang, GCC, and MSVC (simulating Sony Prospero, Nintendo LLVM, and Xbox GDK toolchains) without needing any LngN-specific compiler patches.  
   *Known Cost:* Core runtime cannot rely on non-C11 CPU features (like guaranteed `musttail` or custom stackless calling conventions) without a portable C11 lowering path.

3. **Zero Hardware-Dependent Undefined Behavior:**  
   *Requirement:* Signed integer overflow, division by zero, `INT_MIN / -1`, overshifts (`>= bitwidth`), out-of-range/NaN float-to-int casts, unaligned packed reads, and uninitialized reads MUST have total, hardware-independent semantics across `x86_64`, `ARM64`, `RISC-V`, and `WASM`.  
   *Acceptance Criterion:* A cross-ISA edge-case conformance suite (testing `sdiv` by 0 on ARM64, `div` by 0 on RISC-V, `INT_MIN / -1`, shift-by-64, NaN-to-int, and unaligned `layout(packed)` loads) produces identical traps or values on all 4 architectures.  
   *Known Cost:* 1–2 extra guard instructions per dynamic integer division on ARM64/RISC-V and ~2–5% overhead in `release-safe` checked integer loops (avoidable via explicit `+%` wrapping ops).

4. **Lexical `@fp(strict)` Default + Built-In Correctly-Rounded Math (`CORE-MATH` / `LLVM-libc`):**  
   *Requirement:* Floating-point determinism MUST be controlled lexically in source code (`@fp(strict)` default; `@fp(fast)` scoped opt-in without mutating global MXCSR/FPCR). `@fp(strict)` MUST forbid implicit FMA contraction, reassociation, and OS `libm` calls — using a built-in correctly-rounded (≤ 0.5 ULP) transcendental library instead.  
   *Acceptance Criterion:* A 10,000-tick 3D rigid-body physics + trigonometry benchmark produces identical SHA-256 state hashes across Windows x64, macOS ARM64, Linux RISC-V, and browser WebAssembly.  
   *Known Cost:* ~10–35% throughput reduction in `@fp(strict)` vs `@fp(fast)` vector math (solved by annotating rendering/VFX modules `@fp(fast)`) and ~30–80 KB math table size before dead-code stripping.

5. **Fixed-Width Types + Explicit Layout & Endianness (`layout(c|packed|gpu)` & `le_*`/`be_*`):**  
   *Requirement:* Ban platform-sized integer primitives (`int`, `long`). Require explicit `layout(c)`, `layout(packed)`, and `layout(gpu)` annotations on FFI, wire, and shader structs, forbid `usize`/`isize` in portable layouts, and provide zero-cost endian-tagged types (`le_u32`, `be_u16`, etc.).  
   *Acceptance Criterion:* Identical struct `sizeof`, `alignof`, and field byte offsets across 32-bit WASM, 64-bit Windows LLP64, 64-bit Linux/macOS LP64, and GPU shaders (SPIR-V/WGSL/MSL/HLSL).  
   *Known Cost:* Minor explicit cast verbosity between `usize` indices and fixed-width `u32`/`u64` fields.

6. **3-Layer Portable SIMD (`vecN`, `simd<T, N>`, `simd_for`) + First-Class `@dispatch`:**  
   *Requirement:* Provide portable fixed-width vectors, VLA-friendly structured `simd_for` loops (with mandatory compiler diagnostics if vectorization fails), and compiler-generated runtime CPU feature multiversioning (`@dispatch`) without manual `#ifdef` intrinsics.  
   *Acceptance Criterion:* One single-source particle/skinning kernel compiles without `#ifdef`s to native AVX2/AVX10.2 (with SSE4.2 fallback in the same binary), ARM64 NEON/SVE2, RISC-V RVV 1.0, and WASM `v128` SIMD.  
   *Known Cost:* ~1–3% binary size growth for multi-versioned kernels; narrow escape hatch (`std.arch`) still needed for extreme micro-tuned ISA intrinsics.

7. **Shared-Type `GpuMIR` with Static Uniformity Verification & Zero-C++ Stage-0 Lowering:**  
   *Requirement:* GPU compute and graphics kernels MUST be written in the same `.lngn` source files using shared `layout(gpu)` structs, statically verified for GPU invariants (no recursion, explicit address spaces, barrier uniformity), unit-testable on CPU, and lowered via WGSL/Naga (Stage 0) with an upgrade path to direct SPIR-V + Slang/DXC/PTX (Stage 2).  
   *Acceptance Criterion:* A single `.lngn` compute shader + host dispatch program compiles and renders identically on Vulkan (Linux/Windows/Android), Metal (macOS/iOS), Direct3D 12 (Windows), and WebGPU (Chrome/Firefox/Safari) with zero manual struct duplication or external shader-language files.  
   *Known Cost:* Enforced GPU subset restrictions inside `@gpu` functions; advanced RT/mesh/SM 6.10 features defer to Stage 2's SPIR-V/Slang bridge.

8. **AOT-Only, Zero-GC Core Runtime & Hermetic Single-Binary Cross-Compilation:**  
   *Requirement:* Zero mandatory GC, zero JIT dependency (100% iOS & console W^X compliant), pluggable allocator & OS/IO interfaces, single-threaded COOP/COEP-free WebAssembly fallback mode, and single-command cross-compilation (`lngn build --target=...`) using bundled minimal sysroot stubs + deterministic reproducible builds.  
   *Acceptance Criterion:* From a single Linux or macOS host with zero Docker containers or external SDK installs, `lngn build` produces working, bit-reproducible executables for Linux x64/ARM64, Windows x64, macOS ARM64, RISC-V, and a <150 KB gzipped WebAssembly + WebGPU bundle.  
   *Known Cost:* ~80–180 MB full toolchain SDK footprint (including bundled sysroot stubs & linker) and annual stub maintenance for OS/libc releases.
