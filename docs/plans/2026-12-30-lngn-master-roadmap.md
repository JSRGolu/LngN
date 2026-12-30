# LngN Master Roadmap & Execution Strategy

**Document ID:** `2026-12-30-lngn-master-roadmap.md`  
**Language:** LngN (`*.lngn`) — Day 0 through Self-Hosting (`lngnc1`) & Game Production Adoption  
**License:** GPL-3.0 *(see Risk R09 & Stage 3 Governance regarding stdlib/runtime linking exceptions for NDA consoles)*  
**Date:** December 30, 2026  
**Status:** Execution Strategy (Synchronized with Locked Core v1 Spec)  

**Canonical Document Graph:**
- **Wave 1 Research Baselines:** [`01-gaming-industry-gaps.md`](../research/01-gaming-industry-gaps.md), [`02-hardware-compilation-gaps.md`](../research/02-hardware-compilation-gaps.md), [`03-ai-human-coauthoring-gaps.md`](../research/03-ai-human-coauthoring-gaps.md), [`04-prior-art-and-benchmarks.md`](../research/04-prior-art-and-benchmarks.md)
- **Wave 2A Canonical Specification:** [`2026-12-30-lngn-language-design.md`](../specs/2026-12-30-lngn-language-design.md) & [`LNGN_SPEC.md`](../specs/LNGN_SPEC.md)
- **Wave 2B Cold-Start Pack & Showcase:** [`STDLIB_INDEX.md`](../specs/STDLIB_INDEX.md), [`rosetta.lngn`](../specs/rosetta.lngn), [`2026-12-30-lngn-syntax-showcase.md`](../specs/2026-12-30-lngn-syntax-showcase.md)
- **Stage-0 Tactical Implementation Plan:** [`2026-12-30-stage0-compiler-plan.md`](./2026-12-30-stage0-compiler-plan.md)

---

## 1. Executive Plan Summary

**LngN** is a compiled, statically typed, Ahead-of-Time (AOT) systems and game-development programming language co-designed from Day 0 for a **two-author reality**: **Gemini (AI co-author)** generating accurate, first-pass native code from a prompt-sized specification, and a **human lead engineer** specifying contracts, auditing diffs in minutes, profiling 120 FPS frames, and shipping to every modern hardware target.

Across four Wave 1 research analyses covering 21 languages and 2025–2026 empirical benchmarks, we found that existing ecosystems force teams into broken compromises: C++ leaks UB and header/shader drift; C# splits between desktop GC, console IL2CPP/Boehm hitches, and Burst; Rust fights cyclic gameplay graphs and stalls LLM repair on `'a` lifetime and `E0277` trait cascades; Zig/Odin/Jai surrender release temporal safety; and shader languages split host and device into two unchecked worlds. LngN closes all three core goals simultaneously through one unified architecture:

| Core User Goal | Structural Gap in 2026 Ecosystems | Locked LngN Solution (Zero Magic, Bounded Complexity) |
| :--- | :--- | :--- |
| **1. Effortless Multi-Hardware Compilation** | Host-machine UB (`sdiv`/0 on ARM64 vs x86, `long` widths), OS `libm` & auto-FMA desyncs, LLVM debug slowness vs custom-ISA backend multi-year drag, NDA console forks, and CPU/GPU shader duplication. | Frozen zero-UB dual-dialect SSA MIR (**`CpuMIR` + `GpuMIR`**) with fixed-width & endian types (`le_*`/`be_*`), default **`@fp(strict)`** + bundled CORE-MATH/LLVM-libc `std.math`, shared **`@layout(gpu)`** structs, and tiered backends: **Strict C11** (`--emit-bundle` for PS5/Xbox/Switch), **Cranelift** (fast dev), **WGSL->Naga** (Vulkan/Metal/DX12/WebGPU), **Direct WASM** (`wasm-encoder`, COOP/COEP-free), plus Stage-1 **LLVM 22+** (`-O3`/LTO/VLA SIMD) and Stage-2 **Direct SPIR-V / Slang**. |
| **2. Best-in-Class Gaming Industry Ergonomics** | GC/ARC frame-time hitches vs Rust borrow-checker gridlock on cyclic entity graphs vs C++/Zig/Odin arena UAF; AoS cache waste; unplayable 2–5 FPS debug builds; brittle DLL hot-reload; C++ middleware walls. | **Zero GC, zero ARC, zero `'a` lifetimes:** MVS + call-site `mut`/`move` + 2nd-class `RegionId`-checked views & explicit `Arena`/`TempList`, first-class dense **`soa Pool[T]` + 64-bit `Handle[T]`**, pointer-free **`@snapshot`** (`< 0.1 ms` rollback `memcpy`), **`--profile=gamedev`** (60 FPS inspectable debug), schema-migrating **`hot module` / `@hot_state` / `FnHandle`** (`0 B` in `release_*`), and **`lngn cxx-bridge`** ABI-asserted C++ shims (Jolt, PhysX, Wwise). |
| **3. Simple for Gemini & Auditable for Human** | Context-sensitive grammars (`<T>`, lexer hacks, macros), invisible side effects (~8× excessive I/O in AI PRs, CodeRabbit 2025), overconfident eyeball review (49.0% catch rate on bad LLM assertions, Kaufman et al. 2026), and 0-byte cold-start pretraining data. | **Pure LL(1) grammar** (`228` NTs, `49` keywords, `0` conflicts, `[T]`/`Type.{}`/`and`/`or`/`not`), one zero-config formatter (`lngn fmt`), explicit **4-bit capability mask** (`/ pure\|alloc\|io\|gpu\|unsafe`) + call-site `mut`, strictly-pure executable contracts (`requires`/`ensures`/`invariant` + `@human_spec`), sub-100 ms JSON oracle (`lngn check --json`, `lngn query`, `_?` holes, top-30 `E09xx` rewrites), `lngn audit --mutate`, and a complete **`<= 3,800`-token `LNGN_SPEC.md`**. |

### Unified Architecture & Multi-Hardware Compilation Pipeline

```mermaid
flowchart TD
    SRC["LngN Source Files (*.lngn) + Cold-Start Pack (max 7,300 tokens)"]
    LEX["Lexer & Pure LL(1) Parser (49 keywords, 0 conflicts, E09xx rewrites, _? holes)"]
    CHK["Semantic Frontend: Name DAG, Types, Zero-'a' RegionId/Arena, 4-Bit Effects, Contracts, Layout Engine"]
    ORACLE["AI & Human Oracle: lngn check --json (sub-100ms), lngn query (sub-50ms), lngn fmt, lngn audit --mutate"]
    CPUMIR["Frozen CpuMIR (Zero-UB Typed SSA, @fp strict/fast, SIMD, Pool/Arena)"]
    GPUMIR["Frozen GpuMIR (Verified GPU Subset: No Recursion, Static Uniformity, @layout gpu, pipeline)"]

    SRC --> LEX
    LEX --> CHK
    CHK --> ORACLE
    CHK --> CPUMIR
    CHK --> GPUMIR

    CPUMIR --> B_C11["Stage 0: Strict C11 Emitter (--emit-bundle for NDA Consoles)"]
    CPUMIR --> B_CRANE["Stage 0: Cranelift Native Backend (debug, gamedev, hot module)"]
    CPUMIR --> B_WASM["Stage 0: Direct WASM 2.0/3.0 Backend (wasm-encoder, v128)"]
    CPUMIR --> B_LLVM["Stage 1: LLVM 22+ Backend (--features llvm, -O3, ThinLTO, @dispatch, VLA)"]

    GPUMIR --> G_NAGA["Stage 0: WGSL Text -> Embedded Naga (SPIR-V, MSL, HLSL, GLSL, WGSL + PSO Manifest)"]
    GPUMIR --> G_EMU["Stage 0: GpuMIR -> CpuMIR Emulation (--cpu-gpu-emulate Unit Tests)"]
    GPUMIR --> G_AAA["Stage 2: Direct SPIR-V + Slang/DXC/PTX Bridge (RT, Mesh, Bindless, SM 6.10)"]

    B_C11 --> FUZZ["Continuous Differential MIR Fuzzer (0-Mismatch Parity Gate)"]
    B_CRANE --> FUZZ
    B_WASM --> FUZZ
    B_LLVM --> FUZZ

    B_C11 --> TGT_CON["PS5 / Xbox / Switch NDA SDKs & Universal C11 Targets"]
    B_CRANE --> TGT_DEV["Sub-250ms Dev Builds & 60 FPS Hot-Reload Sessions"]
    B_WASM --> TGT_WEB["Sub-150 KB Gzipped WebAssembly + WebGPU Bundles"]
    B_LLVM --> TGT_REL["Shipping Desktop & Mobile Binaries (x86_64, ARM64, RISC-V)"]
    G_NAGA --> TGT_GPU["Vulkan / Metal / DX12 / WebGPU Shaders & Asset-Cooker PSOs"]
    G_AAA --> TGT_AAA["AAA Vulkan / D3D12 / Metal / CUDA / Console Shaders"]
```

