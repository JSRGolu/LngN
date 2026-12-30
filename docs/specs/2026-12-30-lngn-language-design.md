# LngN Canonical Language Design Specification (Core v1)

**Document ID:** `2026-12-30-lngn-language-design.md`  
**Language:** LngN (`*.lngn`) — Core v1.0 Canonical Specification  
**License:** Apache-2.0  
**Date:** December 30, 2026  
**Status:** Locked Wave 2 Architecture & Specification (Ready for Audit & Stage-0 Implementation)  
**Companion Cold-Start Reference:** [`LNGN_SPEC.md`](./LNGN_SPEC.md) (strictly `<= 3,800` tokens)  
**Grounded Research Baselines:**
- [`01-gaming-industry-gaps.md`](../research/01-gaming-industry-gaps.md)
- [`02-hardware-compilation-gaps.md`](../research/02-hardware-compilation-gaps.md)
- [`03-ai-human-coauthoring-gaps.md`](../research/03-ai-human-coauthoring-gaps.md)
- [`04-prior-art-and-benchmarks.md`](../research/04-prior-art-and-benchmarks.md)

---

## 1. Vision, Goals, Non-Goals, Anti-Goals & Global Constraints

### 1.1 Vision
**LngN** is a compiled, statically typed systems and game-development programming language co-designed from first principles for **dual-author engineering**: **Gemini (AI co-author)** writing accurate, first-pass code from a compact formal specification, and a **human lead engineer** reading, auditing, profiling, and shipping real-time software across diverse hardware with zero hidden semantics.

LngN unifies three mutually reinforcing pillars:
1. **Effortless Multi-Hardware Compilation:** One clean source language compiling Ahead-of-Time (AOT) with identical semantics across `x86_64`, `ARM64`, `RISC-V`, `WebAssembly 2.0/3.0`, NDA AOT consoles (PS5, Xbox Series X|S, Switch-class), fixed/wide SIMD, and Vulkan/DX12/Metal/WebGPU shaders.
2. **Best-in-Class Game Industry Ergonomics & Frame-Time Predictability:** Zero tracing GC, zero hidden ARC, zero borrow-checker lifetime calculus (`'a`), native Data-Oriented Design (`soa`, `Pool[T]`/`Handle[T]`, `Arena`, `@snapshot`, `@deterministic`), playable 60 FPS debug sessions (`--profile=gamedev`), and schema-versioned stateful hot-reload (`hot module`).
3. **AI-Native Authoring & Effortless Human Auditability:** Strict LL(1) context-free grammar, one canonical syntax and formatter (`lngn fmt`), explicit call-site mutability (`mut`) and 4-bit capability effects (`/ pure|alloc|io|gpu|unsafe`), executable strictly-pure contracts (`requires`/`ensures`/`invariant`), sub-100 ms structured JSON diagnostics (`E09xx` negative-transfer rewrites), typed holes (`_?`), and a complete Core v1 reference card (`LNGN_SPEC.md`) fitting in `<= 3,800` tokens for Day-1 cold-start fluency.

### 1.2 Explicit, Measurable Global Constraints

Every compiler pass, standard library API, and future RFC MUST uphold these hard constraints:

| # | Constraint | Hard Measurable Target | Verification Method |
| :--- | :--- | :--- | :--- |
| **G1** | **Cold-Start Spec Budget** | Complete Core v1 reference [`LNGN_SPEC.md`](./LNGN_SPEC.md) strictly `<= 3,800` tokens (`<= 4,000` ceiling; `<= 13,300` chars) | Automated token/word/char counter CI gate |
| **G2** | **Grammar Locality** | 100% context-free **LL(1)** formal grammar (`0` undefined rules, `0` unreachable rules, `0` left-recursion, `0` LL(1) conflicts, `0` symbol-table feedback) | Automated FIRST/FOLLOW LL(1) table verifier |
| **G3** | **Zero Hidden Frame-Time Hitches** | `0` tracing GC pauses, `0` implicit ARC retain/release atomics, `0` hidden CoW deep copies; `/ pure` functions statically guaranteed `0` heap allocations | Static 4-bit effect checker + allocation-counting harness |
| **G4** | **Zero Hardware Undefined Behavior** | `0` UB across all 4 build profiles (`debug`, `gamedev`, `release_safe`, `release_fast`) for int overflow, div-by-0, `INT_MIN / -1`, overshifts, NaN float-to-int, unaligned packed loads, and uninitialized reads | Cross-ISA conformance suite on `x86_64`, `ARM64`, `RISC-V`, `WASM` |
| **G5** | **Cross-ISA Determinism** | Bit-identical SHA-256 simulation state hashes across Windows `x86_64`, macOS `ARM64`, Linux `RISC-V`, and browser `WASM` under default `@fp(strict)` + `@deterministic` | 10,000-tick rigid-body + trig differential CI suite |
| **G6** | **Sub-100 ms AI Check Latency** | Incremental `lngn check --json` completes in `< 100 ms` on typical single-module edits (`< 50 KLOC` workspace) | Benchmark gate in CI |
| **G7** | **Sub-250 ms Stateful Hot-Reload** | Dev-tier Cranelift rebuild + frame-boundary `hot module` swap completes in `< 250 ms` with automatic `@hot_state` field-by-name migration | Interactive hot-reload integration test |
| **G8** | **Minimal AOT Release Runtime** | Core shipping runtime `< 32 KB` stripped (zero JIT, zero `TypeSchema` metadata); bare `wasm32-webgpu` shell `< 150 KB` gzipped | Binary size CI gate |
| **G9** | **Fast Rollback Snapshots** | `@snapshot` structs compile to pointer-free flat layouts enabling `< 0.1 ms` flat `memcpy` save/restore for compact states (`<= 1–2 MB`) | Microbenchmark on `FixedPool` + `SnapshotSlab` |
| **G10** | **Deterministic Reproducible Builds** | Identical source + `lngn.toml` + lockfile produces bit-for-bit identical output artifacts across host OSes (canonical paths, zero timestamps, sorted symbols) | Cross-host SHA-256 artifact equality check |
| **G11** | **Cold-Start AI Fluency Target** | Frontier Gemini given only `LNGN_SPEC.md`, `STDLIB_INDEX.md`, and `lngn check --json` targets `> 95%` pass rate within `<= 2` automated repair turns on a 20-task game-systems benchmark | Empirical Stage-0 evaluation suite (iterated until met) |