---

## 2. Four-Stage Delivery Roadmap (Stages 0 → 3)

Every stage below enforces the exact Core v1 / Stage-1 / Stage-2 partition locked in [`2026-12-30-lngn-language-design.md`](../specs/2026-12-30-lngn-language-design.md) Section 3 (Tensions 2, 4, 7, and 8) and Section 6.1. **Zero feature creep is permitted across stage boundaries:** no Stage-1 feature begins until Stage-0 Exit Gates pass, and Stage-2 self-hosting never attempts to rewrite LLVM, Cranelift, or Naga in LngN.

```mermaid
flowchart LR
    S0["Stage 0: Core v1 Vertical Slice (DOD Rust under 25 KLOC, 4 Backends, AI Oracle)"]
    G0{"Gate 0: rosetta + 20-Task Fluency >= 95% + 100K Diff-Fuzz"}
    S1["Stage 1: Production Engine Compiler (LLVM 22+, @linear, simd_for, Verse Coroutines, Bindings)"]
    G1{"Gate 1: >= 98% Clang -O3 + Sub-200ms Hot-Reload + Engine Demo"}
    S2["Stage 2: Native GPU/Console & Self-Hosting (SPIR-V/Slang, NDA Bundles, lngnc1)"]
    G2{"Gate 2: 3-Stage Bootstrap SHA256(B2)==SHA256(B3) + Console ABI"}
    S3["Stage 3: Ecosystem & Studio Adoption (Starter Kit, DWARF/PDB, Corpus Flywheel, RFCs)"]

    S0 --> G0
    G0 -->|Pass| S1
    G0 -.->|Pivot Trigger| P0["Revise E09xx / Spec or Host Fallback"]
    P0 -.-> S0
    S1 --> G1
    G1 -->|Pass| S2
    S2 --> G2
    G2 -->|Pass| S3
```

### Stage 0 — Core v1 Vertical Slice & Validation
**Primary Objective:** Prove end-to-end technical viability, multi-hardware determinism, sub-100 ms AI oracle speed, and cold-start Gemini fluency before committing to LLVM or ecosystem scale.  
**Tactical Plan:** Executed task-by-task via [`2026-12-30-stage0-compiler-plan.md`](./2026-12-30-stage0-compiler-plan.md).  
**Estimated Effort (1 Human Lead + Gemini):** ~4–5 calendar months.

- **Compiler Host & Discipline (`< 25 KLOC` Rust across 3 crates):**
  - Workspace strictly partitioned into **`lngn-front`** (lexer, LL(1) parser, semantic checker, query oracle, MIR lowering/verifier), **`lngn-back`** (Strict C11, Cranelift, WGSL→Naga, Direct WASM), and **`lngn-cli`** (CLI, `lngn fmt`, test/fuzz runner, differential MIR fuzzer, `bindgen`, `cxx-bridge`, `shader-import`).
  - Enforces all 4 anti-Roc rules: **zero `'a` lifetimes** in AST/HIR/MIR (flat `Vec<T>` pools + typed `u32` IDs), **zero proc-macros** in core crates, `lld`/`mold` linking (`< 10 s` clean / `~1–3 s` incremental builds), and `#![deny(clippy::wildcard_enum_match_arm)]`.
- **Complete Core v1 Frontend (100% Locked Spec Parity):**
  - Pure LL(1) lexer & recursive-descent parser (`228` non-terminals, `111` terminals, `492` productions, `49` reserved keywords, delimiter-stack `NL` emission inside `{`, post-`.` `INT_LIT` chained tuple indexing `t.1.0`, `_?` holes, `r"..."`, `CHAR_LIT`), `E0215` bitwise parenthesis hygiene, top-30 `E09xx` negative-transfer error-recovery rewrites, and zero-config canonical `lngn fmt`.
  - Module DAG loader (`E0130` cycle ban, `E0115` `pub` guard), local bidirectional type checker, `[T]`/`func.[T]` generics (`--max-generic-instances=4096`), bounded `const` evaluation (`--max-const-steps=1_000_000`), nominal `interface` + `impl` coherence (`E0240`/`E0242`), and shared canonical Data Layout Engine (`default`, `@layout(c)` + `@tag(...)`, `@layout(packed)` safe unaligned loads + `E0505`, `@layout(gpu)` Stage-0 whitelist + `vec3` 12B/align-16 + `E0503`/`E0504`).
  - Zero-`'a` memory safety engine: MVS + call-site `mut`/`move` + `Allocator` copy handles stored in owning containers; explicit `arena s(mut backing|outer)` (`/ pure`) and `arena s(mut alloc, bytes)` (`/ alloc`); 2nd-class non-storable types governed by `T: Storable` (`E0340`), strict `RegionId` partial order (`E0342` blocking lexical and cross-parameter escape), Single-Source Return Rule (`E0341`), non-aliasing fixed-cap `TempSlice`/`TempList`, canonical `mut x: [soa] Slice[T]` params (`E0311`), disjoint `soa`/field borrows (`E0312`), `mut[x]` closure captures (`E0320`), dense `soa Pool[T]` + `@soa_split` + 4 KiB stagger + 64-bit `Handle[T]`, pointer-free zero-padded `@snapshot` (`E0620`) + `SnapshotSlab[BYTES]`/`SlabRef[T]`, and dev-only `hot module`/`@hot_state`/`FnHandle` (`E0610`, stripped to `0 B` in `release_*`).
  - 4-bit capability effect lattice (`/ pure|alloc|io|gpu|unsafe` + `effect E` + dev-only `debug_trace!`), `@unchecked { ... }` under `/ unsafe` (`E0412`), `@fp(strict)` default (bundled CORE-MATH / LLVM-libc `std.math`), lexical `@fp(fast)`, transitive `@deterministic` (`E0425`), data-race-free `par_for` (`E0430`/`E0431`) + `par_reduce` + `Atomic[T]`, and strictly-pure executable contracts (`requires`/`ensures`/`invariant` + `old()`/`result`/`forall`/`exists`/`@human_spec` + `E0706` read-only external invariant fields + `enforce`).
- **Frozen Dual-Dialect MIR & All 4 Stage-0 Backends:**
  - **`CpuMIR` + `GpuMIR`** lowering and static verification (SSA validity, zero-UB integer/shift/div/float-to-int lowering across all 4 profiles `debug`/`gamedev`/`release_safe`/`release_fast`, GPU recursion ban `E0510`, static uniformity `E0515`, closed `pipeline` manifest schema).
  - **Backend 1 — Strict C11 Emitter:** UB-free C11 + `#line` maps + `--emit-bundle` (`compile_commands.json` + `manifest.sha256` + compiler-guarded FMA pragmas & mandatory Clang/GCC/MSVC flags); parallel split-unit Clang `-O0` + PCH fallback driver and `-O3` release driver.
  - **Backend 2 — Cranelift Native Backend:** `cranelift-codegen`/`cranelift-object`/`cranelift-jit` powering `debug`, `gamedev`, and stateful `hot module` reload (`< 250 ms`) on `x86_64`, `aarch64`, and `riscv64`.
  - **Backend 3 — WGSL → Naga GPU Backend:** Emits validated readable WGSL text (63% LOC savings per Meganeura 2026, wrap-safe per CrossTL 2026) → embedded `naga` crate → validated **SPIR-V, MSL, HLSL, GLSL, WGSL** + JSON reflection + Static Pipeline Manifests, plus **`GpuMIR -> CpuMIR` emulation** (`lngn test --cpu-gpu-emulate`) with deterministic CPU traps.
  - **Backend 4 — Direct WASM 2.0/3.0 Backend:** `wasm-encoder` direct `.wasm` emission (`v128` SIMD, default `wasm32`, COOP/COEP-free single-threaded `par_for` fallback + `--wasm-threads` opt-in).