### 1.3 Non-Goals (Deliberately Excluded)
- **No Tracing GC or Implicit Reference Counting Runtime:** Automatic cyclic graph reclamation is replaced by arenas and generational `Pool[T]`/`Handle[T]`.
- **No Custom Optimizing Native ISA Backends in Stages 0–2:** LngN will NOT spend 50+ person-months hand-writing optimizing `x86_64`/`ARM64` code generators (avoiding Zig's multi-year backend drag); it leverages Strict C11, Cranelift, LLVM 22+, `wasm-encoder`, and WGSL/Naga.
- **No Direct C++ Header/Template Parsing Inside the Compiler:** C++ middleware (Jolt, PhysX, Wwise, ImGui) integrates through the declarative `lngn cxx-bridge` shim generator rather than embedding Clang/C++ template semantics into `lngnc`.
- **No General SMT Theorem Prover in the Edit Loop:** Contracts execute at runtime and drive automated property fuzzing (`lngn test --fuzz`) rather than blocking edits on unpredictable SMT solver timeouts.
- **No Built-In Dynamic Archetype ECS Runtime in the Compiler:** LngN provides `soa`, `Pool[T]`, `Handle[T]`, and disjoint field-slice borrowing; dynamic archetype tables live in standard/ecosystem libraries.
- **No Runtime JIT / `eval` in Core Runtime:** All shipping binaries are 100% AOT for iOS and NDA console W^X certification; untrusted player mods compile from LngN to sandboxed WebAssembly.

### 1.4 Anti-Goals (Explicitly Forbidden Designs)
- **No Textual Preprocessor (`#define`/`#include`) or Arbitrary AST/Token-Rewriting Macros:** Neither C macros, Rust `macro_rules!`/proc-macros, nor Jai `#modify` compile-time AST interception may exist in LngN; all code must be locally auditable from its source file alone.
- **No Named Lifetime Annotations (`'a`, `'b: 'a`, HRTBs):** References and arena views are strictly second-class non-storable types; lifetime calculus never leaks into signatures or structs.
- **No Implicit Scope Pollution (`using` / ADL / Unqualified Function Overloading):** Field injection (`using`) and Argument-Dependent Lookup are permanently banned.
- **No Implicit Numeric Coercions or Platform-Sized C Primitives (`int`, `long`, ambiguous `char`):** Every numeric width, signedness, endianness, and narrowing/lossy cast is explicit.
- **No Mutable Process-Wide Globals or Implicit Thread-Local `context`:** Every mutable resource (allocators, scratch arenas, I/O handles, game state) flows through explicit typed parameters.
- **No Contracts-as-UB Optimizer Assumptions:** Stripped `requires`/`ensures`/`invariant` clauses NEVER become unchecked `llvm.assume` UB licenses in any build profile.

---

## 2. Approaches Considered & Architectural Decisions

For each of the five foundational pillars, LngN evaluated 2–3 concrete architectural alternatives before locking the design.

### 2.1 Pillar 1: Memory Model

| Option | Mechanism | Concrete Trade-Offs | Verdict |
| :--- | :--- | :--- | :--- |
| **A. Rust Affine Ownership + First-Class `'a` Lifetimes** | Compile-time borrow checker with lifetime-parameterized references (`&'a mut T`) storable in structs. | Zero runtime overhead and total compile-time safety, **but** fights cyclic game entity/UI/physics graphs, causes non-local `'a` signature cascades that stall LLM repair (`SafeTrans` study), and drove ergonomic friction in Roc's compiler rewrite. | **Rejected** |
| **B. Universal Generational Refs (Vale) or Perceus/CoW RC (Koka/Roc/Swift)** | Either 16-byte fat generational pointers on every object with 8-byte object headers, or refcounted immutable values with opportunistic in-place reuse. | Vale archived (`vale.dev`) due to 2x pointer bloat, C/GPU ABI breakage, ~8–11% unoptimized overhead, and console virtual-memory retention pressure. Perceus/CoW RC risks surprise `O(N)` frame drops when any debug/replay alias flips `rc == 1` to `2`, plus atomic cache-line ping-pong across cores. | **Rejected** |
| **C. Hybrid MVS + Second-Class Borrows + `Pool`/`Handle` + Scoped `Arena`/`Temp*` + Confined `unsafe`** | Single-owner Mutable Value Semantics (Hylo) with call-site-explicit `mut`/`move` second-class borrows (zero `'a`), first-class 64-bit generational `Pool[T]`/`Handle[T]` for cyclic graphs, non-storable second-class `TempSlice[T]`/`TempList[T]` bound to explicit `Arena` params, and confined `unsafe` blocks (Stage-1 adds opt-in `@linear`). | **0% overhead** on hot `soa`/slice loops (`mut` gives strict `noalias`); ~2–4 cycles + 4B/slot metadata for `Handle[T]` lookups (matching hand-rolled AAA engines); cannot store raw borrowed slices or `Temp*` inside persistent structs (must store `(Pool, Handle)` or promote via `.clone_into(mut alloc)`). Eliminates ~80% of Rust's type complexity while keeping 100% spatial + temporal safety in safe code. | **CHOSEN** |

### 2.2 Pillar 2: Compilation Backend Pipeline

| Option | Mechanism | Concrete Trade-Offs | Verdict |
| :--- | :--- | :--- | :--- |
| **A. Monolithic LLVM-Only Backend** | Lower AST/HIR directly to LLVM IR for all build modes (`dev`, `release`, `web`, `console`). | Peak `-O3` throughput, **but** slow debug compile times (50–300 ms/file at `-O0`), multi-GB C++ build dependency slowing compiler iteration, and painful private `rustc`-style forks required for NDA console SDKs (PS5/Switch/Xbox). | **Rejected** |
| **B. Custom Native ISA Backends (Zig Path) or QBE-Only (Hare Path)** | Hand-write native `x86_64`/`ARM64` codegen & incremental linkers, or emit QBE 1.3 IR exclusively. | Custom native backends cost 24–60+ person-months per ISA (impossible for 1 human + AI; even Zig 0.17 still requires LLVM 22 for Release). QBE 1.3 lacks SIMD, auto-inlining, WASM, Windows/console ABIs, and DWARF/PDB (Cesium P-0002 explicitly rejected QBE for release). | **Rejected** |
| **C. Frozen Dual-Dialect SSA MIR (`CpuMIR` + `GpuMIR`) + Tiered Pluggable Backends** | Freeze a small, zero-UB typed SSA MIR; emit **Stage-0** Strict C11 (universal + NDA consoles), Cranelift (sub-second dev/`gamedev`/hot-reload), WGSL->Naga (all GPU APIs), Direct WASM (`wasm-encoder`); **Stage-1** feature-gated LLVM 22+ (`-O3`/LTO/SIMD); **Stage-2** Direct SPIR-V + Slang/DXC/PTX. Verified by a Differential MIR Fuzzer. | Multi-backend parity requires continuous differential MIR fuzzing (automated in Stage 0) and strict MIR versioning. Delivers day-one NDA console + Web + Desktop + GPU reach, sub-250 ms dev iteration, and full LLVM `-O3` release speed without ever hand-writing native ISA optimizers. | **CHOSEN** |

### 2.3 Pillar 3: Syntax & Type/Effect System

| Option | Mechanism | Concrete Trade-Offs | Verdict |
| :--- | :--- | :--- | :--- |
| **A. C++/Rust `<T>` Generics + Implicit Coercions + Unbounded Algebraic Effects / `async` Coloring** | Angle-bracket generics, C-style `&&`/`||`/`!`, implicit promotions or full Koka row-polymorphic effect handlers. | `<T>` collides with `<` requiring turbofish `::<>` or symbol-table lexer hacks; C precedence (`flags & MASK == 0`) and `&`/`&&` cause silent bugs; unbounded algebraic effects and `async` function coloring inflate spec size beyond 4K tokens and stall LLM repair. | **Rejected** |
| **B. Indentation-Sensitive / Bespoke DSL Syntax (Python / Verse)** | Whitespace blocks, dynamic types or failure-as-control-flow logic syntax. | Indentation drifts silently on multi-line LLM diffs; dynamic typing pushes 30%+ errors to runtime; Verse's alien syntax imposes 4–8 week human ramps and poor LLM cold-start accuracy. | **Rejected** |
| **C. Strict LL(1) Context-Free Syntax (`[T]`, `.[T]`, `.{...}`) + Single `mut` + Local Bidirectional Types + 4-Bit Capability Lattice** | Mandatory `{...}` blocks, `[T]` generics, `func.[T](x)` instantiation, `Type.{ field: val }` struct construction, single `mut` keyword, `and`/`or`/`not`, explicit `/ pure\|alloc\|io\|gpu\|unsafe` 4-bit capability mask (with single-level `effect E`), and `E09xx` negative-transfer rewrites. | Slight upfront negative transfer (`<T>` -> `[T]`, `&&` -> `and`, `Type{}` -> `Type.{}`) neutralized in 1 deterministic `machine_applicable` rewrite pass. Guarantees zero grammar ambiguity, O(1) bitmask effect checking, instant human visual auditability, and fits Core v1 completely inside `<= 3,800` tokens. | **CHOSEN** |

### 2.4 Pillar 4: CPU+GPU Boundary

| Option | Mechanism | Concrete Trade-Offs | Verdict |
| :--- | :--- | :--- | :--- |
| **A. External Shader Text Languages (HLSL/GLSL/WGSL/Slang)** | Maintain separate `.hlsl`/`.wgsl`/`.slang` files alongside CPU host code. | Zero host-compiler GPU work, **but** permanent struct layout drift (`vec3` 16-byte padding traps), untyped binding slot mismatches, `#ifdef` permutation explosions, and broken cross-refactoring for Gemini and humans. | **Rejected** |
| **B. Unrestricted CPU-to-GPU Compilation (`rust-gpu` / Bend / MLIR)** | Compile arbitrary CPU code or interaction-net graphs directly to SPIR-V/PTX. | `rust-gpu` archived by Embark (Oct 2025) due to nightly lock-in and undocumented late SPIR-V crashes; Bend interaction nets fail SIMT memory coalescing; MLIR adds prohibitive C++/TableGen complexity and lacks turnkey graphics rasterization targets (MSL/WGSL/DXIL). | **Rejected** |
| **C. Shared `@layout(gpu)` Structs + Verified `@gpu`/`GpuMIR` Subset + Static `pipeline` Manifests -> WGSL->Naga (Stage 0/1) & SPIR-V/Slang (Stage 2)** | Single-source `@layout(gpu)` structs and `@bind_group` descriptors checked across CPU and GPU; dedicated frontend verifier enforces GPU legality (no recursion/alloc, explicit address spaces, static uniformity); emits clean WGSL text -> embedded Naga (63% LOC savings proven by Meganeura 2026, CrossTL wrap-safe); CPU emulation test harness. | `@gpu` functions obey explicit GPU subset rules; bleeding-edge RT/mesh shaders/SM 6.10 defer to Stage 2's direct SPIR-V/Slang bridge. Eliminates CPU/GPU ABI drift permanently on Day 1 with zero C++ dependencies. | **CHOSEN** |

### 2.5 Pillar 5: Stage-0 Compiler Host Language

| Option | Mechanism | Concrete Trade-Offs | Verdict |
| :--- | :--- | :--- | :--- |
| **A. Go 1.26 (Pure Text Emitter)** | Emit C11 + WGSL/Slang text + `.wasm` bytes with zero `cgo`. | Fastest full rebuilds (`< 1s`) and highest raw LLM fluency, **but** lacks sum-type exhaustiveness (silent dropped AST cases), lacks mature in-process Cranelift/Naga (`gogpu/naga` is immature), and GC AST pointers diverge from LngN's arena model. *(Explicit switch trigger: choose Go ONLY if Stage-0 abandons in-process Cranelift and Naga.)* | **Runner-Up** |
| **B. Zig 0.17+ (Bundled `zig cc` + LLVM-C)** | Arena-first compiler leveraging `zig cc` cross-compilation and LLVM C API. | Clean 1:1 arena mapping to LngN and fast watch-mode incremental builds on `x86_64-linux`, **but** pre-1.0 stdlib churn (`0.14 -> 0.16 -> 0.17`) causes frequent AI API hallucinations, manual `defer deinit` leaks/UAF (seen in Roc's rewrite), and zero native Cranelift/Naga crates. *(Explicit switch trigger: choose Zig ONLY if bundled `zig cc` replaces Cargo + Cranelift + Naga.)* | **Runner-Up** |
| **C. Disciplined DOD / Index-Arena Rust** | Single-workspace Rust (2–3 crates, `< 25 KLOC`) using flat `Vec<T>` pools + `u32` newtype IDs, zero `'a` lifetimes in AST/HIR/MIR, zero proc-macros, `#![deny(clippy::wildcard_enum_match_arm)]`, `lld`/`mold` linking, and LLVM gated behind `--features llvm`. | Medium incremental compile (~1–3 s without LLVM) vs Go's `< 1 s`, **but** uniquely delivers native pure-library access to **Cranelift**, **Naga**, **`wasm-encoder`**, **`gimli`/`object`**, and **`inkwell`/LLVM** in one memory-safe binary, exhaustive `match` catching Gemini IR omissions at compile time, and 1:1 mechanical translation to LngN `Pool`/`Handle` for Stage-2 self-hosting. | **CHOSEN** |

---

## 3. Explicit Resolution of All 8 Cross-Report Tensions

All eight architectural tensions identified across the four Wave 1 research reports (board `#15`) are resolved permanently as follows:

### Tension 1: Floating-Point Determinism Default
- **Conflict:** Report 02 proposed `@fp(strict)` as the language-wide default; Report 01 proposed opt-in `@deterministic` so rendering/VFX pay 0% by default.
- **Locked Decision:** **`@fp(strict)` is the language-wide default** for all CPU code in `CpuMIR`.
  - Under `@fp(strict)`: strict IEEE-754 binary32/binary64 `FE_TONEAREST`, subnormals preserved, **no implicit FMA contraction** (`a * b + c` ALWAYS rounds twice; explicit `fma(a, b, c)` performs deterministic single-rounding IEEE-754 FMA with software fallback where hardware lacks FMA), no algebraic reassociation, no reciprocal estimates, canonical `min_num`/`max_num` and `min_nan`/`max_nan`, canonical quiet NaN (`0x7FC0_0000` / `0x7FF8_0000_0000_0000`) at explicit bitcast/serialization boundaries, and built-in correctly-rounded `std.math` transcendentals (CORE-MATH / LLVM-libc algorithms; never OS `libm`).
  - **`@fp(fast)`** is a **lexical opt-in** applicable to any `module`, `fn`, or block (`@fp(fast) { ... }`). Rendering, lighting, VFX, and audio modules annotate `@fp(fast)` once at the `module` header to unlock FMA contraction, reassociation, `std.math.fast`, and WASM Relaxed SIMD (when enabled) at 0% overhead. `@fp(fast)` is **statically forbidden from mutating global MXCSR/FPCR control registers**.
  - **`@deterministic`** (applicable to `module` or `fn`) enforces full cross-platform simulation determinism on top of `@fp(strict)`: it statically bans `@fp(fast)` anywhere in its lexical scope or transitive call graph, bans `/ io`, `/ gpu`, and `/ unsafe` capabilities (no wall clock, OS RNG, syscalls, GPU driver approximations, or unverified FFI), bans pointer-to-integer casts, bans unordered map iteration (requiring `OrderedMap`), requires index-ordered reductions (`par_reduce`) for parallel loops, and requires any called generic/interface method or indirect `FnPtr`/`FnHandle` to be statically `@deterministic` (`E0425`).
- **Trade-Off Accepted:** Default CPU math without `@fp(fast)` sacrifices ~10–35% peak float vectorization throughput in non-annotated modules; rendering/VFX/audio authors add one line (`@fp(fast)`) above `module`. Built-in math tables add ~30–80 KB pre-LTO (dead-code-stripped if unused).

### Tension 2: Surface Syntax Unification & `<= 4K`-Token Core v1 Partition
- **Conflict:** Reports 01/02/04 used provisional `<T>`, `inout`, `var`, and divergent attribute names (`@gpu_layout`, `layout(gpu)`, `@repr(gpu)`), while Report 03 mandated LL(1) `[T]`/`func.[T]`, `mut`, `and`/`or`/`not`, and a `<= 4K`-token `LNGN_SPEC.md`.
- **Locked Decision:** One single unified Core v1 syntax across the entire language:
  - **Generics:** `[T]` in declarations/types (`Array[f32]`, `Pool[Enemy]`, `fn clamp[T: Ordered](...)`), `.[T]` for explicit expression instantiation (`parse.[i32](s)`, `Option.[i32].None`). Zero `<T>` angle brackets.
  - **Struct literals & patterns:** `Type.{ field: val }` and `Type.[T].{ field: val }` — completely eliminates the `Ident {` vs `{ ... }` block ambiguity in `if`/`while`/`for`/`match`/`guard`/`requires`/`ensures` without duplicating expression grammar.
  - **Blocks & statements:** Mandatory `{ ... }` blocks on every control-flow construct (`if`, `else`, `guard`, `while`, `loop`, `for`, `par_for`, `arena`, `defer`, `unsafe`); newline-terminated statements (`NL`) using a delimiter stack (suppressing `NL` when top-of-stack is `(`, `[`, `.[`, `.{`, emitting `NL` normally inside `{`), plus LL(1) multi-line `requires`/`ensures` contracts on both concrete `fn` and bodyless `interface` methods.
  - **Single mutation keyword `mut`:** Used uniformly in `let mut x = ...`, parameter `mut x: T`, call-site `foo(mut x)`, method receiver `mut self`, loop/match binding `for mut b in bodies`, and closure capture `mut[x] |a| { ... }`. Both `inout` and `var` are permanently dropped (caught by `E09xx` rewrites).
  - **Readable boolean logic:** `and`, `or`, `not`, `implies` (bitwise NOT is `~`; `&&`, `||`, `!` trigger `E09xx` rewrites; only built-in `debug_trace!` carries `!`).
  - **Effects before return type:** `/ EffectExpr` precedes optional `-> RetType` uniformly on `fn` headers, `fn(...)` types, and closures (`fn load(p: Str) / alloc + io -> Result[Mesh, IoErr]`, `fn(T) / E -> U`), eliminating nested-function-type `/` ambiguity completely. Omitting `/ ...` defaults to `/ pure`.
  - **Unified `@name` / `@name(args)` attributes:** `@layout(c|packed|gpu)`, `@tag(u8|u16|u32|i32)`, `@fp(strict|fast)`, `@fp_guard`, `@gpu(compute|vertex|fragment, ...)`, `@gpu_cap(f16)`, `@builtin(...)`, `@bind_group(set: N)`, `@binding(N)`, `@storage(read|read_write)`, `@uniform`, `@workgroup`, `@push_const`, `@deterministic`, `@snapshot`, `@hot_state`, `@formerly("old")`, `@copy`, `@soa_split`, `@human_spec`, `@profile_zone("name")`, `@unchecked`, `@must_use`.

- **Strict Core v1 vs. Stage-1 / Stage-2 Feature Partition:**

| Tier | Features Included | Spec Budget / Compiler Stage |
| :--- | :--- | :--- |
| **Core v1 (Locked Now)** | Complete LL(1) syntax & modules (`module`, `hot module`, `import`, `const`, `type`, `struct`, `enum`, `interface`, `impl`, `fn`, `extern "C"`, `pipeline`, `test`, `fuzz`); fixed-width primitives & `le_*`/`be_*` wire types; `vec2..4`/`ivec2..4`/`uvec2..4`/`mat4`/`quat`/`simd[T, N]`/`mask[N]`; `Slice`/`MutSlice`/`Ref`/`MutRef`, `Array`, `[T; N]`, `FixedArray`, `Pool`, `Handle`, `FixedPool`, `soa` + `@soa_split`, `Option`, `Result`, `OrderedMap`, `SnapshotSlab[BYTES]`/`SlabRef`, `Str`/`StaticStr`/`String`, `Ptr`/`MutPtr`, `FnPtr`/`FnHandle`; MVS + second-class `mut`/`move` + `Arena`/`ArenaBacking`/`TempSlice`/`TempList` + `unsafe`; zero-UB math & `@fp(strict)`/`@fp(fast)`/`@deterministic`; 4-bit capability lattice (`/ pure\|alloc\|io\|gpu\|unsafe` + `effect E` + `debug_trace!`); executable contracts (`requires`/`ensures`/`invariant`/`old`/`result`/`forall`/`exists`/`@human_spec`) & `_?` holes; `@gpu` subset + `@layout(gpu)` + `@bind_group` + `pipeline` -> WGSL/Naga + CPU emulation; `par_for` + `Atomic[T]`; `@snapshot`; `hot module` + `@hot_state`; `extern "C"` + `bindgen` + `cxx-bridge`. | Fits 100% in `LNGN_SPEC.md` (`<= 3,800` tokens); implemented in Stage-0 compiler (`lngnc0`). |
| **Stage-1 Extensions (Deferred)** | `@linear` Higher RAII must-consume resource types; VLA `simd_for` loops & `@dispatch(...)` runtime CPU feature multiversioning; Verse-style stackless structured concurrency (`task`, `race`, `sync`, `rush`, `branch`, `yield` adding 5th `suspends` bit, lowered to portable C11 arena state machines); LLVM 22+ `-O3`/LTO/PGO release backend; fine-grained Salsa-style incremental semantic DB; opt-in `<50 ms` linear-arithmetic static contract discharge; declarative `@derive(...)` & read-only `TypeInfo` compile-time introspection. | Additive extensions; zero breaking changes to Core v1 grammar or semantics. |
| **Stage-2 Extensions (Deferred)** | Direct SPIR-V binary emitter + Slang/DXC/PTX AAA GPU bridge (hardware ray tracing, mesh shaders, SM 6.10 cooperative vectors, bindless descriptor indexing, CUDA PTX, console shaders); self-hosting frontend (`lngnc1` in LngN retaining C11/Cranelift/LLVM/Naga backends). | Additive toolchain/backend extensions. |

### Tension 3: Arena Plumbing & 4-Bit Effect Accounting
- **Conflict:** Reports 01/02/03 passed explicit `mut scratch: Arena` parameters; Report 04 proposed Odin's implicit `with context.temp = frame_arena`.
- **Locked Decision:** **Explicit `mut scratch: Arena` parameters + scoped `arena` blocks; NO implicit ambient `context.temp` or hidden global allocator.**
  - **Syntax:**
    - Pre-allocated reusable arena (0 heap allocs): `arena scratch(mut frame_backing) { ... }` (resets `ArenaBacking` cursor to `0` on `}`; legal in `/ pure`!).
    - Sub-arena checkpointing (0 heap allocs): `arena inner(mut outer_arena) { ... }` (saves and restores `outer_arena`'s bump offset on `}`; legal in `/ pure`!).
    - Heap-backed scoped arena (explicit allocator, 0 hidden globals): `arena scratch(mut alloc, 4_194_304) { ... }` (allocates slab from `alloc` and frees on `}`; requires `/ alloc`!).
    - Callee parameter: `fn build_cull_list(world: World, mut scratch: Arena) / pure -> TempList[DrawCmd]`.
  - **Effect Accounting Rule (Strictly 4 Bits — No 5th Bit):**
    - General heap allocation (`Allocator`, `ArenaBacking.new(mut alloc, bytes)`, `Array`/`Pool`/`String` growth, `.clone_into(mut alloc)`, heap-backed `arena name(mut alloc, bytes)`) **requires the `alloc` capability bit**.
    - Bounded bump allocation into an explicitly passed `mut scratch: Arena` (`scratch.list.[T](cap)`, `scratch.slice.[T](len)`, `scratch.try_list.[T](cap)`) or `arena name(mut backing)` / `arena inner(mut outer_arena)` **does NOT require `alloc`** — it is **locally `pure`** because it mutates only a bounded, caller-visible `mut` byte buffer with zero OS/heap calls (trapping deterministically on overflow, or returning `Option.None` via `try_*`).
  - **Why Explicit Over Implicit `context.temp`:** Preserves 100% local auditability (a human scanning `build_cull_list(world, mut scratch)` sees scratch mutation immediately), eliminates thread-local state bridges at C FFI callbacks, eliminates any hidden global allocator, and keeps the capability lattice strictly 4 bits while guaranteeing `/ pure` hot loops perform zero heap allocations.
  - **Trade-Off Accepted:** Functions using temporary scratch must accept an explicit `mut scratch: Arena` parameter (typically 1 extra argument on frame-helper functions).

### Tension 4: Backend & Compilation Sequence
- **Conflict:** Report 02 put Cranelift & Direct WASM in Stage 1; Report 04 put them in Stage 0 alongside Rust+Naga; Report 01 proposed direct SPIR-V in Stage 0.
- **Locked Decision:**
  - **Stage-0 (DOD/Index-Arena Rust -> `CpuMIR` + `GpuMIR`):**
    1. **Strict C11 Emitter** (universal + NDA consoles `--emit-bundle`, with compiler-guarded FMA pragmas + mandatory per-compiler CLI flags in `compile_commands.json`; parallel split-unit Clang `-O0` + PCH fallback driver, Clang/GCC/MSVC `-O3` release driver).
    2. **Cranelift Native Backend** (`cranelift-codegen`/`cranelift-object`/`cranelift-jit` for `< 250 ms` dev/`gamedev`/hot-reload on `x86_64`, `aarch64`, `riscv64`).
    3. **WGSL -> Naga GPU Backend** (emits validated readable WGSL text -> embedded `naga` crate -> validated **SPIR-V**, **MSL**, **HLSL**, **GLSL**, **WGSL** + JSON reflection — satisfying Report 01's SPIR-V goal with 63% less backend code and zero C++ dependencies, plus `GpuMIR -> CpuMIR` CPU emulation tests).
    4. **Direct WebAssembly 2.0/3.0 Backend** (`wasm-encoder`, `v128` SIMD, default `wasm32`, COOP/COEP-free single-threaded fallback).
    5. **Differential MIR Fuzzer** verifying bit-identical output across C11, Cranelift, and Direct WASM on every CI commit.
  - **Stage-1:** Feature-gated **LLVM 22+ Release Backend** (`--features llvm`, `-O3`/ThinLTO/PGO/AVX10.2/SVE2/RVV/DWARF5/PDB) + hermetic sysroot stubs (`musl`, versioned `glibc` stubs, MinGW `.def`, Darwin `.tbd`, embedded LLD).
  - **Stage-2:** **Direct SPIR-V Binary Emitter** + **Slang / DXC / PTX Bridge** (`lngn toolchain add gpu-aaa`) + self-hosting `lngnc1` frontend.

### Tension 5: Canonical 4-Profile Safety, Contract & Optimization Matrix
- **Conflict:** Reports 01, 02, and 03 differed slightly on `gamedev` vs `release_safe` vs `release_fast` defaults.
- **Locked Decision:** Four canonical build profiles; **`release_safe` is the default for `lngn build --release`**.

| Behavior / Mechanism | `debug` | `gamedev` | `release_safe` *(default `--release`)* | `release_fast` |
| :--- | :--- | :--- | :--- | :--- |
| **Primary CPU Backend** | Cranelift (or split-Clang `-O0`+PCH) | Cranelift (`gameplay`) + fast-opt deps | LLVM 22+ `-O3`/LTO (Stage 1) or C11 `-O3` / WASM | Same as `release_safe` |
| **Optimization Level** | None (`-O0`), 100% line-steppable | Dependencies optimized; gameplay debug + inlined math/SIMD/`soa` intrinsics (zero `<optimized out>` locals) | Full (`-O3`, ThinLTO, vectorization) | Full (`-O3`, ThinLTO, vectorization) |
| **Slice / Array Bounds Checks** | ON (deterministic trap; `@unchecked` still traps in `debug` to catch bad proofs) | ON (deterministic trap; `@unchecked` traps in `gamedev`) | ON (deterministic trap; bypassed ONLY inside audited `/ unsafe` `@unchecked { ... }` blocks) | ON in safe code (0 OOB UB; elidable by static proof or audited `/ unsafe` `@unchecked { ... }`) |
| **`Pool[Handle]` Gen Checks** | ON (`Option.None` on stale) | ON (`Option.None` on stale) | ON (`Option.None` on stale; unchecked requires `/ unsafe`) | ON (`Option.None` on stale; unchecked requires `/ unsafe`) |
| **Standard Int `+`, `-`, `*` Overflow** | Deterministic trap | Deterministic trap | Deterministic trap | **Defined two's-complement wrap (ZERO UB)** |
| **Explicit `+%`/`-%`/`*%` & `+\|`/`-\|`/`*\|`** | Exact wrap / saturate | Exact wrap / saturate | Exact wrap / saturate | Exact wrap / saturate |
| **Div/Rem by `0` or `INT_MIN / -1`** | Deterministic trap | Deterministic trap | Deterministic trap | Deterministic trap (**never** UB) |
| **Shifts `>= bitwidth` & Float->Int Casts** | Mask mod bitwidth / saturating (`NaN -> 0`) | Mask mod bitwidth / saturating (`NaN -> 0`) | Mask mod bitwidth / saturating (`NaN -> 0`) | Mask mod bitwidth / saturating (`NaN -> 0`) |
| **Contracts (`requires`, `ensures`, `invariant`)** | **ALL ON** (incl. `old()`, `forall`/`exists`) | **ALL ON** (optional `--contract-sample` for `O(N)` quantifiers) | `O(1)` `requires` on `pub` boundaries ON; `ensures`/`old()`/`invariant`/`O(N)` stripped | **ALL stripped** (guaranteed side-effect-free) |
| **Contracts as Unchecked UB Hints?** | **NEVER** | **NEVER** | **NEVER** | **NEVER** (only statically proven facts optimize) |
| **Explicit `enforce` Statements** | ON (trap) | ON (trap) | ON (trap) | **ON (trap)** (security/netcode invariant) |
| **`debug_trace!(...)`** | Active | Active | Stripped (`0` instructions; args unevaluated) | Stripped (`0` instructions; args unevaluated) |
| **Hot-Reload (`TypeSchema` & `FnHandle`)** | Emitted for `hot module` | Emitted for `hot module` | **Stripped to 0 bytes**; direct static calls | **Stripped to 0 bytes**; direct static calls |
| **Debug Info & Profiler Hooks** | Full DWARF5/PDB + pretty-printers + `@profile_zone` | Full DWARF5/PDB (gameplay) + pretty-printers + `--profile-hooks` | Optional split line tables; `@profile_zone` = `0` insns unless `--profile-hooks` | Stripped by default; `@profile_zone` = `0` insns unless `--profile-hooks` |

### Tension 6: Hot-Reload ABI vs. `< 32 KB` AOT Runtime & Local Auditability
- **Conflict:** Report 01 required `hot module` schema migration; Report 02 mandated `< 32 KB` shipping runtime; Report 03 mandated local auditability.
- **Locked Decision:** `hot module` and `@hot_state` emit purely declarative, compiler-generated static `TypeSchema` descriptors and patchable `FnHandle` dispatch tables **exclusively in `debug` and `gamedev` builds**. In `release_safe` and `release_fast`, `hot module` compiles identically to an ordinary static module, `TypeSchema` metadata is stripped to **0 bytes**, and `FnHandle[Sig]` lowers to a direct static function pointer / direct devirtualized call.

### Tension 7: Fixed-Width SIMD vs. VLA `simd_for` + `@dispatch`
- **Conflict:** Report 01 prioritized fixed-width `vecN`/`f32x4` for determinism and simplicity; Report 02 added VLA `simd_for` + `@dispatch` for SVE2/RVV/AVX10.2.
- **Locked Decision:** **Core v1** ships built-in math primitives (`vec2`, `vec3`, `vec4`, `ivec2..4`, `uvec2..4`, `mat4`, `quat`) + portable fixed-width `simd[T, N]` (`N` in `{2, 4, 8, 16}`) + `mask[N]` + `soa` columns (`@soa_split` + 4 KiB power-of-two column staggering). **Stage-1** adds structured VLA `simd_for` (mandatory compile error if non-vectorizable; `@fp(strict)` forbids lane-count-dependent float reductions) and `@dispatch(auto | isa_list)` runtime CPU feature multiversioning.

### Tension 8: Verse-Style Concurrency vs. 4-Bit Effect Lattice & C11 Lowering
- **Conflict:** Reports 01/04 proposed Verse-style `task`/`race`/`sync` coroutines, which require a 5th `suspends` effect bit and state-machine lowering.
- **Locked Decision:** **Core v1** strictly retains the **4-bit capability lattice** (`alloc`, `io`, `gpu`, `unsafe`, with `pure = 0b0000`) plus `debug_trace!`, providing structured data-parallel `par_for` loops, deterministic `std.parallel.par_reduce`, `move`-based region isolation across worker threads, and explicit `std.sync.Atomic[T]`. Verse-style stackless `task`/`race`/`sync`/`rush`/`branch` coroutines are explicitly deferred to **Stage-1**, where they MUST lower to portable C11-compatible arena-allocated state machines (zero hidden heap allocation, 100% NDA console and WASM compatible).

---

## 4. Complete Formal Core v1 Grammar (Verified LL(1))

### 4.1 Lexical Specification

#### Character Encoding & Comments
- Source files are valid **UTF-8** (`.lngn`).
- Line comments: `//` to end of line.
- Doc comments: `///` to end of line (attached to the immediately following item for `lngn query api --json`).
- Block comments: `/* ... */` (arbitrarily **nestable**).

#### Identifiers & Literals
- `IDENT`: `[A-Za-z_][A-Za-z0-9_]*` excluding all 49 reserved keywords and standalone `_`.
- `INT_LIT`:
  - Decimal: `[0-9][0-9_]*`
  - Hex: `0x[0-9A-Fa-f][0-9A-Fa-f_]*`
  - Binary: `0b[01][01_]*`
  - Octal: `0o[0-7][0-7_]*`
  - Optional type suffix: `i8`, `i16`, `i32`, `i64`, `u8`, `u16`, `u32`, `u64`, `usize`, `isize` (e.g., `42u32`, `1_024usize`). Unsuffixed integer literals are contextually typed (`i32` default when unconstrained).
- `FLOAT_LIT`: `[0-9][0-9_]* "." [0-9][0-9_]* ([eE][+-]?[0-9][0-9_]*)? (f16|f32|f64)?` or `[0-9][0-9_]* [eE][+-]?[0-9][0-9_]* (f16|f32|f64)?`. Unsuffixed float literals are contextually typed (`f32` default when unconstrained — game-first!). **Chained Tuple Index Rule:** Immediately following a `.` token, digits are ALWAYS lexed as `INT_LIT` (never `FLOAT_LIT`), so `t.1.0` unambiguously lexes as `t`, `.`, `1`, `.`, `0` (leading-dot floats like `.5` are illegal in LngN, so zero ambiguity exists).
- `STRING_LIT`: `"..."` with escapes `\n`, `\r`, `\t`, `\\`, `\"`, `\0`, `\u{HEX}` (1–6 hex digits representing a valid Unicode scalar value), or raw string `r"..."` (verbatim UTF-8 characters with no escape processing; cannot contain `"` — use `"..."` with `\"` when embedded quotes are needed). Type is `StaticStr`. Core v1 has no embedded string-interpolation syntax (`debug_trace!` and `std.fmt` take explicit arguments).
- `CHAR_LIT`: `'...'` representing a single UTF-8 Unicode scalar value (type `char`, 4 bytes), supporting escapes `\n`, `\r`, `\t`, `\\`, `\'`, `\0`, and `\u{HEX}`.
- Special lexical tokens:
  - `_?` — First-class polymorphic typed hole (`HOLE`).
  - `_` — Wildcard pattern / discard target (`UNDERSCORE`).
  - `debug_trace!` — Dev-only tracing intrinsic token (`DEBUG_TRACE`).

#### Complete Reserved Keywords (49 Total)
| Category | Keywords |
| :--- | :--- |
| **Modules & Declarations (16)** | `module`, `hot`, `import`, `as`, `pub`, `const`, `type`, `struct`, `enum`, `interface`, `impl`, `fn`, `extern`, `pipeline`, `test`, `fuzz` |
| **Bindings & Ownership (4)** | `let`, `mut`, `move`, `effect` |
| **Control Flow (13)** | `if`, `else`, `guard`, `match`, `for`, `par_for`, `in`, `while`, `loop`, `break`, `continue`, `return`, `defer` |
| **Contracts, Safety & Memory (10)** | `requires`, `ensures`, `invariant`, `assert`, `enforce`, `forall`, `exists`, `unsafe`, `arena`, `soa` |
| **Logic & Bool Literals (6)** | `and`, `or`, `not`, `implies`, `true`, `false` |

*(Total: 49 reserved keywords. `self`, `result`, `old`, `pure`, `alloc`, `io`, `gpu` are contextual identifiers in their designated grammatical positions, allowing parameters like `mut alloc: Allocator` or `gpu: GpuDevice` without keyword collisions. Note: `for` is shared between `for` loops and `impl Interface for Type`.)*

#### Predeclared Universe Types & `std.prelude` (Non-Shadowable Identifiers)
- **Scalars:** `i8`, `i16`, `i32`, `i64`, `u8`, `u16`, `u32`, `u64`, `f16`, `f32`, `f64`, `bool`, `char`, `usize`, `isize`, `unit` (`()`).
- **Endian Wire Scalars:** `le_u16`, `le_u32`, `le_u64`, `le_i16`, `le_i32`, `le_i64`, `le_f32`, `le_f64`, `be_u16`, `be_u32`, `be_u64`, `be_i16`, `be_i32`, `be_i64`, `be_f32`, `be_f64`.
- **Math & SIMD:** `vec2`, `vec3`, `vec4`, `ivec2`, `ivec3`, `ivec4`, `uvec2`, `uvec3`, `uvec4`, `mat4`, `quat`, `simd[T, N]`, `mask[N]`.
- **Strings & Borrowed Views (2nd-Class Non-Storable):** `Str` *(UTF-8 slice)*, `Slice[T]`, `MutSlice[T]`, `Ref[T]`, `MutRef[T]`, `soa Slice[T]`, `soa MutSlice[T]`, `Arena`, `TempSlice[T]`, `TempList[T]`, `fn(...) / E -> Ret`.
- **Storable Strings, Containers & Handles:** `StaticStr` *(ROM copyable UTF-8)*, `String` *(owned heap UTF-8)*, `Array[T]`, `FixedArray[T, N]`, `Pool[T]`, `Handle[T]`, `FixedPool[T, N]`, `OrderedMap[K, V]`, `SnapshotSlab[const BYTES: usize]`, `SlabRef[T]`, `Option[T]`, `Result[T, E]`, `Range[T]`, `NonZero[T]`.
- **Allocators, Storable Callbacks & Concurrency:** `Allocator`, `ArenaBacking`, `FnPtr[Sig]`, `FnHandle[Sig]`, `Atomic[T]`, `Ordering`.
- **GPU & FFI:** `GpuBuffer[T]`, `GpuSlice[T]`, `GpuRef[T]`, `GpuUploadSlice[T]`, `GpuReadback[T]`, `Ptr[T]`, `MutPtr[T]`.
- **Auto-Imported `std.prelude` Functions:** `fma`, `min_num`, `max_num`, `min_nan`, `max_nan`, `for_each`, `zip`, `swap`, `par_reduce`, `trap`.

#### Multi-Character Operators & Delimiters (Maximal Munch)
- Three-char: `..=`, `<<=`, `>>=` (plus `debug_trace!`)
- Two-char: `.[`, `.{`, `..`, `->`, `=>`, `+%`, `-%`, `*%`, `+|`, `-|`, `*|`, `<<`, `>>`, `+=`, `-=`, `*=`, `/=`, `%=`, `&=`, `|=`, `^=`, `==`, `!=`, `<=`, `>=`, `_?`
- Single-char: `+`, `-`, `*`, `/`, `%`, `&`, `|`, `^`, `~`, `=`, `<`, `>`, `?`, `@`, `:`, `;`, `,`, `.`, `(`, `)`, `[`, `]`, `{`, `}`
- **Explicitly Rejected Foreign Tokens (Trigger `E09xx`):** `&&`, `||`, standalone `!`, `++`, `--`, `::` — never valid in LngN; parsed solely by error-recovery rules to emit deterministic `machine_applicable` rewrites.

### 4.2 Significant Newline (`NL`) & Line-Continuation Specification

Statements and top-level items are newline-terminated via a virtual lexer token `NL` (and `;` is lexed as `";"` — accepted as an alternative `StmtSep`, required inside `[T; N]`/`[val; N]`, and stripped from statement ends by `lngn fmt`). The lexer applies these exact deterministic rules in a single pass:

1. **Delimiter-Stack Suppression:** Maintain a delimiter stack pushing opening tokens `(`, `[`, `.[`, `.{`, and `{`, and popping on matching `)`, `]`, and `}`:
   - While the **top of stack** is `(`, `[`, `.[`, or `.{`: physical newlines are **ignored** (never emit `NL`).
   - While the stack is **empty** OR the **top of stack is `{`** (including closure bodies `{ ... }` and `if`/`match` blocks nested inside call arguments!): physical newlines emit `NL` normally under Rules 2–5.
2. **Trailing-Continuation Suppression:** If the immediately preceding emitted token is in `CONT_AFTER`, physical newlines are ignored:
   - Binary/unary operators: `+`, `-`, `*`, `/`, `%`, `+%`, `-%`, `*%`, `+|`, `-|`, `*|`, `&`, `|`, `^`, `~`, `<<`, `>>`, `==`, `!=`, `<`, `<=`, `>`, `>=`, `and`, `or`, `not`, `implies`, `=`, `+=`, `-=`, `*=`, `/=`, `%=`, `&=`, `|=`, `^=`, `<<=`, `>>=` *(Note: `..` and `..=` are intentionally EXCLUDED so open ranges at EOL like `let r = 0..` emit `NL` cleanly.)*
   - Punctuation: `,`, `:`, `->`, `=>`, `.`, `.[`, `.{`, `{`, `(`, `[`, `@`
   - Leading keywords that cannot end a statement: `let`, `mut`, `move`, `if`, `else`, `guard`, `match`, `for`, `par_for`, `in`, `while`, `loop`, `requires`, `ensures`, `invariant`, `fn`, `struct`, `enum`, `interface`, `impl`, `const`, `type`, `module`, `import`, `as`, `pub`, `hot`, `pipeline`, `extern`, `test`, `fuzz`, `forall`, `exists`, `arena`, `defer`, `soa`, `effect`, `unsafe`, `assert`, `enforce`
3. **Collapsing:** Two or more consecutive physical newlines (separated only by whitespace/comments) collapse into **at most one `NL`** token. Leading newlines before the first token of a file are dropped.
4. **Pre-`else` Suppression:** If the next non-trivia token following a physical newline is `else`, `NL` is suppressed (so both `} else {` and `}\nelse {` parse cleanly; `lngn fmt` canonicalizes to `} else {`).
5. **Multi-Line Contracts (`requires` / `ensures`):** After a `FnHeader` closes `)` with optional `/ EffectExpr` and `-> Type`, a newline emits one `NL`. The LL(1) rule `ContractSeq` consumes `NL`, peeks 1 token (`requires`/`ensures` -> parse contract clause and repeat; `{` -> enter concrete `FnDecl` body; `fn`/`type`/`@`/`}` -> end bodyless `InterfaceMember`), making multi-line contracts strictly **LL(1)** on both concrete functions and bodyless interface methods.

### 4.3 Operator Precedence, Associativity & Bitwise Hygiene

| Tier | Category | Operators | Associativity |
| :---: | :--- | :--- | :--- |
| 1 *(lowest)* | Quantifiers & Conditional Expr | `forall x in r: e`, `exists x in r: e`, `if c { a } else { b }` | Prefix |
| 2 | Logical Implication | `implies` | Right |
| 3 | Logical OR | `or` | Left |
| 4 | Logical AND | `and` | Left |
| 5 | Logical NOT | `not` | Prefix (Right) |
| 6 | Comparison | `==`, `!=`, `<`, `<=`, `>`, `>=` | **Non-associative** (`a < b < c` is a syntax error) |
| 7 | Range | `..`, `..=` (supports `lo..hi`, `..hi`, `lo..`, `..`) | **Non-associative** |
| 8 | Bitwise OR | `\|` | Left |
| 9 | Bitwise XOR | `^` | Left |
| 10 | Bitwise AND | `&` | Left |
| 11 | Bit Shift | `<<`, `>>` | Left |
| 12 | Additive | `+`, `-`, `+%`, `-%`, `+\|`, `-\|` | Left |
| 13 | Multiplicative | `*`, `/`, `%`, `*%`, `*\|` | Left |
| 14 | Unary Prefix | `-`, `~` | Prefix (Right) |
| 15 *(highest)* | Postfix | `.field`, `.0`, `.[T]`, `.{...}`, `(args)`, `[idx]`, `?` | Left |

**Mandatory Bitwise Parenthesis Hygiene Rule (`E0215`):** After parsing, the AST hygiene checker rejects any unparenthesized expression where:
1. A bitwise operator (`&`, `|`, `^`, `<<`, `>>`) is the direct AST child or parent of a **binary** arithmetic operator (`+`, `-`, `*`, `/`, `%`, wrapping/saturating) or comparison operator (`==`, `!=`, `<`, `<=`, `>`, `>=`), e.g., `flags & MASK == 0` -> `E0215` with `machine_applicable` fix `(flags & MASK) == 0`. Unary prefix `-` and `~` (e.g., `x & ~MASK`, `x & -1`) are exempt and require no parentheses.
2. Two **distinct** bitwise operators appear without grouping parentheses (e.g., `a & b | c` -> `E0215` suggesting `(a & b) | c`; homogeneous chains `a | b | c` and `a & b & c` require no parens).

### 4.4 Formal Core v1 Grammar (Pure LL(1) BNF)

Terminals are enclosed in double quotes `"..."` or written in `ALL_CAPS` (`IDENT`, `INT_LIT`, `FLOAT_LIT`, `STRING_LIT`, `CHAR_LIT`, `NL`, `EOF`). `ε` denotes the empty string. Start symbol: `ModuleFile`. This exact grammar is mathematically **LL(1)** with `228` non-terminals, `492` productions, `111` terminals, `0` undefined symbols, `0` unreachable/unproductive rules, `0` left-recursion, and `0` FIRST/FIRST or FIRST/FOLLOW conflicts.

```ebnf
ModuleFile          ::= OptSep ModuleHeader ModuleBody EOF
OptSep              ::= StmtSep OptSep | ε
StmtSep             ::= NL | ";"

ModuleHeader        ::= AttrList HotOpt "module" ModPath
HotOpt              ::= "hot" | ε
ModPath             ::= IDENT ModPathTail
ModPathTail         ::= "." IDENT ModPathTail | ε
ModuleBody          ::= StmtSep TopItemList | ε

TopItemList         ::= StmtSep TopItemList
                      | TopItem TopItemTail
                      | ε
TopItemTail         ::= StmtSep TopItemList | ε
TopItem             ::= AttrList PubOpt DeclBody
PubOpt              ::= "pub" | ε
DeclBody            ::= ImportDecl
                      | ConstDecl
                      | TypeAliasDecl
                      | StructDecl
                      | EnumDecl
                      | InterfaceDecl
                      | ImplDecl
                      | FnDecl
                      | ExternDecl
                      | PipelineDecl
                      | TestDecl
                      | FuzzDecl

AttrList            ::= Attr AttrAfter | ε
AttrList1           ::= Attr AttrAfter
AttrAfter           ::= NL AttrList | AttrList
Attr                ::= "@" IDENT AttrArgsOpt
AttrArgsOpt         ::= "(" AttrArgListOpt ")" | ε
AttrArgListOpt      ::= AttrArg AttrArgMore | ε
AttrArgMore         ::= "," AttrArgListOpt | ε
AttrArg             ::= IDENT AttrArgTail
                      | AttrLit
AttrArgTail         ::= ":" AttrVal | ε
AttrVal             ::= IDENT | AttrLit | "[" AttrValListOpt "]"
AttrValListOpt      ::= AttrVal AttrValMore | ε
AttrValMore         ::= "," AttrValListOpt | ε
AttrLit             ::= "-" AttrNum | AttrNum | STRING_LIT | "true" | "false"
AttrNum             ::= INT_LIT | FLOAT_LIT

ImportDecl          ::= "import" IDENT ImportTail
ImportTail          ::= "." IDENT ImportTail
                      | ".{" ImportItemListOpt "}"
                      | ImportAliasOpt
ImportItemListOpt   ::= ImportItem ImportItemMore | ε
ImportItemMore      ::= "," ImportItemListOpt | ε
ImportItem          ::= IDENT ImportAliasOpt
ImportAliasOpt      ::= "as" IDENT | ε

ConstDecl           ::= "const" IDENT ":" Type "=" Expr

TypeAliasDecl       ::= "type" IDENT GenericParamsOpt "=" Type

GenericParamsOpt    ::= "[" GenericParamListOpt "]" | ε
GenericParamListOpt ::= GenericParam GenericParamMore | ε
GenericParamMore    ::= "," GenericParamListOpt | ε
GenericParam        ::= "effect" IDENT
                      | "const" IDENT ":" Type
                      | IDENT TypeBoundOpt
TypeBoundOpt        ::= ":" TypeBoundList | ε
TypeBoundList       ::= NamedType TypeBoundMore
TypeBoundMore       ::= "+" NamedType TypeBoundMore | ε

StructDecl          ::= "struct" IDENT GenericParamsOpt "{" StructMemberList "}"
StructMemberList    ::= StmtSep StructMemberList
                      | StructMember StructMemberTail
                      | ε
StructMemberTail    ::= "," StructMemberList
                      | StmtSep StructMemberList
                      | ε
StructMember        ::= "invariant" ContractTagOpt Expr
                      | AttrList PubOpt IDENT ":" Type FieldDefaultOpt
FieldDefaultOpt     ::= "=" Expr | ε

EnumDecl            ::= "enum" IDENT GenericParamsOpt "{" EnumVariantList "}"
EnumVariantList     ::= StmtSep EnumVariantList
                      | EnumVariant EnumVariantTail
                      | ε
EnumVariantTail     ::= "," EnumVariantList
                      | StmtSep EnumVariantList
                      | ε
EnumVariant         ::= AttrList IDENT EnumPayloadOpt
EnumPayloadOpt      ::= "(" TypeListOpt ")"
                      | "{" EnumFieldList "}"
                      | "=" Expr
                      | ε
EnumFieldList       ::= StmtSep EnumFieldList
                      | EnumField EnumFieldTail
                      | ε
EnumFieldTail       ::= "," EnumFieldList
                      | StmtSep EnumFieldList
                      | ε
EnumField           ::= IDENT ":" Type

InterfaceDecl       ::= "interface" IDENT GenericParamsOpt SuperBoundsOpt "{" OptSep InterfaceItems "}"
SuperBoundsOpt      ::= ":" TypeBoundList | ε
InterfaceItems      ::= InterfaceItem InterfaceItems | ε
InterfaceItem       ::= AttrList InterfaceMember
InterfaceMember     ::= "type" IDENT TypeBoundOpt OptSep
                      | FnHeader ContractSeq InterfaceFnTail
InterfaceFnTail     ::= Block OptSep
                      | ";" OptSep
                      | ε

ImplDecl            ::= "impl" GenericParamsOpt NamedType ImplForOpt "{" ImplItemList "}"
ImplForOpt          ::= "for" NamedType | ε
ImplItemList        ::= StmtSep ImplItemList
                      | ImplItem ImplItemTail
                      | ε
ImplItemTail        ::= StmtSep ImplItemList | ε
ImplItem            ::= AttrList PubOpt ImplMember
ImplMember          ::= FnDecl | ConstDecl | TypeAliasDecl

FnDecl              ::= FnHeader ContractSeq Block
FnHeader            ::= "fn" IDENT GenericParamsOpt "(" ParamListOpt ")" EffectClauseOpt RetTypeOpt
ParamListOpt        ::= Param ParamMore | ε
ParamMore           ::= "," ParamListOpt | ε
Param               ::= AttrList ParamModeOpt IDENT ParamTypeOpt
ParamTypeOpt        ::= ":" Type | ε
RetTypeOpt          ::= "->" Type | ε
EffectClauseOpt     ::= "/" EffectExpr | ε
EffectExpr          ::= EffectAtom EffectMore
EffectMore          ::= "+" EffectAtom EffectMore | ε
EffectAtom          ::= "unsafe" | IDENT

ContractSeq         ::= NL ContractAfterNl
                      | ContractClause ContractSeq
                      | ε
ContractAfterNl     ::= ContractClause ContractSeq
                      | ε
ContractClause      ::= ContractKind ContractTagOpt Expr
ContractKind        ::= "requires" | "ensures"
ContractTagOpt      ::= Attr ":" | ε

ExternDecl          ::= "extern" STRING_LIT ExternBody
ExternBody          ::= "{" ExternItemList "}"
                      | FnHeader
ExternItemList      ::= StmtSep ExternItemList
                      | ExternItem ExternItemTail
                      | ε
ExternItemTail      ::= StmtSep ExternItemList | ε
ExternItem          ::= AttrList PubOpt FnHeader

PipelineDecl        ::= "pipeline" IDENT "{" PipelineFieldList "}"
PipelineFieldList   ::= StmtSep PipelineFieldList
                      | PipelineField PipelineFieldTail
                      | ε
PipelineFieldTail   ::= "," PipelineFieldList
                      | StmtSep PipelineFieldList
                      | ε
PipelineField       ::= IDENT ":" Expr

TestDecl            ::= "test" STRING_LIT Block
FuzzDecl            ::= "fuzz" STRING_LIT "(" ParamListOpt ")" EffectClauseOpt Block

Type                ::= "soa" NamedType
                      | "[" Type ";" Expr "]"
                      | "(" TupleOrParenType ")"
                      | "fn" "(" FnTypeParamListOpt ")" EffectClauseOpt RetTypeOpt
                      | NamedType
NamedType           ::= IDENT NamedTypeTail
NamedTypeTail       ::= "." IDENT NamedTypeTail
                      | "[" GenericArgListOpt "]" NamedTypeAfterArgs
                      | ε
NamedTypeAfterArgs  ::= "." IDENT NamedTypeTail | ε
TupleOrParenType    ::= Type TupleTypeRest | ε
TupleTypeRest       ::= "," TypeListOpt | ε
TypeListOpt         ::= Type TypeListMore | ε
TypeListMore        ::= "," TypeListOpt | ε
FnTypeParamListOpt  ::= FnTypeParam FnTypeParamMore | ε
FnTypeParamMore     ::= "," FnTypeParamListOpt | ε
FnTypeParam         ::= ParamModeOpt Type
ParamModeOpt        ::= "mut" | "move" | ε
GenericArgListOpt   ::= GenericArg GenericArgMore | ε
GenericArgMore      ::= "," GenericArgListOpt | ε
GenericArg          ::= "const" Expr
                      | INT_LIT
                      | Type

Block               ::= "{" StmtList "}"
StmtList            ::= StmtSep StmtList
                      | Stmt StmtListTail
                      | ε
StmtListTail        ::= StmtSep StmtList | ε

Stmt                ::= LetStmt
                      | ReturnStmt
                      | BreakStmt
                      | ContinueStmt
                      | DeferStmt
                      | GuardStmt
                      | IfStmt
                      | WhileStmt
                      | LoopStmt
                      | ForStmt
                      | ParForStmt
                      | AssertStmt
                      | EnforceStmt
                      | ArenaStmt
                      | AttrStmt
                      | ExprOrAssignStmt

LetStmt             ::= "let" LetTarget ParamTypeOpt "=" LetRhs
LetTarget           ::= "_"
                      | "mut" IDENT
                      | IDENT
                      | "(" PatternListOpt ")"
LetRhs              ::= "mut" "[" IdentList1 "]" ClosureExpr
                      | Expr
ReturnStmt          ::= "return" ExprOpt
ExprOpt             ::= Expr | ε
BreakStmt           ::= "break"
ContinueStmt        ::= "continue"
DeferStmt           ::= "defer" Block
GuardStmt           ::= "guard" CondExpr "else" Block
IfStmt              ::= "if" CondExpr Block ElseOpt
ElseOpt             ::= "else" ElseBranch | ε
ElseBranch          ::= IfStmt | Block
WhileStmt           ::= "while" CondExpr Block
LoopStmt            ::= "loop" Block
ForStmt             ::= "for" Pattern "in" Expr Block
ParForStmt          ::= "par_for" Pattern "in" Expr Block
AssertStmt          ::= "assert" Expr AssertMsgOpt
EnforceStmt         ::= "enforce" Expr AssertMsgOpt
AssertMsgOpt        ::= "," Expr | ε
ArenaStmt           ::= "arena" IDENT "(" ArenaSource ")" Block
ArenaSource         ::= "mut" PlaceExpr ArenaSizeOpt
ArenaSizeOpt        ::= "," Expr | ε
AttrStmt            ::= AttrList1 AttrStmtTarget
AttrStmtTarget      ::= Block | LetStmt
ExprOrAssignStmt    ::= ImpliesExpr AssignTailOpt
AssignTailOpt       ::= AssignOp Expr | ε
AssignOp            ::= "=" | "+=" | "-=" | "*=" | "/=" | "%=" | "&=" | "|=" | "^=" | "<<=" | ">>="

CondExpr            ::= "let" Pattern "=" ImpliesExpr | ImpliesExpr

IdentList1          ::= IDENT IdentListMore
IdentListMore       ::= "," IDENT IdentListMore | ε

PlaceExpr           ::= IDENT PlaceSuffixList
PlaceSuffixList     ::= PlaceSuffix PlaceSuffixList | ε
PlaceSuffix         ::= "." MemberAccess
                      | "[" Expr "]"
MemberAccess        ::= IDENT | INT_LIT

Pattern             ::= SinglePattern OrPatMore
OrPatMore           ::= "|" SinglePattern OrPatMore | ε
SinglePattern       ::= "_"
                      | "mut" IDENT
                      | "(" PatternListOpt ")"
                      | PatLit PatRangeTailOpt
                      | IDENT IdentPatTail
PatLit              ::= "-" INT_LIT
                      | INT_LIT
                      | CHAR_LIT
                      | STRING_LIT
                      | "true"
                      | "false"
PatRangeTailOpt     ::= RangeOp PatLit | ε
IdentPatTail        ::= "." IDENT IdentPatTail
                      | "(" PatternListOpt ")"
                      | ".{" FieldPatListOpt "}"
                      | ε
PatternListOpt      ::= Pattern PatternMore | ε
PatternMore         ::= "," PatternListOpt | ε
FieldPatListOpt     ::= ".."
                      | IDENT FieldPatValOpt FieldPatMore
                      | ε
FieldPatValOpt      ::= ":" Pattern | ε
FieldPatMore        ::= "," FieldPatListOpt | ε

Expr                ::= QuantExpr
                      | IfExpr
                      | ImpliesExpr
QuantExpr           ::= QuantKind IDENT "in" RangeExpr ":" Expr
QuantKind           ::= "forall" | "exists"
IfExpr              ::= "if" CondExpr Block "else" IfElseTail
IfElseTail          ::= IfExpr | Block

ImpliesExpr         ::= OrExpr ImpliesTailOpt
ImpliesTailOpt      ::= "implies" ImpliesExpr | ε
OrExpr              ::= AndExpr OrTail
OrTail              ::= "or" AndExpr OrTail | ε
AndExpr             ::= NotExpr AndTail
AndTail             ::= "and" NotExpr AndTail | ε
NotExpr             ::= "not" NotExpr
                      | CompareExpr
CompareExpr         ::= RangeExpr CompareTailOpt
CompareTailOpt      ::= CompareOp RangeExpr | ε
CompareOp           ::= "==" | "!=" | "<" | "<=" | ">" | ">="
RangeExpr           ::= RangeOp BitOrExprOpt
                      | BitOrExpr RangeTailOpt
RangeTailOpt        ::= RangeOp BitOrExprOpt | ε
BitOrExprOpt        ::= BitOrExpr | ε
RangeOp             ::= ".." | "..="
BitOrExpr           ::= BitXorExpr BitOrTail
BitOrTail           ::= "|" BitXorExpr BitOrTail | ε
BitXorExpr          ::= BitAndExpr BitXorTail
BitXorTail          ::= "^" BitAndExpr BitXorTail | ε
BitAndExpr          ::= ShiftExpr BitAndTail
BitAndTail          ::= "&" ShiftExpr BitAndTail | ε
ShiftExpr           ::= AddExpr ShiftTail
ShiftTail           ::= ShiftOp AddExpr ShiftTail | ε
ShiftOp             ::= "<<" | ">>"
AddExpr             ::= MulExpr AddTail
AddTail             ::= AddOp MulExpr AddTail | ε
AddOp               ::= "+" | "-" | "+%" | "-%" | "+|" | "-|"
MulExpr             ::= UnaryExpr MulTail
MulTail             ::= MulOp UnaryExpr MulTail | ε
MulOp               ::= "*" | "/" | "%" | "*%" | "*|"
UnaryExpr           ::= UnaryOp UnaryExpr
                      | PostfixExpr
UnaryOp             ::= "-" | "~"
PostfixExpr         ::= PrimaryExpr PostfixList
PostfixList         ::= PostfixOp PostfixList | ε
PostfixOp           ::= "." MemberAccess
                      | ".[" GenericArgListOpt "]"
                      | ".{" FieldInitListOpt "}"
                      | "(" ArgListOpt ")"
                      | "[" Expr "]"
                      | "?"

PrimaryExpr         ::= INT_LIT
                      | FLOAT_LIT
                      | STRING_LIT
                      | CHAR_LIT
                      | "true"
                      | "false"
                      | "_?"
                      | "soa" IDENT
                      | IDENT
                      | ParenOrTupleExpr
                      | ArrayLit
                      | ClosureExpr
                      | MatchExpr
                      | UnsafeExpr
                      | DebugTraceExpr

ParenOrTupleExpr    ::= "(" ParenExprBody ")"
ParenExprBody       ::= Expr ParenExprTail | ε
ParenExprTail       ::= "," TupleExprListOpt | ε
TupleExprListOpt    ::= Expr TupleExprMore | ε
TupleExprMore       ::= "," TupleExprListOpt | ε

ArrayLit            ::= "[" ArrayLitBody "]"
ArrayLitBody        ::= Expr ArrayLitTail | ε
ArrayLitTail        ::= ";" Expr
                      | "," ArrayElemListOpt
                      | ε
ArrayElemListOpt    ::= Expr ArrayElemMore | ε
ArrayElemMore       ::= "," ArrayElemListOpt | ε

ClosureExpr         ::= "|" ClosureParamListOpt "|" EffectClauseOpt RetTypeOpt Block
ClosureParamListOpt ::= ClosureParam ClosureParamMore | ε
ClosureParamMore    ::= "," ClosureParamListOpt | ε
ClosureParam        ::= ParamModeOpt IDENT ParamTypeOpt

MatchExpr           ::= "match" Expr "{" MatchArmList "}"
MatchArmList        ::= StmtSep MatchArmList
                      | MatchArm MatchArmTail
                      | ε
MatchArmTail        ::= "," MatchArmList
                      | StmtSep MatchArmList
                      | ε
MatchArm            ::= Pattern MatchGuardOpt "=>" MatchBody
MatchGuardOpt       ::= "if" Expr | ε
MatchBody           ::= Block | ReturnStmt | BreakStmt | ContinueStmt | Expr

UnsafeExpr          ::= "unsafe" Block
DebugTraceExpr      ::= "debug_trace!" "(" ArgListOpt ")"

ArgListOpt          ::= Arg ArgMore | ε
ArgMore             ::= "," ArgListOpt | ε
Arg                 ::= "mut" MutArgTail
                      | "move" Expr
                      | Expr
MutArgTail          ::= "[" IdentList1 "]" ClosureExpr
                      | PlaceExpr

FieldInitListOpt    ::= ".." Expr
                      | FieldInit FieldInitMore
                      | ε
FieldInitMore       ::= "," FieldInitListOpt | ε
FieldInit           ::= IDENT FieldInitValOpt
FieldInitValOpt     ::= ":" Expr | ε
```

---

## 5. Static & Runtime Semantics

### 5.1 Type System, Layouts & Nominal Polymorphism

#### Primitives, Vector/Matrix Conventions & Endianness
- **Exact widths only:** `i8`/`u8` (1B), `i16`/`u16` (2B), `i32`/`u32` (4B), `i64`/`u64` (8B), `f16` (IEEE-754 binary16, 2B), `f32` (4B), `f64` (8B), `bool` (1B, valid bit patterns strictly `0x00` or `0x01`), `char` (4B Unicode scalar `0..=0x10FFFF` excluding surrogates), `usize`/`isize` (pointer width: 4B on `wasm32`, 8B on 64-bit targets).
- **`usize`/`isize` restriction:** Strictly for indexing, lengths, and pointer offsets; **forbidden** inside `@layout(packed)` and `@layout(gpu)` structs (`E0503`), and never implicitly coerced to/from `u32`/`u64`.
- **Endian-tagged wire scalars (`le_*` / `be_*`):** Zero-cost pass-through on matching-endian CPUs, automatic byte-swap (`bswap`/`rev`) on opposite-endian CPUs; read/written via `.get()` / `le_u32.from(val)`.
- **Built-in game math:**
  - `vec2` (size 8B, align 8), `vec3` (size 12B, align 4 in default/C layout; **size 12B, align 16** in `@layout(gpu)` — matching WGSL/`std430`, where a following scalar packs at offset 12 while array stride and trailing struct size round to 16B), `vec4` (size 16B, align 16), `quat` (size 16B, align 16, `(x, y, z, w)`). Integer vectors `ivec2..4`, `uvec2..4` share identical sizes/alignments.
  - `mat4` is **column-major** (4 columns of `vec4`, 64B, align 16) across both CPU and GPU (matching WGSL, SPIR-V, GLSL, and Metal).
  - Swizzling: `.x/.y/.z/.w` and `.r/.g/.b/.a` support 1-to-4-lane read swizzles (`v.xyz`, `v.zyx`) and non-duplicate write swizzles (`v.xy = other`).
  - Portable SIMD: `simd[T, N]` (`T` in `{f32, f64, i8, i16, i32, i64, u8, u16, u32, u64}`, `N` in `{2, 4, 8, 16}`) and `mask[N]`, supporting elementwise arithmetic, `fma`, compile-time-constant `shuffle`, `select(mask, a, b)`, and `reduce_add_ordered` (deterministic balanced binary tree) vs `reduce_add_fast` (allowed only in `@fp(fast)`).

#### Struct Memory Layout Modes
| Attribute | Field Ordering | Padding & Alignment | Allowed Uses |
| :--- | :--- | :--- | :--- |
| *(default)* | Compiler may reorder fields to minimize padding (deterministic per compiler version) | Natural alignment | Internal LngN data (never raw FFI/wire/GPU) |
| `@layout(c)` | Exact source declaration order | Target C11 ABI natural alignment | `extern "C"` FFI, `cxx-bridge` |
| `@layout(packed)` | Exact source declaration order | **Zero** internal padding (align 1); compiler emits safe unaligned loads/stores (`memcpy`/unaligned ISA ops); forbids `usize`/`isize` & `Atomic[T]` | Network packets, binary file headers |
| `@layout(gpu)` | Exact source declaration order | Strict WGSL / Vulkan `std430` rules (`f32`/`i32`/`u32` size 4 align 4; `vec2` 8/8; `vec3` **size 12, align 16**; `vec4`/`quat`/`mat4` align 16; array stride `round_up(size(T), align(T))`; struct size `round_up(end, max_align)`). When bound as `@uniform`, additionally enforces 16-byte array-element stride and 16-byte nested-struct alignment. **Stage-0 Legal Field Whitelist:** strictly `{ f32, i32, u32, f16 (requires @gpu_cap(f16)), vec2..4, ivec2..4, uvec2..4, quat, mat4, [T; N], nested @layout(gpu) structs }` — rejects `f64`, 8/16/64-bit ints, `le_*`/`be_*`, `bool`, `usize`/`isize`, `Ptr`/`MutPtr`, `Handle`, `String`, owning containers (`E0503`). Emits `E0504` on implicit `vec3`/uniform padding traps (suggesting `vec4` packing or explicit `_pad: u32`). | Shared CPU/GPU uniform & storage buffers |

- **Zero padding leakage, structural equality & definite init:** All `struct` and `enum` types whose fields/payloads support `Eq` automatically support per-field structural `==` and `!=` in Core v1 (never raw `memcmp` across padding bytes; custom `impl Eq` may override). Float `==` follows IEEE-754 (`NaN != NaN`; use `.bit_eq(other)` for canonicalized bit equality). All variables MUST be definitely initialized before read (`E0305`).
- **Struct defaults, `const` step limit & C-enum discriminants:** Omitting a field with a declared default in `Type.{ ... }` populates that default; omitting a field without a default is a compile error (`E0231`). Explicit `= Expr` enum discriminants are valid only on unit-only enums with constant integer expressions; `@layout(c)` enums fix tag width via `@tag(u8|u16|u32|i32)` (default `i32`). Compile-time `const` evaluation is strictly pure and bounded by `--max-const-steps=1_000_000` (`E0270`).

#### Local Bidirectional Typing, Control-Flow Values, Copy vs. Move & Nominal Interfaces
- **Explicit signatures, local inference:** Every `fn` parameter (except receiver `self`), `fn` return type (omitted = `unit`), `const`, and struct field MUST carry an explicit type. `let` bindings infer locally from their initializer or contextual target type. No global Hindley-Milner unification.
- **Explicit `fn` returns, expression blocks, `guard`, `defer` & `?`:**
  - Non-`unit` `fn` bodies MUST terminate every control-flow path with explicit `return expr` (or diverging `loop`/`trap`), keeping function exit points unmistakable during human audits.
  - `if`/`match`/closure blocks evaluate to their final value expression (`ImpliesExpr` without `AssignOp`, `IfExpr`, `MatchExpr`, or `UnsafeExpr`), or `unit` (`()`) if none.
  - The `else` block of `guard ... else { ... }` MUST diverge (`return`, `break`, `continue`, or `trap`; `E0260` otherwise).
  - `defer { ... }` blocks MUST NOT contain `return`, `break`, `continue`, or `?` (`E0261`).
  - Postfix `?` unwraps `Option.Some(v)` / `Result.Ok(v)` or early-returns `Option.None` / `Result.Err(e)` matching the enclosing function's exact return type (zero implicit `From` conversions; convert explicitly with `.map_err(...)`). On early return, `?` deterministically executes in exact order: (1) enclosing `defer` blocks (LIFO), (2) inner `arena` resets & local RAII drops (LIFO), (3) `ensures` postconditions (with `result` bound to the returned `Option.None` / `Result.Err(e)`).
- **Zero implicit coercions:** Numeric conversions are strictly explicit methods:
  - **Integer-to-integer:** `.to_<I>_checked() -> Option[<I>]`, `.to_<I>_sat() -> <I>`, `.to_<I>_trunc() -> <I>` (wrapping/sign-reinterpreting narrowing — **integer-to-integer ONLY**), or lossless widening (`.to_i64()`, `.to_u64()`).
  - **Float-to-integer:** ONLY `.to_<I>_sat() -> <I>` (saturating with `NaN -> 0`) and `.to_<I>_checked() -> Option[<I>]` (`.to_<I>_trunc()` does NOT exist on floats — zero float-to-int UB!).
  - **Int/float-to-float:** `.to_f32_lossy()`, `.to_f64()`. Untyped numeric literals adopt their contextual type (`let x: f32 = 1.0`, `let n: u64 = 0`).
- **Auto-views (the ONLY implicit projection):** Borrowing an immutable `Array[T]`, `[T; N]`, `FixedArray[T, N]`, or `TempList[T]` where a parameter expects `Slice[T]` (or a mutable one with call-site `mut` where a parameter expects `mut x: Slice[T]`) projects seamlessly as a zero-cost `(ptr, len)` slice view; `StaticStr` and `String` project similarly to `Str`.
- **`copy` vs. Owned Affine Values:**
  - Implicitly `copy`: all scalar primitives, `le_*`/`be_*`, `vec*`/`ivec*`/`uvec*`/`mat4`/`quat`/`simd`/`mask`, `Handle[T]`, `StaticStr`, `Ptr[T]`, `MutPtr[T]`, `FnPtr[Sig]`, `FnHandle[Sig]`, `Allocator`, `SlabRef[T]`, and tuples/fixed arrays of `copy` types up to `64` bytes. (Note: bare `fn(...) / E -> Ret` is **NOT** `copy` or storable — it is a 2nd-class borrowed callable; storable non-capturing pointers use `FnPtr[Sig]` or `FnHandle[Sig]`.)
  - Structs/enums whose fields are all `copy` and `sizeof <= 64` bytes may opt into `@copy`; otherwise ALL structs, `Array[T]`, `Pool[T]`, `String`, `OrderedMap[K, V]`, `ArenaBacking`, and `SnapshotSlab[BYTES]` are **affine move-only** (deep duplication requires explicit `.clone(mut alloc)`).
- **Nominal Interfaces, Method Resolution & Coherence:**
  - Interfaces declare method signatures (with optional contracts and default bodies) and associated types (`type Item`).
  - `impl` blocks are statically monomorphized (with `--max-generic-instances=4096` loop guard). No ad-hoc function overloading, no ADL, no inheritance.
  - **Method resolution:** `x.m(args)` resolves first to an inherent `impl` on `T`, then to an in-scope imported `interface` implemented by `T`; ambiguous multi-interface matches fail (`E0242`), resolved via explicit `InterfaceName.m(x, args)`.
  - **Orphan & Overlap Rule:** An `impl Interface for Type` MUST reside in the module defining either `Interface` or `Type`; overlapping `impl`s are a compile error (`E0240`).
- **Modules, Visibility & DAG Imports:** One `.lngn` file = one module (zero header files). Cyclic imports between modules in a package are rejected (`E0130`). `pub` controls module exports and `pub import` re-exports explicitly; attaching `pub` to `impl`, `test`, `fuzz`, or an `extern "C" { ... }` block is rejected (`E0115`; visibility on extern blocks belongs on each inner `ExternItem`, while standalone `pub extern "C" fn ...` is valid).

### 5.2 Memory Model, Borrows, Arenas, Pools & Snapshots

#### Mutable Value Semantics (MVS), `Allocator` Lifetime & Parameter Passing Modes
Every owned value has a single lexical owner and drops deterministically in reverse declaration order at scope exit (`defer` blocks execute LIFO immediately before local drops).
- **`Allocator` & `ArenaBacking` Model:** `Allocator` is a `copy` fat-pointer handle `(ctx: MutPtr[u8], vtable: Ptr[AllocVTable])` referring to the OS allocator (`std.mem.system_alloc()`) or an engine-scoped level/frame allocator that outlives all containers constructed from it. Owning heap containers (`Array[T]`, `Pool[T]`, `String`, `OrderedMap[K, V]`, `ArenaBacking`) store a copy of their `Allocator` handle at construction (`Array.[T].new(mut alloc)`, `ArenaBacking.new(mut alloc, bytes)`) so RAII `drop` frees deterministically without extra drop parameters, while any growing/allocating operation still requires `/ alloc`.

| Declaration Mode | Call-Site Syntax | Semantics | Aliasing / LLVM Attribute |
| :--- | :--- | :--- | :--- |
| `x: T` *(default)* | `foo(x)` | Immutable borrow (passed by register if `copy`, by `const` ptr otherwise) | Aliasable read-only (`readonly`) |
| `mut x: T` | `foo(mut place)` | Exclusive mutable borrow; `place` MUST be mutable (`let mut` or `mut` param) | **Strictly exclusive (`noalias`)** |
| `move x: T` | `foo(move expr)` | Consuming ownership transfer (invalidates source binding for non-`copy`; copies for `copy`) | Unlocks region-isolated cross-thread transfer |

- **Method receivers (`impl`):** `self` (immutable borrow), `mut self` (exclusive mutable borrow; requires mutable receiver binding `let mut x` / `mut x`), `move self` (consumes receiver). Calling a method with additional `mut` parameters MUST write `mut` at those argument call sites (`world.step(mut scratch, dt)`).
- **Mutable Slice Parameter Rule (`E0311`):** `mut x: Slice[T]` / `mut x: soa Slice[T]` is the canonical mutable-slice parameter syntax (requiring call-site `mut` and granting element mutability), whereas `MutSlice[T]` / `soa MutSlice[T]` is the mutable-view type for returns and locals (`split_at_mut`, `mut pool.pos`) and **cannot** be declared as a bare non-`mut` parameter (`fn f(xs: MutSlice[T])` without `mut` is rejected `E0311`, preventing call-site `mut` bypass).
- **Disjoint Field & `soa` Column Borrowing:** The intraprocedural borrow checker tracks access paths (`PlaceExpr` prefixes: `root.field1.field2`). Passing `mut s.a` and `mut s.b` (or `mut world.pos` and `world.vel` on an `soa` container) simultaneously is **valid** whenever neither path is a prefix of the other! Passing two dynamic indices of the same slice (`mut arr[i]`, `mut arr[j]`) is rejected (`E0312`, because both normalize to prefix `arr[*]`); developers use `arr.swap(i, j)` or `arr.split_at_mut(mid) -> (MutSlice[T], MutSlice[T])`.

#### Complete Second-Class (Non-Storable) Type System (Zero `'a` Lifetimes)
The following built-in types are **Second-Class (Non-Storable)**:
- **Borrowed views & projections:** `Slice[T]`, `MutSlice[T]`, `soa Slice[T]`, `soa MutSlice[T]`, `Str`, `Ref[T]`, `MutRef[T]`.
- **Arena & scratch types:** `Arena`, `TempSlice[T]`, `TempList[T]`.
- **Borrowed callables (closures):** `fn(Params) / E -> Ret` (immutable `f: fn(...)` accepts named functions & read-only closures; mutable `mut f: fn(...)` accepts `mut[...]` capturing closures, read-only closures, and named functions).
- **Transient wrappers:** `Option[S]`, `Result[S, E]`, and tuples `(S, ...)` containing any Second-Class type `S` (inheriting non-storability and the constituent `RegionId`).

Four hard static rules guarantee 100% temporal memory safety with **zero `'a` annotations**:
1. **Rule 1 — Non-Storability (`T: Storable` Default Bound):** Every generic type parameter `T` implicitly requires `T: Storable`. No `struct` field, user `enum` payload, `Array`, `Pool`, `FixedArray`, `FixedPool`, `OrderedMap`, `TempSlice`, `TempList`, or `const` may have a Second-Class type (`E0340`). Moving out of a `Ref[T]`, `MutRef[T]`, or `for [mut] elem in slice` element is strictly forbidden (`E0315`; use `pool.remove(h)` or `swap(mut a, mut b)`).
2. **Rule 2 — Strict `RegionId` Partial Order (Lexical + Cross-Parameter Escape Prevention):** Every binding and expression of a Second-Class type carries a compiler-internal `RegionId` drawn from the strict partial order:
   `Block(inner) < Block(outer) < Param(i) < Static`
   where distinct parameter regions **`Param(i)` and `Param(j)` (`i != j`) are incomparable** (neither `>=` the other!). Every assignment `dst = src` (and return `return src`) of a Second-Class value MUST satisfy **`RegionId(src) >= RegionId(dst)`** (`E0342` otherwise).
   - Blocks escaping an inner local or `arena` block into an outer binding (`Block(inner) < Block(outer)`).
   - Blocks cross-parameter UAF overwrites such as `fn bad(mut out: TempSlice[i32], mut a: Arena) { out = a.slice.[i32](4) }` or `fn bad2(mut out: Slice[i32], src: Slice[i32]) { out = src }` (`Param(1)` is incomparable with `Param(0)` -> `E0342`!).
   - Permits safe in-place re-slicing (`out = out[1..]`, `Param(0) >= Param(0)`), element writes (`out[0] = v`), `out.push(v)`, and assigning `StaticStr` (`Static >= Param(i)`).
3. **Rule 3 — Single-Source Return Rule (0 / 1 / >=2 Candidate Sources):**
   - **0 candidate sources:** A function with 0 `Arena` or borrowed-source parameters returning a Second-Class view may return ONLY values with `RegionId::Static` (e.g., `fn empty() / pure -> Str { return "" }` or `Slice.[T].empty()`). Returning any local borrow fails `E0342`.
   - **1 candidate source:**
     - Returning `TempSlice[T]` or `TempList[T]` (or `Option`/`Result`/tuple thereof) requires **exactly one** `mut _: Arena` parameter (and never allocating from a local `arena` block). At the call site, the returned value inherits the `RegionId` of the caller's passed `Arena`.
     - Returning a borrowed view (`Slice[T]`, `MutSlice[T]`, `soa Slice[T]`, `soa MutSlice[T]`, `Str`, `Ref[T]`, `MutRef[T]`, or `Option`/`Result`/tuple thereof) requires **exactly one** candidate borrowed-source parameter — **explicitly counting every `Arena` parameter as a candidate source** (preventing a `TempList.as_slice()` from masquerading under another parameter!). At the call site, the returned view inherits that source argument's `RegionId` and keeps it borrowed.
   - **`>= 2` candidate sources:** Cannot return a `Temp*` or borrowed view (`E0341`: write into a caller-provided `mut TempList[T]` or return a `Range[usize]`).
4. **Rule 4 — Borrow Exclusivity & `TempList` Non-Aliasing vs. `Arena`:**
   - While a `Slice[T]`/`Str`/`Ref[T]` derived from `owner` is live (from creation until its last lexical use in its enclosing block), `owner` cannot be mutated or moved (or accessed at all while a `MutSlice[T]`/`MutRef[T]` is live). Non-escaping closures inherit the minimum `RegionId` of their captured bindings and enforce capture exclusivity (`mut[total]` prevents simultaneously passing `mut total` to the same call).
   - **`TempList[T]` & `TempSlice[T]` vs. `Arena`:** `scratch.list.[T](cap)` and `scratch.slice.[T](len)` bump-allocate a **fixed-capacity contiguous buffer** from `scratch` up front (`TempList[T]` never reallocates past `cap`; `.push(v)` traps on capacity overflow, `.try_push(v) -> bool` is fallible). Because each `Temp*` owns a disjoint pre-carved buffer slice, **multiple `TempList`/`TempSlice` values from the same `Arena` coexist without aliasing `scratch`'s bump cursor**; each holds a shared region dependency `RegionId(scratch)` preventing `scratch`'s `arena` block from exiting/resetting early, while allowing further `scratch.list(...)`/`scratch.slice(...)` allocations in the same scope. Calling `temp_list.as_slice()` borrows `temp_list` under Rule 4 AND inherits `RegionId(scratch)`.

```lngn
// Example: zero-'a' second-class Arena + Pool/Handle + Ref/MutRef + explicit mut[total_hp] closure
hot module gameplay.combat

@hot_state
pub struct Enemy {
    pub pos: vec3 = vec3.ZERO
    @formerly("health")
    pub hp: f32 = 100.0
    pub on_death: FnHandle[fn(Handle[Enemy]) / pure]
    invariant @human_spec: self.hp >= 0.0
}

impl Enemy {
    pub fn apply_damage(mut self, dmg: f32) / pure {
        self.hp = max_num(0.0, self.hp - dmg)
    }
}

pub fn chain_lightning(
    mut enemies: Pool[Enemy],
    initial: Handle[Enemy],
    mut scratch: Arena,
) / pure -> TempList[Handle[Enemy]] {
    let mut visited: TempList[Handle[Enemy]] = scratch.list.[Handle[Enemy]](8)
    let mut cur = initial
    for _ in 0..5 {
        let mut hit_pos = vec3.ZERO
        if let Option.Some(mut target) = enemies.get_mut(cur) {
            target.apply_damage(25.0)
            hit_pos = target.pos
        } else {
            break // exclusive MutRef borrow of `enemies` ends immediately here
        }
        visited.push(cur)
        let mut total_hp = 0.0
        for_each(visited.as_slice(), mut[total_hp] |h| {
            if let Option.Some(e) = enemies.get(h) {
                total_hp += e.hp
            }
        })
        guard let Option.Some(next) = find_next(enemies, hit_pos, visited.as_slice()) else {
            break
        }
        cur = next
    }
    return visited // valid: single `mut scratch: Arena` param -> bound to caller's arena
}
```

#### Generational `Pool[T]`, `Handle[T]`, `soa` Storage, `@snapshot` & `hot module`
- **`Handle[T]` 64-Bit Layout:** Packed `u64` (`index: u32` in bits `0..32`, `gen: u32` in bits `32..64`). `gen == 0` is reserved as invalid (`Handle.INVALID`). Despawning increments slot generation; a slot whose generation reaches `u32.MAX` is permanently retired (absolute ABA safety).
- **`Pool[T]` Operations:** `insert(mut self, move val: T) / alloc -> Handle[T]`, `remove(mut self, h: Handle[T]) / pure -> Option[T]`, `get(self, h: Handle[T]) / pure -> Option[Ref[T]]` (2nd-class read-only projection, zero clone even for move-only `T`), `get_mut(mut self, h: Handle[T]) / pure -> Option[MutRef[T]]` (2nd-class exclusive mutable projection; binding a `MutRef[T]` in `if let`/`guard let`/`match` requires `mut` on the bound identifier, e.g. `Option.Some(mut target)`).
- **First-Class `soa` Storage:** `soa Array[T]`, `soa Pool[T]`, `soa FixedPool[T, N]`, `soa Slice[T]`, and `soa MutSlice[T]` require `T` to be a concrete `struct` with `Storable` fields (`E0280` for primitives/enums). `PrimaryExpr ::= "soa" IDENT` is valid exclusively for `Array`, `Pool`, or `FixedPool` followed by `.[...]` and a static constructor (`soa Array.[Particle].new(mut alloc)`).
  - `soa Pool[T]` stores live elements in packed dense SoA columns indexed via an internal `Handle.index -> dense_idx` indirection table (swap-remove updates 1 indirection entry in O(1)), guaranteeing that column projections (`pool.pos -> Slice[vec3]`, `mut pool.pos -> MutSlice[vec3]`) are ALWAYS 100% contiguous dense arrays of live elements with zero dead holes.
  - Struct fields annotated `@soa_split` (e.g. `@soa_split pos: vec3`) split further into contiguous `.pos.x`, `.pos.y`, `.pos.z` columns. Column starts automatically apply **4 KiB power-of-two cache-set staggering** (e.g., padding 4,096 B columns to 4,224 B to avoid L1 set thrashing).
  - Element-wise iteration `for mut b in ps` and `par_for mut b in ps` over `soa MutSlice[T]` yield a disjoint per-element mutable proxy `b` whose field accesses (`b.pos`, `b.vel`) lower directly to indexed column loads/stores (`ps.pos[i]`, `ps.vel[i]`) with zero AoS copy.
  - *Vectorized indirect gathers:* Sequential loops (`0..ps.len()`) hoist slice bounds checks automatically; data-dependent indirect gathers (`table[indices[i]]`) retain bounds checks unless using bounded index types, explicit power-of-two masking (`table[idx & mask]`), or an explicitly audited `/ unsafe` `@unchecked { ... }` block.
- **`@snapshot` Pointer-Free Verification:** A `struct` marked `@snapshot` is transitively verified by the compiler to contain **zero raw pointers (`Ptr`/`MutPtr`), zero heap-backed containers (`Array`, `Pool`, `String`, `OrderedMap`, `ArenaBacking`), zero GPU/OS handles, and zero `FnPtr`/`FnHandle`s** (`E0620`). Allowed variable-size state inside `@snapshot` MUST use inline `FixedArray[T, N]`, `FixedPool[T, N]`, `soa FixedPool[T, N]`, or an inline **`SnapshotSlab[const BYTES: usize]`** (fixed `[u8; BYTES]` backing array addressed by `copy` `u32` byte-offset `SlabRef[T]` handles). The compiler zero-initializes all internal alignment padding bytes of `@snapshot` structs on construction so flat `memcpy` (`< 0.1 ms` for `<= 1–2 MB`) and SHA-256 hashing are 100% deterministic (larger 10–100+ MB worlds layer OS write-watch / chunked dirty-bitset deltas).
- **`hot module`, `@hot_state` & `FnHandle` Rules:** Storing `FnPtr[Sig]` inside `@hot_state` is a compile error (`E0610`); use `FnHandle[Sig]` created via `FnHandle.of(mod_fn)` (accepting only named module-level `fn` items) and invoked via `h.call(args)`. In `debug`/`gamedev`, the runtime swaps reloaded modules at a frame-boundary quiescent point: identical layout hash -> `0 ms` in-place handoff; added/removed/reordered/renamed (`@formerly("old")`) fields -> field-by-name migration (transient 2x buffer memory during copy); incompatible field type change -> deterministic default reset + console warning; calling a `FnHandle` whose target function was deleted during a reload traps cleanly with a named diagnostic (`"FnHandle target removed in reload"`). Stripped to 0 bytes (and `FnHandle` lowered to direct static calls / `FnPtr`) in `release_*`.

### 5.3 Zero-UB Numeric Semantics, Floating-Point Determinism & Atomics

#### Cross-ISA Total Arithmetic Semantics (Zero Hardware UB)
| Operation | `x86_64` / `ARM64` / `RISC-V` / `WASM` Guaranteed LngN Behavior |
| :--- | :--- |
| Standard `+`, `-`, `*` on ints | Trap on overflow in `debug`/`gamedev`/`release_safe`; **defined two's-complement wrap** in `release_fast`. Never UB. |
| Wrapping `+%`, `-%`, `*%` | Defined two's-complement wrap in **all** profiles (C11 emitted via unsigned casts; WGSL/Naga preserves wrap on MSL/DXIL). |
| Saturating `+\|`, `-\|`, `*\|` | Clamp to `[T.MIN, T.MAX]` in **all** profiles. |
| Division `/` & Remainder `%` | Deterministic trap on `divisor == 0` OR `T.MIN / -1` in **all** profiles (1-instruction `cbz` guard on ARM64/RISC-V unless divisor is `NonZero[T]` or non-zero constant). |
| Bit Shifts `<<`, `>>` | Mask shift count modulo exact bitwidth (`count & (T.BITS - 1)`) in **all** profiles; signed `>>` is arithmetic sign-extending; explicit `.shl_checked(n)` / `.shr_checked(n)` return `Option[T]`. |
| Float -> Int `.to_<I>_sat()` | Saturating clamp to `[MIN, MAX]` with **`NaN -> 0`** in **all** profiles (matching ARM64 `fcvtzs` & WASM `trunc_sat`; explicit `NaN` fixup emitted on RISC-V `fcvt.w.s` & x86 `cvttss2si`). `.to_<I>_checked()` returns `Option[<I>]`. (No `.to_<I>_trunc()` on floats.) |
| `@layout(packed)` field access | Always safe unaligned load/store; taking a raw aligned pointer to a packed field is a compile error (`E0505`). |

#### Floating-Point Determinism (`@fp(strict)` vs `@fp(fast)`) & `@deterministic`
- **Default `@fp(strict)`:** IEEE-754 `FE_TONEAREST`, subnormals preserved, no auto-FMA, no reassociation, no reciprocal approximations, no `crtfastmath`. Explicit `fma(a, b, c)` is exact IEEE-754 single-rounding FMA. `min_num`/`max_num` (IEEE-754-2019 `minimumNumber`/`maximumNumber`) and `min_nan`/`max_nan` (NaN-propagating) compile identically across all 4 ISAs. Bitcasting (`f32.to_bits()`) canonicalizes any NaN to quiet canonical NaN (`0x7FC0_0000` / `0x7FF8_0000_0000_0000`) inside `@fp(strict)`.
- **Built-in Correctly-Rounded `std.math`:** Ships CORE-MATH / LLVM-libc algorithms (`<= 0.5 ULP` correctly rounded) for `sin`, `cos`, `tan`, `asin`, `acos`, `atan2`, `exp`, `log`, `pow`, `cbrt`, `hypot`. All univariate `f32`/`f64` functions have bounded worst-case rounding paths (ARITH 2026); bivariate `f64` functions (`pow`, `atan2`, `hypot`) guarantee identical bit-exact results via multi-precision Ziv fallback paths. `std.math.fast` is available inside `@fp(fast)` scopes and `@gpu` kernels.
- **`@deterministic` Transitive Closure:** Bans `@fp(fast)`, `/ io`, `/ gpu`, `/ unsafe`, pointer-to-int casts, and unordered map iteration across the entire transitive call graph. Calls through generic bounds, `interface` methods, `FnPtr`, or `FnHandle` inside `@deterministic` MUST target `@deterministic`-verified implementations (verified at monomorphization for generics/interfaces; indirect unverified `FnPtr`/`FnHandle` calls fail `E0425`).
- **`@fp_guard` on `extern "C"`:** Verifies and restores default `MXCSR`/`FPCR` rounding and subnormal flags immediately after returning from third-party C/C++ middleware (~2–5 ns).

#### Atomics & Concurrency
- `std.sync.Atomic[T]` (`T` in `{bool, i32, u32, i64, u64, usize}`) requires an explicit `Ordering` variant (`Ordering.Relaxed`, `Ordering.Acquire`, `Ordering.Release`, `Ordering.AcqRel`, or `Ordering.SeqCst`) on every `load`, `store`, `fetch_add`, and `compare_exchange`.
- `par_for` splits `Slice[T]`, `MutSlice[T]`, `soa Slice[T]`, `soa MutSlice[T]`, `zip(...)`, or `Range[usize]` across the runtime job pool (falling back cleanly to sequential execution on single-threaded COOP/COEP-free `wasm32`). Static checks:
  1. `par_for` body CANNOT capture outer `mut` locals, `mut` parameters, or an outer `mut scratch: Arena` (`E0430`); mutate disjoint elements via `par_for mut elem in slice` / `par_for (mut a, b) in zip(mut dst, src)`, use per-worker scratch arenas, and perform deterministic reductions via `std.parallel.par_reduce` (which accepts a read-only `fn(T) / pure -> Acc` mapper and `fn(Acc, Acc) / pure -> Acc` combiner).
  2. `par_for` body forbids `break`, `return`, and `?` (`E0431`; intra-iteration `continue` skips the current element cleanly).

### 5.4 4-Bit Capability Effect System, Closures & Executable Contracts

#### 4-Bit Capability Lattice
Every function, closure, and function type carries a static 4-bit external capability mask:

| Bit | Name | Capability Granted |
| :---: | :--- | :--- |
| `0b0000` | `pure` *(default when omitted)* | Zero external capabilities (no heap alloc, no I/O, no GPU dispatch, no `unsafe`). |
| `0b0001` | `alloc` | Heap allocation/reallocation/free (`Allocator`, `ArenaBacking.new`, growing `Array`/`Pool`/`String`, heap-backed `arena s(mut alloc, bytes)`). |
| `0b0010` | `io` | Filesystem, network, clocks, OS RNG, stdout/stderr, OS threads/syscalls. |
| `0b0100` | `gpu` | GPU kernel execution domain (`@gpu` shaders & GPU intrinsics; statically incompatible with `alloc`, `io`, and `unsafe` inside `@gpu` kernels). |
| `0b1000` | `unsafe` | Raw `Ptr`/`MutPtr` deref/arithmetic, `extern "C"` calls, `unsafe { ... }` blocks, **`@unchecked { ... }` bounds-check bypass**, unchecked transmutes, and `Pool.get_unchecked`. |

- **Subset Rule (O(1) bitmask check):** A function with mask `C` may call a callee with mask `K` iff `(C & K) == K` (`E0412` on violation, emitting the full causal call chain). `@unchecked { ... }` requires either an enclosing `/ unsafe` signature or an enclosing `unsafe { ... }` block (`E0412`).
- **Single-Level Effect Polymorphism:** Generic functions declare `effect E` in `[...]` (e.g., `fn map[T, U, effect E](xs: Slice[T], f: fn(T) / E -> U, mut a: Allocator) / alloc + E -> Array[U]`, `fn for_each[T, effect E](xs: Slice[T], mut f: fn(T) / E) / E`). Monomorphized/checked with zero monad wrappers and zero runtime cost.
- **Orthogonal Purity Tiers:**
  - **Locally Pure (`/ pure` + `mut` params or `mut[...]` captures):** Mutates ONLY explicitly passed `mut` arguments/captures. Safe in deterministic physics, rollback netcode, and `par_for` disjoint chunks.
  - **Strictly Pure (`/ pure` + zero `mut` params + zero `mut[...]` captures):** Referentially transparent. **Mandatory** for `requires`, `ensures`, `invariant`, and `const` evaluation (`E0702`).
- **Dev-Only Tracing Escape Hatch:** `debug_trace!(...)` is legal inside `/ pure` and `/ gpu` (emulated on CPU) without adding `io`; it compiles to **0 instructions** in `release_safe`/`release_fast` (arguments not evaluated) and is flagged by `lngn audit --check-traces`.
- **Non-Escaping Closures & Borrowed Callable Types:**
  - Bare `fn(Params) / E -> Ret` is a **Second-Class (Non-Storable)** borrowed callable type (zero heap allocation).
  - Immutable `f: fn(...)` accepts named functions and read-only closures (`|x| { ... }`); mutable `mut f: fn(...)` also accepts `mut[a, b] |x| { ... }` closures (and local `mut cb` bindings). Any outer local mutated inside a closure MUST be named explicitly in `mut[...]` (`E0320`), ensuring instant call-site mutation visibility.
  - Storable non-capturing function pointers use `FnPtr[fn(...) / E -> Ret]` (banned in `@hot_state` `E0610`) or `FnHandle[fn(...) / E -> Ret]`.

#### Executable Contracts & Anti-Overconfidence Protocol
- **`requires [ @human_spec: ] <bool_expr>`:** Checked at function entry (caller obligation).
- **`ensures [ @human_spec: ] <bool_expr>`:** Checked at every return exit (including `?` early returns); may reference `result` (bound to the return value; type `unit` on `unit` functions) and `old(expr)` (MUST have a `Storable` + `copy` type; may reference ONLY function parameters and `self` — NEVER `result`, local variables, or `forall`/`exists` bound variables, and never nested `old(old(...))`, `E0703`; evaluated once at entry immediately after `requires` passes; warns `W0705` if `sizeof > 256` bytes).
- **Interface Contract Inheritance:** Every `impl Interface for Type` method automatically inherits all `requires` and `ensures` clauses declared on the `interface` method (implementations may strengthen `ensures` but CANNOT add stricter `requires` or weaken `ensures`, preserving Liskov substitutability).
- **`invariant [ @human_spec: ] <bool_expr>`:** Checked at struct construction, upon exit of any `mut self` method, and upon release of a `MutRef[T]` borrow within the struct's defining module. To prevent invariant bypasses, **all fields of an invariant-bearing struct are read-only outside its defining module** (`E0706` on external direct field writes; external callers mutate through `mut self` methods).
- **Quantifiers:** `forall x in slice_or_range: pred` and `exists x in slice_or_range: pred` evaluate as bounded loops in `debug`/`gamedev`/`test` and are stripped in `release_*` (never legal in `enforce` on hot paths without `@allow_linear_enforce`).
- **Anti-Overconfidence Workflow (Countering Kaufman et al., 2026):**
  1. `@human_spec:` tags human-owned contracts; AI tooling refuses to edit `@human_spec` lines without explicit human approval.
  2. `lngn diff --spec-only` isolates signature, effect, and contract diffs from implementation body diffs.
  3. `lngn test --fuzz` automatically fuzzes every `requires`/`ensures` function with boundary values (`0`, `-1`, `MIN`, `MAX`, `NaN`, `Inf`, empty slices) and outputs minimal counterexamples.
  4. `lngn audit --mutate <fn>` mutates body operators/bounds (`+`/`-`, `<`/`<=`) and reports survived mutants to expose vacuous or tautological AI assertions.

### 5.5 Unified CPU+GPU Subset (`@gpu`, `GpuMIR`, Address Spaces & Pipelines)

- **Kernel Stages & Parameters:** `@gpu(compute, workgroup: [X, Y, Z])`, `@gpu(vertex)`, `@gpu(fragment)` MUST declare `/ gpu` (forbidding `alloc`, `io`, and `unsafe`). Built-in stage inputs and push constants are annotated directly on parameters (`@builtin(global_id) id: uvec3`, `@builtin(vertex_id) vid: u32`, `@builtin(frag_coord) fc: vec4`, `@push_const pc: PushData`); shared workgroup memory is declared via `@workgroup let mut tile: [f32; 64] = [0.0; 64]` (or `@workgroup` parameter).
- **Static `GpuMIR` Verifier (Frontend — Rejects Before Codegen):**
  1. **No recursion** (static call-graph cycle check `E0510`), no dynamic allocation, no function pointers/closures, no `Pool`/`Handle`/`String`, and strictly Stage-0 whitelisted `@layout(gpu)` types.
  2. **Explicit Address Spaces:** `@uniform` (read-only uniform buffer), `@storage(read)` / `@storage(read_write)` (storage buffers), `@workgroup` (shared workgroup memory), `@push_const` (push constants), private locals.
  3. **Typed Resource Views & Bindings:** `@bind_group(set: N)` structs with `@binding(M)` fields are shared identically between CPU `cmd.bind(bindings)` and `@gpu` shader parameters. Inside `@gpu`: `GpuSlice[T]` supports `.len() / gpu -> u32` and `u32` indexing (`s[idx]`), fixed arrays `[T; N]` (including `@workgroup` tiles) also index by `u32` (`tile[id.x & 63u32]`), and `GpuRef[T]` represents a typed `@uniform` handle supporting direct field access (`b.camera.view_proj`) and `.get() -> T`.
  4. **Static Uniformity Analysis (WGSL/Bento Model):** `workgroup_barrier()`, `storage_barrier()`, subgroup ballots, and implicit-derivative texture `sample()` MUST execute in **statically uniform control flow** (`E0515`, identifying the exact divergent branch condition).
  5. **Structured CFG Only:** Natural loops and `if`/`match` trees only (trivially valid in WGSL, SPIR-V, MSL, and DXIL).
  6. **GPU Arithmetic & Trap Lowering (Hardware vs. CPU Emulation):** Because WGSL/SPIR-V lack hardware trap instructions, `GpuMIR -> WGSL/Naga` lowers: (a) `bounds.check` to WGSL/Naga safe index clamping / zero-read semantics (0 GPU OOB UB), (b) `idiv.trap` to total guarded division (`select(1, b, b != 0)`), and (c) integer overflow ops to defined two's-complement wrap (preserved across SPIR-V/MSL/DXIL by Naga; optional `--gpu-debug-traps` writes trap coordinates to a debug atomic buffer). Under `--cpu-gpu-emulate`, all `iadd.trap`/`idiv.trap`/`bounds.check`/`assert`/`enforce` trap deterministically on CPU! `@gpu` floats default to IEEE-754 precise math unless annotated `@fp(fast)` (avoiding CrossTL's 80,263-ULP MSL fast-math trap).
- **Host-Device Memory Views:** `GpuBuffer[T]`, `GpuUploadSlice[T]` (zero-copy direct write on unified-memory PS5/Switch/Apple Silicon; double/triple-buffered DMA staging on discrete PCIe GPUs; statically forbids CPU reads from write-combined upload buffers), and `GpuReadback[T]`.
- **Static Pipeline Manifests (`pipeline`) — Closed Core v1 Schema:**
  - **Compute pipeline fields:** `compute: <@gpu(compute) fn>`, `bind_groups: [BindStruct, ...]`, optional `push_const: Type`, optional `spec: StructLit`.
  - **Graphics pipeline fields:** `vertex: <@gpu(vertex) fn>`, `fragment: <@gpu(fragment) fn>`, `bind_groups: [BindStruct, ...]`, `targets: [TexFormat, ...]`, optional `push_const: Type`, `depth: DepthMode`, `blend: BlendMode`, `cull: CullMode`, `topology: Topology`, `spec: StructLit`.
  - Every `pipeline` declaration emits a deterministic JSON/binary Static Pipeline Manifest merged with the engine's asset-cooker catalog for async startup PSO warming.
- **CPU Emulation Unit Testing:** `lngn test --cpu-gpu-emulate` lowers `GpuMIR` to `CpuMIR` and executes workgroups sequentially on CPU with deterministic traps, barrier checks, and `debug_trace!` — letting Gemini unit-test GPU kernels with zero GPU driver required!
- **External Shader Interop:** `lngn shader-import <file.spv>` reflects legacy HLSL/Slang/MaterialX SPIR-V binaries into typed `@layout(gpu)` and `@bind_group` `.lngn` bindings.

### 5.6 C / C++ Interop & Portable Platform Entrypoints

- **Zero-Cost C99/C11 FFI:** `@layout(c)` structs + `extern "C"` blocks + `Ptr[T]`/`MutPtr[T]`. Raw `extern "C"` functions MUST declare `/ unsafe` (plus `/ alloc`/`io` if applicable); safe LngN modules wrap them in audited safe APIs. `lngn bindgen <header.h>` generates clean, idiomatic `.lngn` bindings.
- **Declarative C++ Interop (`lngn cxx-bridge`):** Consumes a small `.lngn.bridge` manifest naming target C++ types, methods, virtual callback interfaces, and preprocessor flags (e.g., `JPH_DOUBLE_PRECISION`), emitting: (a) a flat `extern "C"` `.cpp` shim with compile-time `static_assert(sizeof(...))` and `offsetof(...)` ABI assertions against real C++ headers, and (b) safe RAII LngN wrappers.
- **Portable App Entrypoint & WebAssembly:** Standard `std.app.App` interface (`init`, `tick(dt)`, `render`, `shutdown`) lowers to a native loop on Desktop/Consoles and `requestAnimationFrame` on `wasm32-webgpu` (zero Emscripten Asyncify bloat). Default `wasm32-webgpu` compiles `par_for` to a COOP/COEP-free single-threaded fallback (with heavy compute offloaded to WebGPU `@gpu` kernels); `--wasm-threads` opts into `SharedArrayBuffer` Worker pools.
- **Deterministic Crash Replay Dumps:** On any trap/contract failure inside a `@deterministic` module, the runtime writes a compact `.lngn-repro` bundle (initial `@snapshot` bytes + input ring buffer + symbolic stack trace + failing handle/index) for 1-command deterministic replay.

---

## 6. Compiler Architecture, MIR & AI-Native Tooling Protocol

### 6.1 Stage-0 Compiler Architecture (Disciplined DOD/Index-Arena Rust)

```text
.lngn source
  -> Lexer (UTF-8, NL suppression, E09xx foreign token detection)
  -> LL(1) Recursive-Descent Parser + Sealor (--partial / _?) -> Flat AST Arena (Vec<Node>, u32 IDs)
  -> Name/Module DAG Resolver + Type/Effect/Borrow/Arena/Snapshot Checker -> Flat HIR Arena
  -> Shared Canonical Data Layout Engine (default | c | packed | gpu)
  -> Dual-Dialect SSA MIR Lowering + Verifier:
       ├── CpuMIR ──> [Stage 0] Strict C11 Emitter (--emit-bundle for NDA consoles)
       │          ──> [Stage 0] Cranelift Native Backend (dev / gamedev / hot module)
       │          ──> [Stage 0] Direct WASM 2.0/3.0 Emitter (wasm-encoder)
       │          ──> [Stage 1] Direct LLVM 22+ Backend (--features llvm, -O3/LTO/SIMD)
       └── GpuMIR ──> [Stage 0] Validated WGSL Text -> Naga -> SPIR-V / MSL / HLSL / GLSL / WGSL + PSO Manifest
                  ──> [Stage 0] CpuMIR Lowering (CPU GPU-Kernel Emulation Harness)
                  ──> [Stage 2] Direct SPIR-V + Slang / DXC / PTX Bridge
```

- **Four Mandatory Compiler Implementation Rules:**
  1. **Zero `'a` lifetimes in AST/HIR/MIR:** All nodes, types, symbols, and MIR instructions live in flat `Vec<T>` arenas indexed by strongly typed `u32` newtypes (`NodeId(u32)`, `ExprId(u32)`, `TypeId(u32)`, `SymId(u32)`, `MirInstId(u32)`).
  2. **Zero procedural macros in core crates:** Hand-written CLI parser and deterministic JSON serializer keep clean compiler builds `< 10 s` and incremental rebuilds `~1–3 s`.
  3. **Lean workspace (3 crates, `< 25 KLOC` Stage-0 target):** `lngn-front` (lex/parse/check/query/MIR), `lngn-back` (C11/Cranelift/WGSL-Naga/WASM + feature-gated LLVM), `lngn-cli` (CLI/formatter/test-runner/fuzzer), linked with `lld`/`mold`.
  4. **Exhaustive match enforcement:** `#![deny(clippy::wildcard_enum_match_arm)]` across all crates so adding any AST/MIR variant immediately flags every pass.
- **Strict C11 Backend Requirements (`--emit-bundle`):**
  - Outputs self-contained `.c`, `.h`, `compile_commands.json`, and `manifest.sha256` with `#line` source maps.
  - Emits UB-free C11: unsigned casts for wrapping math (`(int32_t)((uint32_t)a + (uint32_t)b)`), `memcpy`-based bitcasts (zero TBAA violations), `_Alignas(N)`, explicit div-by-0 / `INT_MIN / -1` / shift guards.
  - Emits **both** compiler-guarded FP-contraction pragmas:
    ```c
    #if defined(_MSC_VER)
    #pragma fp_contract(off)
    #elif defined(__clang__)
    #pragma STDC FP_CONTRACT OFF
    #endif
    ```
    **and** mandatory per-compiler CLI flags in `compile_commands.json` (`-ffp-contract=off -fno-strict-aliasing` for Clang/GCC/Sony Prospero/Nintendo LLVM; `/fp:precise` for MSVC/Xbox GDK).
- **Differential MIR Fuzzer:** Continuously generates random valid `CpuMIR` modules (exercising edge-case arithmetic, floats, SIMD, structs, `Pool`/`Arena`, control flow) and asserts bit-identical execution checksums across C11, Cranelift, Direct WASM, and (Stage 1) LLVM on every CI commit.

### 6.2 Frozen Dual-Dialect SSA MIR Summary (`CpuMIR` & `GpuMIR`)

All generic monomorphization, layout computation, borrow/arena checking, effect checking, and `soa` projection lowering complete **before** MIR emission. Every MIR value has a concrete sized type and SSA single-assignment definition.

| Dialect | Instruction Category | Canonical MIR Opcodes |
| :--- | :--- | :--- |
| **Shared SSA Core (`CpuMIR` & `GpuMIR`)** | Constants & Copies | `const.int`, `const.float`, `const.vec`, `const.zero`, `undef.banned` *(no undef!)* |
| | Integer Math (Zero-UB) | `iadd.trap`, `isub.trap`, `imul.trap`, `iadd.wrap`, `isub.wrap`, `imul.wrap`, `iadd.sat`, `isub.sat`, `imul.sat`, `idiv.trap`, `irem.trap`, `udiv.trap`, `urem.trap` |
| | Bitwise & Shifts | `bit.and`, `bit.or`, `bit.xor`, `bit.not`, `shl.mask`, `shr.arith.mask`, `shr.logic.mask` |
| | Floating-Point (Lexical Mode) | `fadd.{strict\|fast}`, `fsub.{strict\|fast}`, `fmul.{strict\|fast}`, `fdiv.{strict\|fast}`, `fma.ieee`, `fmin.num`, `fmax.num`, `fmin.nan`, `fmax.nan`, `fcanon.nan` |
| | Total Casts & Endian | `f2i.sat`, `f2i.checked`, `i2f`, `int.trunc`, `int.sext`, `int.zext`, `bitcast`, `bswap` |
| | Math & SIMD | `vec.splat`, `vec.extract`, `vec.insert`, `vec.swizzle`, `simd.shuffle`, `simd.select`, `simd.reduce_add.{ordered\|fast}`, `math.core.<fn>` |
| | Structured Control Flow | `branch`, `switch`, `loop.begin`/`loop.end`, `call.direct`, `ret`, `trap` |
| **`CpuMIR`-Only** | Memory, Arenas & Pools | `stack.alloc`, `load`, `store`, `load.unaligned`, `store.unaligned`, `gep.field`, `gep.elem`, `bounds.check`, `arena.enter`, `arena.bump`, `arena.reset`, `pool.lookup_gen`, `atomic.load/store/rmw/cas` |
| | Parallelism & Indirect | `par_for.dispatch`, `call.indirect`, `call.fnhandle`, `ffi.call`, `fp.guard.enter/exit` |
| | Contracts, Debug & Metadata | `contract.check`, `enforce.check`, `debug.trace`, `profile.zone.begin/end`, `typeschema.desc` *(stripped in `release_*`)* |
| **`GpuMIR`-Only** | GPU Address Spaces, Builtins & Sync | `gpu.load.{uniform\|storage\|workgroup\|push}`, `gpu.store.{storage\|workgroup}`, `gpu.atomic`, `gpu.barrier.{workgroup\|storage}`, `gpu.tex.sample`, `gpu.tex.load`, `gpu.discard`, `gpu.builtin.{global_id\|local_id\|workgroup_id\|vertex_id\|instance_id\|frag_coord\|front_facing}` |

### 6.3 Canonical CLI Surface

| Command | Purpose & Key Flags | Exit Codes |
| :--- | :--- | :--- |
| `lngn check [path]` | Sub-100 ms lex/parse/type/borrow/effect/GPU verification (no codegen). Flags: `--json`, `--partial` (seal incomplete prefix), `--fix-safe` (apply `machine_applicable` edits), `--profile=...`. | `0` ok, `1` compile errors, `2` CLI/IO error |
| `lngn build [path]` | Compile target artifact. Flags: `--profile=debug\|gamedev\|release_safe\|release_fast`, `--target=<triple>`, `--emit-bundle=<dir>` (NDA C11 bundle), `--wasm-threads`, `--profile-hooks`, `--gpu-debug-traps`, `--debug-info=full\|line-tables\|none`. | `0` ok, `1` build error |
| `lngn run [path]` | Build and run executable (`--profile=gamedev` default for run). Flags: `--hot` (watch & live-reload `hot module`s). | Child exit code |
| `lngn test [path]` | Run inline `test` blocks (and contract checks). Flags: `--fuzz` (auto-fuzz `requires`/`ensures` + `fuzz` blocks), `--seed=<u64>`, `--cpu-gpu-emulate`, `--json`. | `0` pass, `1` test/contract failure |
| `lngn fuzz [target]` | Dedicated property fuzzer over `fuzz` blocks & contracts. Flags: `--iters=<N>`, `--seed=<u64>`, `--minimize`, `--json`. | `0` pass, `1` counterexample found |
| `lngn fmt [path]` | Zero-configuration canonical formatter (idempotent, strips redundant `;`, enforces one style). Flags: `--check` (CI exit `1` if unformatted). | `0` formatted, `1` diff under `--check` |
| `lngn query <kind> <target> --json` | Sub-50 ms compiler semantic oracle for AI & IDEs. Kinds: `api <mod>`, `layout <Type>`, `effects <sym>`, `callers <sym>`, `mutations <file:line:col>`, `deps`, `hole <file:line:col>`. | `0` ok, `1` unresolved target |
| `lngn audit [path]` | Human/AI co-authoring audit suite. Flags: `--mutate [<fn>]` (mutation-testing score exposing weak assertions), `--check-traces` (fail if `debug_trace!` present), `--json`. | `0` pass, `1` audit findings |
| `lngn diff --spec-only [git-range]` | Display only signature, effect, `@layout`, and `requires`/`ensures`/`invariant` changes (hiding body diffs). | `0` ok |
| `lngn bindgen <header.h>` | Generate clean `.lngn` `extern "C"` + `@layout(c)` bindings from C99/C11 headers. | `0` ok, `1` parse error |
| `lngn cxx-bridge <file.lngn.bridge>` | Generate ABI-asserted `extern "C"` `.cpp` shim + safe RAII `.lngn` wrapper from declarative C++ manifest. | `0` ok, `1` bridge error |
| `lngn shader-import <file.spv>` | Reflect external SPIR-V binary into typed `@layout(gpu)` + `@bind_group` `.lngn` bindings. | `0` ok, `1` reflection error |

### 6.4 Exact JSON Diagnostic Schema & Top-30 `E09xx` Negative-Transfer Catalog

#### Diagnostic Payload Schema (`lngn check --json`)
```json
{
  "schema_version": "1.0",
  "status": "error",
  "elapsed_ms": 18,
  "diagnostics": [
    {
      "code": "E0412",
      "severity": "error",
      "category": "effect_violation",
      "message": "function `step_bodies` is declared `/ pure`, but calls `log_collision` which requires `/ io`",
      "span": { "file": "src/physics.lngn", "line": 24, "col": 9, "byte_start": 612, "byte_end": 631 },
      "type_diff": null,
      "cause_chain": [
        { "symbol": "physics.step_bodies", "declared_effects": ["pure"], "span": { "file": "src/physics.lngn", "line": 6, "col": 1 } },
        { "symbol": "debug.log_collision", "required_effects": ["io"], "span": { "file": "src/debug.lngn", "line": 12, "col": 1 } }
      ],
      "fixes": [
        {
          "rank": 1,
          "applicability": "machine_applicable",
          "description": "Replace `log_collision` with dev-only `debug_trace!` to preserve `/ pure`",
          "edits": [{ "file": "src/physics.lngn", "byte_start": 612, "byte_end": 625, "replacement": "debug_trace!" }]
        },
        {
          "rank": 2,
          "applicability": "maybe_incorrect",
          "description": "Add `io` capability to `step_bodies` signature (breaks `/ pure` callers)",
          "edits": [{ "file": "src/physics.lngn", "byte_start": 168, "byte_end": 172, "replacement": "io" }]
        }
      ]
    }
  ]
}
```
- **Required fields:** `schema_version` (`"1.0"`), `status` (`"ok" | "error"`), `elapsed_ms` (`u64`), `diagnostics` (array).
- **Per-diagnostic fields:** `code` (`E01xx`..`E09xx` / `W0xxx`), `severity` (`"error" | "warning" | "note"`), `category` (`"syntax" | "type_mismatch" | "precedence" | "ownership" | "arena_escape" | "effect_violation" | "gpu_legality" | "hot_reload" | "contract" | "negative_transfer"`), `message`, `span` (`file`, 1-indexed `line`/`col`, 0-indexed UTF-8 `byte_start`/`byte_end`), `type_diff` (`null` or `{ "expected": "...", "found": "...", "mismatch_path": "..." }`), `cause_chain` (array of causal spans), `fixes` (ranked list; `applicability` in `"machine_applicable" | "has_placeholders" | "maybe_incorrect"`).
- **Error Code Namespaces:** `E01xx` Lexical/Syntax/Modules (`E0109` universe shadow, `E0115` invalid `pub`, `E0130` cyclic import); `E02xx` Types/Coercions/Precedence (`E0215` bitwise parens, `E0231` missing struct field, `E0240` orphan/overlap, `E0242` ambiguous interface method, `E0260` non-diverging `guard else`, `E0261` illegal jump in `defer`, `E0270` `const` step limit, `E0280` invalid `soa` element type); `E03xx` Ownership/Borrow/Arena/Closure (`E0302` bad assign target, `E0305` uninit, `E0310` immutable receiver, `E0311` bare non-`mut` `MutSlice` param, `E0312` overlapping borrow, `E0315` move out of `Ref`/`MutRef`/slice, `E0320` undeclared `mut[x]` capture, `E0340` non-storable 2nd-class field, `E0341` multi-source 2nd-class return, `E0342` `RegionId` lexical/cross-param escape); `E04xx` Effects/Determinism/Parallelism (`E0412` effect/`@unchecked` violation, `E0425` unverified `@deterministic` call, `E0430` `par_for` outer `mut`/`Arena` capture, `E0431` `break`/`return`/`?` in `par_for`); `E05xx` GPU/Layouts (`E0503` illegal packed/gpu field, `E0504` `vec3`/uniform padding trap, `E0505` aligned ptr to packed, `E0510` GPU recursion, `E0515` non-uniform barrier/sample); `E06xx` Hot-Reload/Snapshot/FFI (`E0610` `FnPtr` in `@hot_state`, `E0620` illegal pointer/container in `@snapshot`); `E07xx` Contracts/Holes (`E0702` impure contract, `E0703` invalid `old(expr)`, `E0706` external write to invariant-bearing struct, `E0710` unresolved `_?` hole); `E09xx` Negative-Transfer Foreign Habits.

#### Top-30 `E09xx` Negative-Transfer Rewrite Catalog
These rules live **strictly in parser/checker error recovery** (always failing compilation and NEVER silently accepting foreign syntax) so `lngn check --fix-safe` repairs cold-start LLM slips deterministically:

| Code | Foreign Pattern | Origin | Canonical LngN Rewrite | Applicability |
| :--- | :--- | :--- | :--- | :--- |
| `E0901` | `a && b` | C/Rust/TS | `a and b` | `machine_applicable` |
| `E0902` | `a \|\| b` | C/Rust/TS | `a or b` | `machine_applicable` |
| `E0903` | `!expr` | C/Rust/TS | `not expr` | `machine_applicable` |
| `E0904` | `Vec<T>`, `Option<T>` | C++/Rust/TS | `Array[T]`, `Option[T]` | `machine_applicable` |
| `E0905` | `parse::<i32>(x)` | Rust | `parse.[i32](x)` | `machine_applicable` |
| `E0906` | `Type { f: v }` (in expr) | Rust/Go | `Type.{ f: v }` | `machine_applicable` |
| `E0907` | `var x = ...` | Swift/Zig/TS | `let mut x = ...` | `machine_applicable` |
| `E0908` | `inout x: T` / `f(inout x)` | Swift/Hylo | `mut x: T` / `f(mut x)` | `machine_applicable` |
| `E0909` | `&mut x` (param/arg) | Rust | `mut x` | `machine_applicable` |
| `E0910` | `&x` (arg/param) | Rust/C++ | `x` (default immutable borrow) | `machine_applicable` |
| `E0911` | `fn f() -> Ret / eff` | Report draft | `fn f() / eff -> Ret` | `machine_applicable` |
| `E0912` | `fn f() uses alloc` | Report draft | `fn f() / alloc` | `machine_applicable` |
| `E0913` | `mod foo.bar` | Rust | `module foo.bar` | `machine_applicable` |
| `E0914` | `Type::Variant` / `m::f` | Rust/C++ | `Type.Variant` / `m.f` | `machine_applicable` |
| `E0915` | `x as i32` / `(int)x` | Rust/TS/C | `x.to_i32_sat()` (float/int) or `.to_i32_trunc()` (int-only) | `has_placeholders` |
| `E0916` | `*const T` / `*mut T` | Rust | `Ptr[T]` / `MutPtr[T]` | `machine_applicable` |
| `E0917` | `null` / `nil` / `nullptr` | C/Go/TS | `Option.None` | `machine_applicable` |
| `E0918` | `None` / `Some(x)` bare | Rust/Python | `Option.None` / `Option.Some(x)` | `machine_applicable` |
| `E0919` | `Ok(x)` / `Err(e)` bare | Rust | `Result.Ok(x)` / `Result.Err(e)` | `machine_applicable` |
| `E0920` | `x++` / `x--` | C/C++/TS | `x += 1` / `x -= 1` | `machine_applicable` |
| `E0921` | `c ? a : b` | C/C++/TS | `if c { a } else { b }` | `machine_applicable` |
| `E0922` | `if cond stmt` (no `{}`) | C/C++ | `if cond { stmt }` | `machine_applicable` |
| `E0923` | `trait Foo` | Rust | `interface Foo` | `machine_applicable` |
| `E0924` | `#[repr(C)]` / `#[attr]` | Rust | `@layout(c)` / `@attr` | `machine_applicable` |
| `E0925` | `int` / `float` / `double` | C/C++/Java | `i32` / `f32` / `f64` | `machine_applicable` |
| `E0926` | `try { ... } catch` | C#/TS/C++ | `Result[T, E]` + `?` / `match` | `maybe_incorrect` |
| `E0927` | `class Foo : Bar` | C++/C#/TS | `struct Foo` + `interface` / composition | `maybe_incorrect` |
| `E0928` | `async fn` / `await` | Rust/TS/C# | `par_for` (Core v1; coroutines Stage-1) | `maybe_incorrect` |
| `E0929` | `elif cond` | Python | `else if cond` | `machine_applicable` |
| `E0930` | `func f()` / `def f():` | Go/Swift/Py | `fn f()` | `machine_applicable` |

### 6.5 Exact `lngn query` & `--partial` / `_?` Typed Hole JSON Schemas

Every `lngn query <kind> --json` response includes `"schema_version": "1.0"` and `"elapsed_ms"`:

1. **`lngn query api <module> --json`** (signatures, layouts, effects, and contracts — zero body bloat):
```json
{
  "schema_version": "1.0",
  "elapsed_ms": 11,
  "module": "physics.integrator",
  "attributes": ["deterministic"],
  "types": [{ "name": "Body", "kind": "struct", "layout": "default", "size_bytes": 44, "align_bytes": 4 }],
  "functions": [
    {
      "name": "step_bodies",
      "signature": "pub fn step_bodies(mut bodies: Slice[Body], gravity: vec3, dt: f32) / pure",
      "effects": ["pure"],
      "requires": ["@human_spec: dt > 0.0 and dt <= 0.1"],
      "ensures": ["forall b in bodies: b.pos.is_finite()"]
    }
  ]
}
```

2. **`lngn query layout <Type> --json`** (CPU/GPU cache-line & padding verification):
```json
{
  "schema_version": "1.0",
  "elapsed_ms": 4,
  "type": "render.lights.PointLight",
  "layout_mode": "gpu",
  "size_bytes": 32,
  "align_bytes": 16,
  "padding_bytes": 0,
  "gpu_std430_compatible": true,
  "snapshot_compatible": true,
  "fields": [
    { "name": "pos_radius", "type": "vec4", "offset": 0, "size": 16, "align": 16 },
    { "name": "color_intensity", "type": "vec4", "offset": 16, "size": 16, "align": 16 }
  ],
  "warnings": []
}
```

3. **`lngn query effects <symbol> --json`** (transitive 4-bit capability audit):
```json
{
  "schema_version": "1.0",
  "elapsed_ms": 6,
  "symbol": "engine.loader.load_level",
  "declared_mask": "0b0011",
  "declared_effects": ["alloc", "io"],
  "is_deterministic": false,
  "edges": [
    { "callee": "std.fs.read_all", "introduces": ["alloc", "io"], "line": 14 },
    { "callee": "physics.parse_mesh", "introduces": ["alloc"], "line": 19 }
  ]
}
```

4. **`lngn query hole <file>:<line>:<col> --json`** (two-pass `_?` hole completion oracle):
```json
{
  "schema_version": "1.0",
  "elapsed_ms": 9,
  "span": { "file": "src/combat.lngn", "line": 28, "col": 22 },
  "expected_type": "Option[Handle[Enemy]]",
  "allowed_effects": ["pure"],
  "active_arenas": ["scratch"],
  "in_scope_matches": [
    { "expr": "Option.[Handle[Enemy]].None", "type": "Option[Handle[Enemy]]", "effects": ["pure"] },
    { "expr": "find_next(enemies, hit_pos, visited.as_slice())", "type": "Option[Handle[Enemy]]", "effects": ["pure"] }
  ]
}
```

5. **Additional Oracle Schemas (`callers`, `mutations`, `deps`):**
   - `lngn query callers <symbol> --json`: `{ "schema_version": "1.0", "elapsed_ms": <u64>, "symbol": "<sym>", "callers": [{ "symbol": "<caller_sym>", "file": "<path>", "line": <u32>, "col": <u32>, "call_kind": "direct|interface|fnhandle" }] }`
   - `lngn query mutations <file:line:col> --json`: `{ "schema_version": "1.0", "elapsed_ms": <u64>, "binding": "<name>", "sites": [{ "file": "<path>", "line": <u32>, "col": <u32>, "kind": "assign|mut_arg|mut_method|mut_capture|mut_ref" }] }`
   - `lngn query deps --json`: `{ "schema_version": "1.0", "elapsed_ms": <u64>, "packages": [{ "name": "<pkg>", "version": "<semver>", "modules": ["<mod_path>"], "exports": ["<sym>"] }] }`

- **Two-Pass `_?` Workflow (Primary for Hosted Gemini APIs):** Gemini drafts a module using `_?` where an API or type is uncertain, invokes `lngn query hole ... --json` (zero streaming-abort overhead or KV-cache invalidation), and fills the hole accurately on the next turn.
- **Streaming `--partial` Mode (Opt-In Accelerator for Local/Prefill Harnesses):** Closes unclosed `{`/`(`/ `[` delimiters and inserts `_?` at EOF, obeying the **soundness invariant**: `--partial` NEVER rejects a prefix that could still be completed into a valid program (reporting only definitive type/effect/borrow dead ends in already-closed statements).