- **Verification & AI Tooling Deliverables:**
  - Complete AI JSON CLI (`lngn check --json [--partial] [--fix-safe]`, `lngn query api|layout|effects|callers|mutations|deps|hole --json`, `lngn test [--fuzz] [--cpu-gpu-emulate]`, `lngn fuzz`, `lngn audit --mutate`, `lngn diff --spec-only`, `lngn bindgen`, `lngn cxx-bridge`, `lngn shader-import`).
  - **Differential MIR Fuzzer** asserting bit-identical checksums across C11, Cranelift, and Direct WASM on every CI commit.
  - **Playable Stage-0 Vertical Slice:** [`rosetta.lngn`](../specs/rosetta.lngn) compiling & passing all tests, plus a deterministic 10,000-body `soa Pool` physics + GPU compute particle/culling benchmark running across desktop native, WASM/WebGPU, and C11 bundle builds, plus execution of the **20-Task Cold-Start Gemini Fluency Suite** (Section 4).
- **Explicit Stage-0 Non-Goals (Deferred to Stage 1+):** LLVM 22+ backend, `@linear` types, VLA `simd_for`/`@dispatch`, Verse coroutines (`suspends`), `@derive`, Salsa incremental DB, full LSP, direct SPIR-V/Slang, self-hosting.

---

### Stage 1 — Production Game Engine Compiler
**Primary Objective:** Close the peak-throughput release gap (`>= 98%` Clang/Rust `-O3`), unlock modern AAA game ergonomics (coroutines, VLA SIMD, linear GPU handles, real engine bindings), and harden developer IDE/debug workflows.  
**Estimated Effort (1 Human Lead + Gemini):** ~6–8 calendar months.

- **LLVM 22+ Release Backend (`--features llvm` in `lngn-back`):**
  - Direct `CpuMIR -> LLVM IR` lowering preserving exact `noalias` (from `mut`), `readonly`, vector alignment, `@fp(strict)` vs `@fp(fast)` fast-math flags, `-O3`, ThinLTO, PGO, SLP/loop auto-vectorization, AVX2/AVX10.2/NEON/SVE2/RVV codegen, and full DWARF5 / Windows CodeView PDB symbols.
  - Keep LLVM strictly behind `--features llvm` so routine compiler edits stay on fast `< 3 s` Rust incremental builds. Expand Differential MIR Fuzzer to **4-way parity** (C11 vs Cranelift vs WASM vs LLVM 22+).
  - **Hermetic Cross-Compilation Sysroot Bundle:** Ship license-clean `musl`, versioned `glibc` ABI stubs (down to 2.17), MinGW-w64 `.def` generators, Apple Darwin `.tbd` stubs, and embedded LLD for zero-Docker single-command cross-compilation (`lngn build --target=...`).
- **Additive Stage-1 Language Extensions (Zero Core v1 Breaking Changes):**
  - **`@linear` Higher RAII Resource Types:** Opt-in must-consume structs (`GpuCmdEncoder`, `MutexGuard`, `RollbackTx`) verified statically on every control-flow path (including early `?` returns) to prevent forgotten GPU barriers or leaked locks.
  - **VLA `simd_for` + `@dispatch` Runtime CPU Multiversioning:** Structured data-parallel `simd_for` loops emitting a hard compile error if non-vectorizable, respecting `@fp(strict)` (forbidding lane-count-dependent float reductions inside strict modules!), paired with `@dispatch(auto | isa_list)` (`CPUID`/`XGETBV`, `getauxval`/`sysctl`) and narrow `std.arch.<isa>` escape hatches gated inside `@dispatch` blocks.
  - **Verse-Style Stackless Structured Concurrency (`suspends` 5th Effect Bit):** Adds `task`, `race`, `sync`, `rush`, `branch`, and `yield` tracked by the 5th capability bit `suspends` (`0b1_0000`, incompatible with `@gpu` and strictly-pure contracts). Lowers to **portable C11-compatible arena-allocated state machines** (zero hidden heap allocation, 100% NDA console and WASM compatible).
  - **Declarative `@derive(...)` & Read-Only `TypeInfo`:** Strictly inspectable compile-time derives (`@derive(Serialize, Inspect)`) and read-only `TypeInfo` reflection viewable via `lngn expand --json` — preserving the permanent ban on arbitrary AST/token mutation.
- **Compiler Performance, Static Verification & Game Runtime:**
  - Upgrade `lngn-front` internals to a **Salsa-style fine-grained incremental semantic DB** (same JSON protocol; pushes `lngn check --json` `< 50 ms` and `hot module` reload `< 200 ms` on 100–250 KLOC projects).
  - Opt-in `< 50 ms` per-function linear-arithmetic static contract discharge to safely elide proven bounds checks and non-zero divisor guards without ever treating stripped contracts as UB assumptions.
  - **Multi-Threaded Work-Stealing Job Runtime:** Production job pool backing `par_for` and `par_reduce` with per-worker scratch arenas, deterministic index-ordered reduction merges, and automatic COOP/COEP-free single-threaded degradation on default `wasm32-webgpu`.
  - **Asset-Cooker PSO Manifest Integration:** Standard binary/JSON schema merging compiler-emitted Static Pipeline Manifests (`pipeline`) with engine asset-cooker material catalogs and mod manifests for async startup PSO warming.
- **IDE & First-Party Engine Ecosystem Bindings:**
  - **`lngn-lsp` + Editor Extensions** (VS Code, Neovim, Zed): live diagnostics, `_?` hole completion, `query layout` hover tooltips, and auto-generated **NatVis / LLDB pretty-printers** for `soa`, `Pool[T]`, and `Handle[T]`.
  - **Verified Production Bindings:** First-party tested bindings for **SDL3** (`bindgen`), **Vulkan / wgpu** (`bindgen` + `@bind_group` integration), **Jolt Physics 5.x** (`lngn cxx-bridge` with compile-time `static_assert` ABI checks), and **Tracy** (`@profile_zone` / `--profile-hooks`, `0` insns when off).

---

### Stage 2 — Native GPU/Console Scale & Self-Hosting (`lngnc1`)
**Primary Objective:** Lift Stage-0 WGSL GPU ceilings for AAA graphics/compute, validate real NDA console static-library integration, lock down deterministic dependency management, and prove LngN's own systems maturity by self-hosting the compiler frontend (`lngnc1`).  
**Estimated Effort (1 Human Lead + Gemini):** ~9–12 calendar months.

- **AAA GPU Backends (`lngn toolchain add gpu-aaa`):**
  - **Direct SPIR-V Binary Emitter** from `GpuMIR` (bypassing WGSL limits for Vulkan mesh shaders, ray queries, `VK_KHR_shader_abort`, bindless descriptor indexing, 64-bit buffer device addresses, and `f64` GPU compute).
  - **Slang / DXC / PTX Bridge** lowering `GpuMIR` to Slang IR/source for Direct3D 12 SM 6.10 cooperative vectors, hardware ray tracing pipelines, NVIDIA CUDA PTX, and console shader pipelines — keeping Stage-0 WGSL→Naga as the zero-C++-dependency default.
  - Slang-inspired explicit `@gpu_cap(...)` target capability verification so unsupported features fail cleanly at compile time when targeting WebGPU or mobile.
- **NDA Console Validation (C11 & LLVM Bundle Paths):**
  - Validate `--emit-bundle` C11 outputs and LLVM bitcode artifacts under strict zero-warning compilation across **Clang / Sony Prospero profile**, **MSVC + Clang / Xbox GDK profile**, and **Nintendo LLVM SDK profile** (zero private compiler forks required).
  - Ship a Console Certification Readiness Suite verifying strict W^X (`0` JIT pages), fixed unified-RAM arena caps (`0` unexpected OS allocations), deterministic suspend/resume via `@snapshot`, and clean C ABI entrypoints.
- **Deterministic Package Manager & Anti-Slopsquatting Registry:**
  - `lngn.toml` manifest + `lngn.lock` content-addressed SHA-256 lockfile + hermetic offline mirror cache.
  - Strictly rejects unindexed imports at compile time and surfaces exact workspace dependencies via `lngn query deps --json` to eliminate LLM package hallucination ("slopsquatting", Spracklen et al. USENIX 2025).
- **Self-Hosting Frontend (`lngnc1` Written in LngN):**
  - Mechanical 1:1 port of `lngn-front` + CLI orchestration from DOD Rust (`Vec<Node>` + `u32` IDs) to LngN (`Array`/`Pool` + `Arena` + `soa` tables + `Result`/`?` + 4-bit effects), proving LngN is ergonomic and fast for large non-game systems software.
  - **Strict Scope Guardrail:** `lngnc1` retains the proven native backend libraries (C11 emitter written directly in LngN; Cranelift, LLVM 22+, Naga, and optional Slang/SPIR-V bridged via clean `extern "C"` static libraries) — never wasting years reinventing optimizing ISA backends!
  - **3-Stage Bootstrap Verification Gate:**
    1. `lngnc0` (Rust) compiles `lngnc1` (LngN) → binary **`B1`**
    2. `B1` compiles `lngnc1` (LngN) → binary **`B2`**
    3. `B2` compiles `lngnc1` (LngN) → binary **`B3`**
    - **Pass Requirement:** **`SHA256(B2) == SHA256(B3)` bit-for-bit identical** on Linux `x86_64` and macOS `ARM64`, plus 100% pass rate on the entire conformance, determinism, and differential-fuzzer suites!

---

### Stage 3 — Ecosystem & Studio Adoption
**Primary Objective:** Turn a verified self-hosted compiler into a frictionless, studio-ready game-production platform with a compounding AI/human quality flywheel.  
**Estimated Effort:** Ongoing (Months 24+).

- **Reference Game Engine Starter Kit & Vertical-Slice Game:**
  - Production-grade modular LngN starter template combining `soa Pool` ECS tables, Vulkan/WebGPU PBR + compute-driven renderer (with asset-cooker PSO warming), GGPO-style 8-frame `@snapshot` rollback netcode + `.lngn-repro` crash replay, `@fp(fast)` audio DSP mixer, Jolt Physics (`cxx-bridge`), `hot module` live gameplay tuning, and a sandboxed WASM modding SDK.
  - Ship a complete playable open-source cross-platform demo game (Windows `x86_64`, Linux/Steam Deck, macOS `ARM64`, Browser `wasm32-webgpu`) proving cross-ISA rollback netcode and sub-200 ms live reload in production.
- **Profiler, Debugger & Diagnostics Production Polish:**
  - End-to-end DWARF5 / Windows PDB / Apple dSYM fidelity in `debug`, `gamedev`, and split-symbol `release_safe`; turnkey Tracy, PIX, RenderDoc, and Apple Instruments capture profiles; debugger pretty-printers for `Handle[T]` resolution and `soa` slices; CI-integrated `.lngn-repro` crash minimization.
- **Verified LngN Training & Fine-Tuning Corpus Flywheel:**
  - Automated opt-in pipeline harvesting verified tuples `(human_intent, @human_spec contracts, formatted_lngn_code, compiler_repair_trace, fuzz_audit_status)` from passing builds — filtering out unverified or low-mutation-score code to construct a zero-hallucination open LngN corpus for RAG exemplar retrieval, Gemini/Gemma LoRA adaptation, and public pretraining releases.
- **Community & RFC Governance:**
  - Formal RFC lifecycle governed by three constitutional invariants: (1) **Spec Budget Conservation Law** (`LNGN_SPEC.md <= 4,000` tokens ceiling), (2) **Pure LL(1) Conservation Law** (`0` grammar conflicts), and (3) **Zero-UB / Local-Auditability Law**.
  - Core v1.0 Long-Term Support (LTS) stability promise, plus an explicit governance RFC adopting a **GPL Runtime Library Exception** (or MIT/Apache-2.0 dual-license for `std`/runtime while keeping `lngnc` GPL-3.0) so commercial studios can link LngN static libraries into proprietary NDA console titles cleanly.

---

## 3. Measurable Exit Gates, Go/No-Go Checkpoints & Pivot Triggers

### 3.1 Quantitative Stage Exit Gate Matrix

Every gate directly operationalizes Global Constraints `G1`–`G11` from [`2026-12-30-lngn-language-design.md`](../specs/2026-12-30-lngn-language-design.md) Section 1.2. **A stage does NOT exit until every mandatory cell in its column passes in automated CI.**

| # | Metric / Exit Criterion | Spec Ref | Stage 0 Exit Gate | Stage 1 Exit Gate | Stage 2 Exit Gate | Stage 3 Exit Gate | Automated Verification Method |
| :---: | :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| **1** | **Cold-Start Spec & Pack Budget** | `G1` | `LNGN_SPEC <= 3,800` tok; `STDLIB <= 1,500`; `rosetta <= 2,000`; Total `<= 7,300` tok | Core `<= 3,800` tok (`<= 4,000` hard ceiling incl. Stage-1 summary) | Hard ceiling `<= 4,000` tok maintained | RFC CI gate enforces `<= 4,000` tok permanently | CI char/token counter (`chars / 3.5`) |
| **2** | **Grammar Locality** | `G2` | Pure LL(1): `0` conflicts, `0` left-rec, `0` undefined/unreachable rules | Pure LL(1): `0` conflicts after Stage-1 syntax additions | Pure LL(1): `0` conflicts; `lngnc1` self-parses 100% | Pure LL(1): `0` conflicts on all RFCs | Automated FIRST/FOLLOW LL(1) verifier CI gate |
| **3** | **Compiler Size & Build Latency** | §6.1 | `< 25 KLOC` Rust (3 crates); `< 10 s` clean, `<= 3 s` incremental | `< 45 KLOC` Rust (excl. LLVM); `<= 3 s` incremental (default feature) | `lngnc1 < 35 KLOC` LngN; **3-stage `SHA256(B2) == SHA256(B3)`** | Stable LTS release binaries for Linux/macOS/Windows | CI LOC meter + timing + bootstrap SHA-256 check |
| **4** | **Incremental `lngn check --json`** | `G6` | **`< 100 ms`** single-module edit (`< 50 KLOC` workspace) | **`< 50 ms`** (`<= 250 KLOC` via Salsa DB) | **`< 50 ms`** (`lngnc1` self-check on compiler repo) | **`< 50 ms`** on Starter Kit + game workspaces | CI p95 latency benchmark harness |
| **5** | **`lngn query ... --json` Latency** | §6.3 | **`< 50 ms`** p95 (`api`, `layout`, `effects`, `hole`, `callers`, `mutations`, `deps`) | **`< 25 ms`** p95 via incremental DB | **`< 25 ms`** p95 (`lngnc1`) | **`< 25 ms`** p95 via `lngn-lsp` + CLI | CI query latency benchmark |
| **6** | **Stateful `hot module` Reload** | `G7` | **`< 250 ms`** (hard `G7` spec gate; Cranelift + `@hot_state` migration) | **`< 200 ms`** production target (Salsa DB + Cranelift) | **`< 200 ms`** (`lngnc1` + Cranelift) | **`< 200 ms`** in live 3D Starter Kit game | Interactive hot-reload integration test |
| **7** | **Playable Debug FPS (`gamedev`)** | §3 T5 | `>= 60 FPS` (`<= 16.67 ms`) on 10K-body demo; `0` `<optimized out>` locals | `>= 60 FPS` on Jolt+Vulkan/SDL3 demo with NatVis/LLDB | `>= 60 FPS` across desktop & console devkits | `>= 60 FPS` on full Starter Kit game | Frame-time telemetry + LLDB/GDB inspect test |
| **8** | **Minimal AOT Runtime & WASM Size** | `G8` | Core stripped runtime **`< 32 KB`** (`0` JIT, `0 B` `TypeSchema`); bare `wasm32-webgpu` **`< 150 KB`** gz | Same (`< 32 KB` / `< 150 KB` gz) with LLVM ThinLTO | Same (`< 32 KB` / `< 150 KB` gz) under `lngnc1` | Same + WASM mod sandbox `< 64 KB` gz | CI binary-size gate on stripped outputs |
| **9** | **Release Throughput vs C11/Rust `-O3`** | §2.2 | `>= 90%` of Clang `-O3` on SoA physics/math via C11 `-O3` | **`>= 98%`** of Clang/Rust `-O3` via LLVM 22+ (`<= 3–8%` safety tax in `release_safe`, `<= 2%` in `release_fast`, `0%` in `@fp(fast)`) | `>= 98%` CPU + native AAA SPIR-V/Slang GPU parity | `>= 98%` on real 3D Starter Kit frame budget | Cross-language SoA/physics/math/shader benchmark suite |
| **10** | **Zero Hitches & Zero Hardware UB** | `G3`, `G4` | `0` GC pauses; `0` heap allocs in `/ pure`; `0` UB across all 4 profiles & 4 ISAs | Same + `0` leaks on `@linear` & stackless coroutine arenas | Same across NDA console compiler profiles | Same across shipping demo & WASM mods | Allocation-counting harness + cross-ISA UB suite |
| **11** | **Cross-ISA Bit-Exact Determinism** | `G5` | Identical SHA-256 across `x86_64`, `ARM64`, `RISC-V`, `WASM` (10K-tick rigid-body + CORE-MATH trig) | Same incl. LLVM 22+ + `@dispatch` + VLA `simd_for` + `par_reduce` | Same incl. `lngnc1` + console C11 bundles | Verified cross-play (Win/Linux/macOS/Web) 8-frame rollback | 10,000-tick multi-ISA CI hash comparison |
| **12** | **Rollback Snapshot Speed** | `G9` | **`< 0.1 ms`** flat `memcpy` save/restore on `1–2 MB` `@snapshot` state | Same + dirty-bitset delta option for `10–100 MB` worlds | Same on console unified RAM | Verified in live multiplayer rollback demo | Microbenchmark on `FixedPool` + `SnapshotSlab` |
| **13** | **Differential MIR Fuzzer Parity** | §6.1 | `>= 100,000` random valid MIR programs, **`0` mismatches** (C11 vs Cranelift vs WASM) | `>= 250,000` runs, **`0` mismatches** (4-way incl. LLVM 22+) | `>= 500,000` runs (`lngnc0` vs `lngnc1` + all backends) | Continuous `10,000`/PR + nightly `100,000` fuzz CI | Automated MIR Smith differential fuzzer |
| **14** | **Deterministic Reproducible Builds** | `G10` | Bit-identical SHA-256 output across Linux & macOS hosts | Same across Linux/macOS/Windows + hermetic sysroots | `SHA256(B2) == SHA256(B3)` cross-host bootstrap | Signed reproducible LTS release tarballs | Cross-host CI artifact SHA-256 equality check |
| **15** | **Cold-Start Gemini Fluency** | `G11` | **`>= 75%`** 1-shot (`>= 15/20`); **`>= 95%`** `<= 2` turns (`> 95%` = `>= 58/60` across 3 seeds, `>= 19/20` unique tasks) | **`>= 80%`** 1-shot; **`>= 96%`** `<= 2` turns (expanded 30-task suite incl. Stage-1 features) | Maintained on `lngnc1` compiler & AAA GPU tasks | **`>= 90%`** 1-shot with RAG/LoRA flywheel | Automated 20-Task Benchmark Harness (Section 4) |
| **16** | **Human Audit & Mutation Score** | §5.4 | **`>= 85%`** injected-bug catch rate (`<= 3 min`/150 LOC); **`>= 80%`** `lngn audit --mutate` kill score | Same across engine-binding & coroutine PRs | Applied to `lngnc1` PR reviews | Published studio case-study audit metrics | Blinded mutation + defect-injection evaluation |

### 3.2 Explicit Go/No-Go Checkpoints & Pivot/Switch Triggers

Progress between stages requires a formal **Human Lead Go/No-Go Review** signed against CI artifacts. If any threshold below trips, we execute the pre-planned fallback immediately rather than burning months on sunk-cost engineering:

| Trigger ID | Trigger Condition (Quantitative Threshold) | Diagnostic Check Before Pivoting | Mandatory Pivot / Fallback Action |
| :---: | :--- | :--- | :--- |
| **PT-1** | **Host Switch → Go 1.26** *(from [`04-prior-art-and-benchmarks.md`](../research/04-prior-art-and-benchmarks.md) §5.4)*: Stage-0 Rust incremental rebuilds exceed **`> 8 s`** despite 0 `'a` lifetimes and 0 proc-macros, **OR** architectural decision drops in-process Cranelift and Naga. | Profile `cargo build --timings` to confirm slowdown is structural rather than an accidental proc-macro or crate-graph mistake. | Freeze `CpuMIR`/`GpuMIR` wire schema; port `lngn-front` to pure **Go 1.26** (`< 1 s` rebuilds, zero `cgo`); emit C11 + WGSL/Slang text (invoking Naga/Slang CLI) + `.wasm` bytes; use split-unit Clang `-O0` + PCH as dev tier. |
| **PT-2** | **Host Switch → Zig 0.17+** *(from [`04-prior-art-and-benchmarks.md`](../research/04-prior-art-and-benchmarks.md) §5.4)*: Hermetic cross-compilation packaging in Rust/Cargo blocks Stage-1 SDK delivery for `> 4` weeks AND `zig cc` + LLVM-C is selected to replace Cargo + Cranelift + Naga. | Verify Zig post-0.17 stdlib stability so Gemini API hallucination rates remain bounded (`< 5%` host-code build errors). | Migrate host build/driver to Zig leveraging bundled `zig cc` + LLVM C API, keeping identical `CpuMIR`/`GpuMIR` and C11/WGSL/WASM emitters. |
| **PT-3** | **Syntax / Rule Revision Trigger (`> 10%` LLM Error Rate):** Cold-Start Benchmark or Stage-0 telemetry shows any single syntax rule, operator, or borrow/region rule causing **`> 10%` 1-shot failures** across tasks OR **`> 5%` unresolved failures after 2 repair turns**. | Step 1: Add/refine `E09xx` `machine_applicable` diagnostic rewrite + 2-line clarification in `LNGN_SPEC.md`/`rosetta.lngn` and re-run 3-seed sweep. | If failure persists **`> 10%`** after 2 diagnostic/doc iterations, open a pre-freeze Core v1.0 syntax/ergonomics RFC (preserving `0` LL(1) conflicts and `<= 3,800`-token budget) before locking Stage-0 Exit Gate! |
| **PT-4** | **Dev Backend Fallback (Cranelift → Split-Clang `-O0` + PCH):** Cranelift hits an unresolvable ABI, SIMD, or Windows PDB/unwind bug delaying Gate 0 by **`> 3` weeks** on a tier-1 OS. | Isolate whether bug is OS-specific (e.g., Win64 SEH/PDB) vs systemic. | Switch affected OS `debug`/`gamedev` driver to parallel split-unit **Clang `-O0` + precompiled runtime header (PCH)** immediately while keeping Cranelift active on passing hosts and filing/patching upstream. |
| **PT-5** | **GPU Escalation Trigger (Accelerate Slang/SPIR-V):** Embedded Naga exhibits **`> 1` open P0 semantic divergence** (CrossTL-class miscompile across Vulkan/Metal/DX12) OR flagship Stage-1 demo requires bindless/ray-queries early. | Reproduce minimal `GpuMIR` case via `--cpu-gpu-emulate` vs GPU readback to separate Naga bug from driver bug. | Pull Stage-2 optional `lngn toolchain add gpu-aaa` (Slang bridge / direct SPIR-V) forward into a Stage-1.5 track without blocking Stage-1 LLVM/CPU exit sign-off. |
| **PT-6** | **Spec-Budget Circuit Breaker:** Any PR or RFC pushes `LNGN_SPEC.md` above **`3,800` tokens** (Core v1) or **`4,000` tokens** (post-Stage-1 hard ceiling). | Audit token diff to check if feature belongs in `std` library rather than core syntax/semantics. | CI hard-blocks merge until feature is moved to stdlib, simplified, or non-essential wording is compacted without losing semantic precision. |

---

## 4. Empirical Cold-Start Gemini Fluency Benchmark Suite (20-Task Evaluation Protocol)

Rather than assuming Gemini will write fluent LngN on Day 1 with zero pretraining data (cf. Wu, Guha et al. 2026 *Tokenmaxxing*; SafeTrans 2025/2026), Stage 0 executes a rigorous, reproducible **20-Task Empirical Fluency Protocol** to validate Global Constraint `G11` before Stage-0 sign-off.

### 4.1 Cold-Start Prompt Pack Budget Check

Every benchmark trial pins the exact same static 3-file Cold-Start Pack in the system prompt (KV-prefix cached, consuming `< 0.8%` of a 1M-token context window) with **zero fine-tuning, zero external documentation, and zero prior LngN pretraining**:

| Artifact File | Purpose in System Prompt | Hard Char Ceiling (`chars / 3.5`) | Hard Token Budget | Status / Gate |
| :--- | :--- | :---: | :---: | :--- |
| [`docs/specs/LNGN_SPEC.md`](../specs/LNGN_SPEC.md) | Complete Core v1 syntax, 49 keywords, operators, zero-`'a` memory/arena rules, 4-bit effects, contracts, `@gpu`, top-16 `E09xx`, CLI | `<= 13,300` chars | **`<= 3,800` tokens** | Verified Wave 2A: `13,252` chars / `3,786.3` tok (PASS) |
| [`docs/specs/STDLIB_INDEX.md`](../specs/STDLIB_INDEX.md) | Hallucination-proof Core v1 stdlib module & signature index (`std.prelude`, `math`, `alloc`, `collections`, `gpu`, `io`/`net`, `ffi`) | `<= 5,250` chars | **`<= 1,500` tokens** | Enforced by Wave 2B & CI gate |
| [`docs/specs/rosetta.lngn`](../specs/rosetta.lngn) | Single parser-verified end-to-end exemplar covering all Core v1 idioms | `<= 7,000` chars | **`<= 2,000` tokens** | Enforced by Wave 2B & CI gate |
| **Combined Cold-Start Pack** | **Total static system-prompt context pinned per session** | **`<= 25,550` chars** | **`<= 7,300` tokens** | **CI Gate: FAIL if `> 7,300` tokens** |

### 4.2 The 20 Benchmark Tasks (5 Pillars × 4 Tasks)

Each task supplies a concise natural-language specification, required `module` path and `pub` function/type signatures (including `@human_spec` contracts where applicable), and an external **hidden test + fuzz suite** withheld from Gemini during generation.

#### Category A — Core Language, Algorithms & Zero-UB Math (4 Tasks)
| ID | Task Name | Core v1 Features Exercised | Hidden Verification Oracle |
| :---: | :--- | :--- | :--- |
| **T01** | **Packed Network Packet Decoder & Wrapping Checksum** | `@layout(packed)`, `be_u16`/`le_u32`, `+%`, bitwise parens (`E0215`), `.to_u16_checked()`, exhaustive `match` | Decodes valid/truncated/corrupt wire bytes; zero UB on shifts/overflows across x86/ARM/WASM. |
| **T02** | **Generic Binary Search & Partition** | `[T: Ordered]`, `Slice[T]`, explicit `.[T]`, `guard ... else`, `Option[usize]`, `requires`/`ensures` sorted contract | Handles empty, 1-element, duplicate, and boundary slices; `lngn test --fuzz` passes 10K inputs. |
| **T03** | **Structured Config Parser with `?` & `defer`** | `Result[Config, ParseErr]`, `?` propagation (no `From`), `Str`, payload `enum`, `defer { ... }` | Parses valid/malformed UTF-8 configs; verifies LIFO `defer` execution on both `Ok` and `Err` paths. |
| **T04** | **Higher-Order Effect-Polymorphic Map/Fold** | `effect E`, `fn(T) / E -> U`, `mut[acc] \|x\| { ... }` closure capture (`E0320`), `Array[T]`, explicit `Allocator` | Verifies `/ pure` fold makes `0` heap allocs and `/ alloc + E` map propagates caller effects accurately. |

#### Category B — Data-Oriented Design, SoA, Arena & Zero-`'a` Memory Safety (4 Tasks)
| ID | Task Name | Core v1 Features Exercised | Hidden Verification Oracle |
| :---: | :--- | :--- | :--- |
| **T05** | **Streaming `soa Array[Particle]` Physics Integrator** | `soa Array.[Particle].new`, `@soa_split`, `mut ps: soa Slice[Particle]`, disjoint field slices (`mut ps.pos`, `ps.vel`), `vec3` | Bit-exact step results; verified `0` heap allocations (`/ pure`) and contiguous column access. |
| **T06** | **Per-Frame Scratch `Arena` Frustum Culler** | `arena scratch(mut backing)`, single-source return `TempList[DrawCmd]`, `scratch.list.[T](cap)`, `.try_push`, `.clone_into(mut alloc)` | Zero `'a` errors; verifies overflow safety (`try_push`), reset reuse across 1,000 frames, and explicit promotion. |
| **T07** | **Portable `simd[f32, 4]` Batch Distance & Skinning Kernel** | `simd[f32, 4]`, `mask[4]`, `select`, `fma`, `reduce_add_ordered`, `mat4` column-major transform, `/ pure` | Matches scalar `@fp(strict)` reference bit-for-bit across C11, Cranelift, and WASM `v128`. |
| **T08** | **Adversarial Zero-`'a` Safety Refactor** | Diagnosing & fixing deliberate `E0340` (storing `TempSlice`), `E0342` (cross-param escape), and `E0341` (2-source return) | Prompt provides broken naive design; Gemini must refactor cleanly to `Range[usize]` / caller-provided `mut TempList` / `Handle` while keeping `/ pure`. |

#### Category C — Gameplay Graphs, Generational Handles & Executable Contracts (4 Tasks)
| ID | Task Name | Core v1 Features Exercised | Hidden Verification Oracle |
| :---: | :--- | :--- | :--- |
| **T09** | **Cyclic Target-Lock & Chain-Lightning Combat** | `Pool[Enemy]`, 64-bit `Handle[Enemy]`, `get`/`get_mut` (`Option.Some(mut e)`), call-site `mut`, `requires`/`ensures` + `old()` | Survives mid-chain despawns (stale handles cleanly yield `Option.None`), cycles, and empty pools. |
| **T10** | **Dense `soa Pool[Unit]` + Parallel Spatial Broadphase** | `soa Pool[Unit]`, `par_for mut u in ...`, `par_reduce` index-ordered sum, obeying `E0430`/`E0431` | Zero data races; identical output across 1-thread (WASM fallback) and multi-thread runs. |
| **T11** | **Invariant-Protected Inventory & Crafting Ledger** | `invariant @human_spec:` on `Inventory`, module-private writes via `mut self` (`E0706`), `interface` + `impl` contract inheritance, `test` + `fuzz` | Rejects negative counts/over-capacity transfers; `lngn audit --mutate` achieves `>= 85%` mutant kill rate. |
| **T12** | **Hierarchical Scene Graph Transform Propagator** | `Pool[Node]` with parent/child `FixedArray[Handle[Node], 8]`, `arena scratch(mut backing)` BFS queue, cycle guard, `mat4` multiply | Correctly updates deep hierarchies, gracefully breaks accidental cycles without infinite loop or UAF. |

#### Category D — Unified CPU+GPU Compute & Graphics Pipelines (4 Tasks)
| ID | Task Name | Core v1 Features Exercised | Hidden Verification Oracle |
| :---: | :--- | :--- | :--- |
| **T13** | **Tiled Light-Culling Compute Shader + Pipeline** | `@layout(gpu)` (`vec4` packing avoiding `E0504`), `@bind_group(set: 0)`, `@gpu(compute, workgroup: [64, 1, 1])`, `@workgroup let mut`, `workgroup_barrier()` (`E0515`), `pipeline` | Validates through WGSL→Naga (SPIR-V + MSL + HLSL + WGSL) with 0 warnings; passes `--cpu-gpu-emulate`. |
| **T14** | **GPU Particle Advection & Atomic Compaction** | `@storage(read_write) GpuSlice[Particle]`, `@uniform GpuRef[SimParams]`, `@push_const`, GPU atomic counter, `pipeline` | Emits valid PSO manifest; `--cpu-gpu-emulate` matches reference compaction counts and zero OOB traps. |
| **T15** | **Textured PBR Vertex + Fragment Graphics Pipeline** | `@gpu(vertex)`, `@gpu(fragment)`, `@builtin(vertex_id)`/`@builtin(frag_coord)`, shared `@layout(gpu)` structs, graphics `pipeline` (`targets`/`depth`/`blend`/`cull`/`topology`) | Compiles cleanly through Naga to all 5 shader formats; CPU/GPU struct offsets verified identical via `lngn query layout`. |
| **T16** | **Workgroup Parallel Prefix-Sum (Blelloch Scan)** | `@workgroup` shared tile, strict uniformity verification (`E0515`), wrapping `+%` indexing, `workgroup_barrier()` | Passes static uniformity verifier AND matches CPU exclusive-scan oracle bit-for-bit under `--cpu-gpu-emulate`. |

#### Category E — Determinism, Rollback Snapshots, C FFI & Stateful Hot-Reload (4 Tasks)
| ID | Task Name | Core v1 Features Exercised | Hidden Verification Oracle |
| :---: | :--- | :--- | :--- |
| **T17** | **`@deterministic` Lockstep Ballistics & Trig Sim** | `@deterministic module`, default `@fp(strict)`, CORE-MATH `std.math.sin`/`cos`/`atan2`, explicit `fma`, `OrderedMap` | 1,000-tick simulation produces bit-identical SHA-256 hashes across C11, Cranelift, and Direct WASM. |
| **T18** | **`@snapshot` Rollback Fighter State & Slab** | `@snapshot struct`, `FixedPool[Projectile, 64]`, `SnapshotSlab[4096]` + `SlabRef[Hitbox]`, zeroed padding (`E0620`) | Save/restore via raw `memcpy` replays 8 frames bit-identically; `lngn query layout` confirms `snapshot_compatible: true`. |
| **T19** | **Safe C FFI Middleware Wrapper** | `@layout(c)` struct, `@tag(u32)` enum, `extern "C"` with `@fp_guard`, `/ unsafe + io` confined inside safe RAII wrapper | Links and passes against real C11 mock library; verifies `MXCSR`/`FPCR` restoration after dirty C callee. |
| **T20** | **`hot module` Live Gameplay State & Migration** | `hot module`, `@hot_state` with `@formerly("old_name")` & defaults, `FnHandle[Sig]` (avoiding `E0610`) | Harness compiles v1 → populates live state → hot-swaps v2 → asserts preserved fields, migrated rename, initialized default, and patched `FnHandle` dispatch. |

### 4.3 Evaluation Protocol, Target Thresholds & Telemetry Loop

1. **Controlled Run Configuration:**
   - **Isolation:** Each task runs in a fresh, stateless API conversation with `temperature = 0.2`, pinned exclusively to the `<= 7,300`-token Cold-Start Pack plus JSON tool schemas for `lngn check --json`, `lngn check --fix-safe --json`, `lngn query <kind> --json`, and `lngn test --json` (public smoke test only; hidden evaluation tests run post-submission).
   - **Statistical Power:** Run **3 independent seeds × 20 tasks = 60 trials** per benchmark sweep on the current frontier Gemini model (plus optional local open-weight Gemma comparison).
2. **Primary Fluency & Efficiency Thresholds:**
   - **1-Shot Pass Rate (`Turn 0`, before any compiler feedback):** **`>= 75%`** (`>= 15/20` unique tasks and `>= 45/60` trials passing compile + hidden tests).
   - **2-Turn Compiler-in-the-Loop Pass Rate (`<= 2` repair turns using `lngn check --json` + `lngn query`):** **`>= 95%`** unique tasks (`>= 19/20`) AND **`> 95%`** overall trials (`>= 58/60` = `96.7%`, satisfying `G11`).
   - **Trajectory Token Cost (Wu, Guha et al. 2026 metric):** Track total `(prompt_delta + completion)` tokens across turns until passing, benchmarked against the same 20 tasks written in Rust and C++20; target **`< 0.75×` Rust trajectory tokens**.
3. **Human Audit Speed & Anti-Overconfidence Evaluation (Countering Kaufman et al. 2026):**
   - Take 20 compiling Gemini solutions and inject **10 realistic subtle defects** (e.g., off-by-one hitbox bound, stale-handle skip, missing `NaN` guard, silent allocation attempt, tautological `ensures result == result`, GPU padding bug).
   - Measure blinded human review performance using LngN's audit toolchain (`lngn diff --spec-only` → `lngn test --fuzz` → `lngn audit --mutate`).
   - **Target:** **`>= 85%` defect detection rate** (vs. Kaufman et al.'s `49.0%` baseline on LLM assertions), **`<= 3 min` median audit time per 150-LOC module**, and **`>= 80%` mutation kill score**.
4. **Negative-Transfer Telemetry Flywheel (`E09xx` Expansion):**
   - Log every Turn-0 diagnostic as `(task_id, error_code, category, offending_token_span, resolved_on_turn)`.
   - **Auto-Expansion Rule:** Any unmapped foreign-language habit accounting for `>= 2%` of Turn-0 errors (e.g., Go `:=`, Python `len(x)` free function, Rust `let ref`, C++ `std::move(x)`) is added to the `E09xx` error-recovery catalog (`E0931+`) with a `machine_applicable` rewrite—strictly outside the formal LL(1) grammar so foreign syntax is *always* rejected and deterministically repaired.
   - **Escalation Rule:** Any LngN rule causing `> 10%` Turn-0 failures or `> 5%` Turn-2 failures trips **Pivot Trigger PT-3**.

---

## 5. Engineering Risk Register (Top 10 Risks)

| ID | Risk | Category | Likelihood | Impact | Early Warning Signal | Concrete Mitigation & Fallback |
| :---: | :--- | :--- | :---: | :---: | :--- | :--- |
| **R01** | **Multi-Backend Semantic Divergence** across C11, Cranelift, WASM, and Stage-1 LLVM (FMA contraction, shifts, `sdiv`/0, struct padding). | Technical / Compiler | High | Critical | Any non-zero mismatch in Differential MIR Fuzzer or cross-ISA 10K-tick SHA-256 hash drift. | Freeze `CpuMIR` total zero-UB semantics before adding backends; emit compiler-guarded C11 pragmas + mandatory `compile_commands.json` flags; run `10,000`/PR and `100,000`/night differential MIR fuzzing as a blocking CI gate. |
| **R02** | **Cold-Start Negative-Transfer Plateau** (`Pass@2 < 95%` from `[T]`, `Type.{}`, `/ eff`, or `RegionId` `E0341`/`E0342` friction). | AI Co-Authoring | Medium | High | 20-Task Benchmark 1-shot `< 65%` or 2-turn `< 95%`; recurring `E0341`/`E0342`/`E09xx` retries. | Ship top-30 `E09xx` `machine_applicable` rewrites + `--fix-safe`; refine `LNGN_SPEC.md`/`rosetta.lngn` using telemetry; enforce **PT-3** (`> 10%` failure triggers pre-freeze syntax RFC). |
| **R03** | **"Roc Rust Trap" in Stage-0 Compiler** (compile-time creep, accidental `'a` lifetimes in AST/HIR, crate/proc-macro bloat). | Technical / Velocity | Medium | High | Incremental `cargo test` exceeds `4 s`; `'a` appears in `lngn-front` AST/HIR structs; LOC climbs past `20 KLOC` early. | Enforce CI lint checks: zero `'a` in AST/HIR/MIR, zero proc-macros, 3-crate cap, `lld`/`mold`, LLVM strictly `--features llvm`. If incremental builds exceed `8 s`, execute **PT-1** (Go 1.26 port). |
| **R04** | **WGSL/Naga Feature Ceiling & Cross-Driver GPU Quirks** (CrossTL MSL fast-math/wrap bugs, Naga crashes, early need for bindless/RT/mesh). | Hardware / GPU | Medium | High | GPU readback diverges from `--cpu-gpu-emulate`; Naga rejects valid `GpuMIR`-emitted WGSL; studio demo blocked on bindless. | Emit canonical WGSL with explicit IEEE precise defaults; verify every shader with `--cpu-gpu-emulate` + Naga validation across all 5 targets; trip **PT-5** to accelerate Stage-2 Slang/Direct SPIR-V bridge if `> 1` P0 Naga divergence opens. |
| **R05** | **C++ Middleware ABI Drift** (`Jolt Physics`, `PhysX`, `Wwise` compile-flag or template layout changes silently breaking bindings). | Game Production | High | High | Silent memory corruption or test crashes after upstream C++ library upgrades (`JPH_DOUBLE_PRECISION`, etc.). | Never parse raw C++ in `lngnc`; require `lngn cxx-bridge` to emit compile-time C++ `static_assert(sizeof(...))` and `offsetof(...)` checks against real headers so ABI drift fails at C++ compile time. |
| **R06** | **Stateful `hot module` Corruption or Quiescent Deadlock** (semantic unit changes, 2× transient pool RAM spikes, worker thread hang at reload barrier). | Game Production | Medium | Medium | Reload latency `> 250 ms`, OOM during large `Pool` migration, or worker stall during `--hot` stress tests. | Enforce `E0610` (`FnPtr` ban in `@hot_state`), frame-boundary quiescent drain with `500 ms` watchdog abort + rollback, explicit `@formerly("old")` renames, and deterministic default reset + console warning on incompatible type changes; strip to `0 B` in `release_*`. |
| **R07** | **Cross-ISA FP & Bivariate Transcendental Slowdowns / Desync** (third-party C DLL toggling MXCSR FTZ/DAZ, or Ziv slow paths in `f64 pow`/`atan2`). | Hardware / Determinism | Medium | High | Cross-ISA SHA-256 diverges after FFI call, or frame spikes inside `@deterministic` `f64` math loops. | Mandate `@fp_guard` on untrusted `extern "C"` boundaries (`~2–5 ns` MXCSR/FPCR check/restore); pin CORE-MATH / LLVM-libc `std.math` (ARITH 2026 bounded univariate paths); document `std.math.fast` + lexical `@fp(fast)` for VFX/audio/rendering. |
| **R08** | **Overconfident Human Review & Silent AI Safety Bypasses** (tautological AI contracts passing eyeball review, or Gemini sneaking in `/ unsafe`/`@unchecked`). | AI Co-Authoring / Security | High | Critical | `lngn audit --mutate` kill score `< 80%`, or PRs adding `/ unsafe` / `@unchecked` / weakening `@human_spec` contracts. | Protect `@human_spec:` clauses with tooling lock; make `lngn diff --spec-only` + `lngn test --fuzz` + `lngn audit --mutate` mandatory pre-merge gates; forbid Gemini from introducing `/ unsafe` or `@unchecked` without explicit human ticket approval. |
| **R09** | **NDA Console Toolchain Friction & GPL-3.0 Static Runtime Licensing** (proprietary console C11 SIMD gaps; GPL-3.0 static stdlib linking conflicts with closed console titles). | Hardware / Legal | Medium | High | Console vendor compiler fails to vectorize C11 loops (`< 85%` peak) or studio legal review flags GPL-3.0 static runtime linking. | Emit `restrict`-qualified C11 + vendor SIMD intrinsics headers (`<immintrin.h>`, `<arm_neon.h>`) in `--emit-bundle` and support LLVM bitcode for Sony/Nintendo/Xbox Clang; schedule Stage-3 Governance RFC granting a **GCC-style Runtime Library Exception** (or MIT/Apache-2.0 stdlib license) while keeping `lngnc` GPL-3.0. |
| **R10** | **Stage-2 Self-Hosting Bootstrap Non-Determinism or Scope Creep** (hash-map ordering/timestamps breaking `B2 == B3`, or attempting to rewrite LLVM/Naga). | Technical / Schedule | Medium | Medium | `SHA256(B2) != SHA256(B3)` during Stage-2 bring-up, or `lngnc1` LOC exceeding `35 KLOC`. | Enforce `OrderedMap`, canonical relative paths, sorted symbols, and zero embedded timestamps from Stage-0 (`G10`); strictly limit `lngnc1` to frontend + MIR + C11 emitter while bridging Cranelift/LLVM/Naga via clean `extern "C"` static libs. |

---

## 6. Human Author + Gemini Co-Development Operating Playbook

This playbook defines the concrete day-to-day engineering rhythm for a **1-Human Lead + Gemini Co-Author** team building LngN from Day 0 through Stage 3.

### 6.1 Kicking Off Stage 0 (Task-by-Task TDD Execution)
1. **Anchor Every Session to the Locked Spec & Plan:** Start every coding session by loading [`2026-12-30-stage0-compiler-plan.md`](./2026-12-30-stage0-compiler-plan.md) and the relevant section of [`2026-12-30-lngn-language-design.md`](../specs/2026-12-30-lngn-language-design.md). Execute **strictly one Task per PR/branch** (`<= 800` net LOC per PR so human review stays sharp).
2. **Strict Red → Green → Harden Cycle:**
   - **Red:** Gemini writes the exact failing unit/integration test specified in the Stage-0 task (including the pinned `Review Focus` adversarial tests) and runs `cargo test` to prove the failure.
   - **Green:** Gemini implements the minimal DOD/Index-Arena Rust code (0 `'a` in AST/HIR/MIR, 0 proc-macros) to make the tests pass.
   - **Harden:** Run `cargo clippy --all-targets -- -D warnings` (enforcing `clippy::wildcard_enum_match_arm`), verify clean/incremental compile times (`< 3 s`), run the Differential MIR Fuzzer once MIR/backends exist, and commit with a clear task-scoped message.
3. **Zero Silent Spec Drift Rule:** If an implementation edge case reveals an ambiguity in [`2026-12-30-lngn-language-design.md`](../specs/2026-12-30-lngn-language-design.md), Gemini **stops and raises a 5-line Spec Clarification Note** to the human lead rather than silently inventing undocumented behavior.

### 6.2 Daily Co-Authoring Loop (Once Stage-0 `lngn` CLI Is Live)
When authoring LngN standard library modules, demos, bindings, or Stage-2 `lngnc1` compiler code, Gemini follows the **Compiler-Oracle Two-Pass Loop** (zero blind grep thrashing):
1. **Context Pin:** Keep the Cold-Start Pack (`LNGN_SPEC.md` + `STDLIB_INDEX.md` + `rosetta.lngn`, `<= 7,300` tokens) pinned in system prompt.
2. **Query Before Writing:** Run `lngn query api <module> --json`, `lngn query layout <Type> --json`, and `lngn query deps --json` (`< 50 ms` each) instead of reading large implementation files or guessing signatures.
3. **Draft with Explicit `_?` Holes:** Where a complex generic type or handle projection is uncertain, emit `_?` and resolve it cleanly via `lngn query hole <file>:<line>:<col> --json` (zero streaming-abort overhead on hosted Gemini APIs).
4. **Verify & Auto-Repair:** Run `lngn check --json --fix-safe` (deterministic `E09xx`/`E0215` fixes), `lngn fmt`, and `lngn test --fuzz --cpu-gpu-emulate --json`. Fix all diagnostics within `<= 2` turns before surfacing the diff to the human lead.

### 6.3 The 5-Minute Anti-Overconfidence Human PR Review Protocol
Grounded directly in Kaufman et al. (2026) and CodeRabbit (2025), the human lead **never** reviews AI PRs by skimming prose explanations or raw bodies from top to bottom. Every PR goes through this exact 5-step mechanical gate:

1. **Audit Surface & Specs First (`~60 s`):** Run `lngn diff --spec-only` to inspect *only* changed function signatures, 4-bit capability masks (`/ pure|alloc|io|gpu|unsafe`), `@layout(...)`, `@deterministic`, and `requires`/`ensures`/`invariant` clauses. Verify zero unauthorized edits to `@human_spec:` contracts.
2. **Audit Safety & Trust Boundaries (`~60 s`):** Grep the diff for `unsafe`, `@unchecked`, `extern "C"`, and `@fp(fast)`. Every single occurrence must have a concrete justification and (for `extern "C"`) an `@fp_guard` audit.
3. **Check Mechanical Falsification (`~60 s`):** Inspect CI output for `lngn test --fuzz` (`0` counterexamples), **`lngn audit --mutate`** (`>= 80%` mutant kill score—immediately catching tautological AI assertions!), `lngn audit --check-traces` (`0` leftover `debug_trace!`), and Differential MIR Fuzzer (`0` mismatches).
4. **Scan Hot-Loop Dataflow (`~90 s`):** Read changed gameplay/engine function bodies focusing strictly on local visual signals: call-site `mut` arguments, `Arena` scopes, `soa` column projections, and `Handle` `Option.None` branches—fully verifiable in one file without jumping across headers.
5. **Approve or Issue Targeted Spec Fix (`~30 s`):** If behavior is wrong, update the `@human_spec` contract or add a failing inline `test` case and hand back to Gemini—never manually patch around a broken spec.

### 6.4 Decision-Making Boundaries (Human Lead vs. Gemini Co-Author)

| Decision / Work Domain | Human Lead Engineer | Gemini (AI Co-Author) | Non-Negotiable CI Gate |
| :--- | :--- | :--- | :--- |
| **Core Architecture, Constraints (`G1`–`G11`) & Grammar Changes** | **Owner & Final Approver** | Proposes RFCs & runs LL(1)/token impact checks | `verify_grammar.py` (`0` LL(1) conflicts) + `<= 3,800`/`4,000` tok check |
| **`@human_spec:` Contracts & Behavioral Intent** | **Authors / Approves** | Implements bodies & proposes supplementary invariants | Tooling blocks unapproved AI edits to `@human_spec:` lines |
| **Stage-0..2 Compiler Tasks, Stdlib, Tests & `E09xx` Rules** | Reviews PRs via 5-Min Audit Protocol | **Primary Implementer** (strict TDD against locked specs) | `cargo test`, `clippy::wildcard_enum_match_arm`, `lngn fmt --check` |
| **`/ unsafe`, `@unchecked`, `extern "C"` & Memory/FFI Audits** | **Mandatory Sign-Off** | Minimizes & isolates inside audited wrappers + `cxx-bridge` | Static capability mask check (`E0412`) + `static_assert` ABI checks |
| **Differential Fuzzing, Benchmarks & Cold-Start Fluency Sweeps** | Reviews trend reports & signs Exit Gates | **Runs Harnesses**, minimizes counterexamples, proposes fixes | `0` diff-fuzzer mismatches; `0` cross-ISA SHA-256 drift |
| **Stage Exit Go/No-Go Calls, Pivot Triggers (PT-1..6) & Licensing** | **Sole Decision Maker** | Gathers telemetry & prepares fallback execution plans | Exit Gate Matrix artifacts archived per milestone tag |
