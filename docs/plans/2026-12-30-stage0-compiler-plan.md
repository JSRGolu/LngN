# LngN Stage-0 Compiler Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the complete Stage-0 Core v1 LngN compiler (`lngnc0`) as a lean, zero-UB, deterministic vertical slice compiling Core v1 `.lngn` programs through frozen `CpuMIR`/`GpuMIR` to Strict C11, Cranelift, WGSL->Naga, and Direct WASM with full AI-native JSON diagnostics and semantic queries.

**Architecture:** Three-crate Data-Oriented Design (DOD) Index-Arena Rust workspace (`lngn-front`, `lngn-back`, `lngn-cli`) where all AST, HIR, symbol, type, and MIR nodes live in flat `Vec<T>` arenas indexed by `u32` newtype IDs with zero `'a` lifetimes and zero procedural macros. `lngn-front` executes single-pass lexing, pure LL(1) parsing, DAG module resolution, bidirectional typing/monomorphization, canonical layouts, second-class `RegionId`/borrow/arena/`@snapshot` verification, 4-bit effect/`@deterministic`/contract checking, and lowering to frozen dual-dialect SSA `CpuMIR`/`GpuMIR`. `lngn-back` emits Strict C11 (`--emit-bundle`), Cranelift native objects/JIT with dev-only `hot module` reload, WGSL->Naga shaders (`SPIR-V`/`MSL`/`HLSL`/`GLSL`/`WGSL`) plus CPU GPU emulation, Direct WebAssembly 2.0/3.0, and runs a Differential MIR Fuzzer across all CPU backends.

**Tech Stack:** Rust 2024 edition (`rustc >= 1.85`, verified on `rustc 1.100.0`), `lld`/`mold` linker; `lngn-front` (`std`-only, zero external crates, hand-written deterministic JSON writer); `lngn-back` (`cranelift-codegen`, `cranelift-frontend`, `cranelift-module`, `cranelift-object`, `cranelift-jit`, `naga` with `default-features = false` + `wgsl-in`/`spv-in`/`spv-out`/`msl-out`/`hlsl-out`/`glsl-out`/`wgsl-out`, `wasm-encoder`, `wasmparser`, `object`, `target-lexicon`, plus `[features] llvm = []` Stage-1 stub); `lngn-cli` (`std` + `lngn-front` + `lngn-back`, hand-written CLI parser — strictly zero `clap`/`serde_derive`/proc-macros in core crates per Section 6.1 Rule 2); C11 core runtime (`runtime/c/`) with CORE-MATH/LLVM-libc transcendentals; host `clang`/`gcc` and `node`/`wasmtime` CLI for C11/WASM execution in differential tests.

**Spec:** `docs/specs/2026-12-30-lngn-language-design.md`

---

## Global Constraints

Every task in this plan implicitly inherits all locked constraints from `docs/specs/2026-12-30-lngn-language-design.md` (Sections 1.2, 1.4, 3, and 6.1):

- **3-Crate DOD Architecture & KLOC Ceiling:** Exactly 3 workspace crates (`lngn-front`, `lngn-back`, `lngn-cli`), Stage-0 total `< 25 KLOC`, linked with `lld`/`mold`; LLVM 22+ is strictly deferred to Stage 1 behind `--features llvm`.
- **Zero `'a` Lifetimes in AST/HIR/MIR:** All nodes, types, symbols, and MIR instructions live in flat `Vec<T>` arenas indexed by strongly typed `u32` newtypes (`NodeId`, `ExprId`, `StmtId`, `PatId`, `TypeId`, `SymId`, `ModuleId`, `MirFuncId`, `MirBlockId`, `MirInstId`, `MirValId`, `FileId`, `StrId`).
- **Zero Procedural Macros in Core Crates:** No `#[derive(...)]` proc-macro crates (`clap`, `serde_derive`, `thiserror`) in `lngn-front`, `lngn-back`, or `lngn-cli`; use the hand-written CLI parser and hand-written deterministic JSON serializer so clean builds stay `< 10 s` and incremental rebuilds `~1–3 s`.
- **Exhaustive Match Enforcement:** `#![deny(clippy::wildcard_enum_match_arm)]` enabled in all 3 crates.
- **G1 Cold-Start Spec Budget:** `docs/specs/LNGN_SPEC.md` strictly `<= 3,800` tokens (`<= 4,000` ceiling; `<= 13,300` chars).
- **G2 Pure LL(1) Grammar Locality:** 100% context-free LL(1) grammar (`228` non-terminals, `492` productions, `111` terminals, `49` reserved keywords, `0` undefined/unreachable/unproductive rules, `0` left-recursion, `0` LL(1) conflicts, `0` symbol-table feedback).
- **G3 Zero Hidden Frame-Time Hitches:** `0` tracing GC pauses, `0` implicit ARC atomics, `0` hidden CoW copies; `/ pure` functions statically guaranteed `0` heap allocations (explicit `mut scratch: Arena` bump ops and `arena s(mut backing)` / `arena sub(mut outer)` are `/ pure`; heap `Allocator` ops and `arena s(mut alloc, bytes)` require `/ alloc`).
- **G4 Zero Hardware Undefined Behavior Across All 4 Profiles:** Four canonical profiles (`debug`, `gamedev`, `release_safe` default for `--release`, `release_fast`) with `0` UB for int overflow (trap in `debug`/`gamedev`/`release_safe`, defined two's-complement wrap in `release_fast`), div/rem by `0` or `T.MIN / -1` (trap in all profiles), overshifts (mask mod bitwidth), float-to-int casts (`.to_<I>_sat()` clamps with `NaN -> 0`, `.to_<I>_checked()` returns `Option`, no `.to_<I>_trunc()` on floats), unaligned `@layout(packed)` accesses, and uninitialized reads (`E0305`). Stripped `requires`/`ensures`/`invariant` clauses NEVER become unchecked UB hints.
- **G5 Cross-ISA Determinism (`@fp(strict)` Default):** `@fp(strict)` is the language-wide default (`FE_TONEAREST`, subnormals preserved, zero auto-FMA contraction, no algebraic reassociation, canonical quiet NaN `0x7FC0_0000`/`0x7FF8_0000_0000_0000` at bitcast boundaries, built-in CORE-MATH/LLVM-libc `std.math` transcendentals, never OS `libm`). Lexical `@fp(fast)` forbids mutating global `MXCSR`/`FPCR`. `@deterministic` transitively bans `@fp(fast)`, `io`, `gpu`, `unsafe`, ptr-to-int casts, unordered maps, and unverified indirect/generic calls (`E0425`).
- **4-Bit Capability Lattice:** Strictly 4 bits (`pure = 0b0000`, `alloc = 0b0001`, `io = 0b0010`, `gpu = 0b0100`, `unsafe = 0b1000`, single-level `effect E`, dev-only `debug_trace!` stripped to 0 instructions in `release_*`).
- **G6 Sub-100 ms AI Check Latency:** Incremental `lngn check --json` completes in `< 100 ms` on single-module edits (`< 50 KLOC` workspace); `lngn query ... --json` completes in `< 50 ms`.
- **G7 Sub-250 ms Stateful Hot-Reload & 0B Release Strip:** Dev-tier Cranelift rebuild + frame-boundary `hot module` swap completes in `< 250 ms` with `@hot_state` field-by-name migration; `TypeSchema` and `FnHandle` dispatch tables strip to **0 bytes** in `release_safe`/`release_fast`.
- **G8 Minimal AOT Release Runtime:** Core shipping runtime `< 32 KB` stripped; bare `wasm32-webgpu` shell `< 150 KB` gzipped.
- **G9 Fast Rollback Snapshots:** `@snapshot` structs are transitively pointer-free with zero-initialized padding bytes enabling `< 0.1 ms` flat `memcpy` save/restore for `<= 1–2 MB` states.
- **G10 Deterministic Reproducible Builds:** Canonical `/`-separated relative paths, zero timestamps, sorted symbols and module DAGs yielding bit-identical artifacts across hosts.
- **G11 Cold-Start AI Fluency & Stage-1/2 Scope Boundary:** Targets `> 95%` pass rate within `<= 2` repair turns given only `docs/specs/LNGN_SPEC.md`, `docs/specs/STDLIB_INDEX.md`, and `lngn check --json`. Explicitly deferred out of Stage 0: LLVM 22+ (`--features llvm`), `@linear`, VLA `simd_for`/`@dispatch`, Verse coroutines (`suspends` 5th bit), `@derive`/`TypeInfo`, Salsa DB (Stage 1), and Direct SPIR-V/Slang/self-hosting `lngnc1` (Stage 2).
- **Strict Anti-Goals:** No preprocessor/macros, no `'a` lifetime annotations, no `using`/ADL/overloading, no implicit numeric coercions, no mutable process globals or implicit `context.temp`, and `E09xx` rules live strictly in error recovery (never silently accepting foreign syntax).

---

## Review Focus

Six high-risk failure modes implied by the specification that could silently corrupt safety, determinism, or ABI parity if implemented naively — each pinned to a specific named test in its owning task:

1. **Cross-Parameter `RegionId` Escape (`E0342`) & `Arena`-Counted Single-Source Return (`E0341`):** Treating `Param(i)` regions as totally ordered or excluding `Arena` from borrowed-view return source counting allows `out = a.slice.[i32](4)` / `out = src` cross-parameter UAF or returning `temp_list.as_slice()` disguised under another borrowed param. -> Pinned by `test_region_cross_param_and_arena_multi_source_return` in **Task 7**.
2. **Delimiter-Stack `NL` Inside Nested Closures in Call Args, Chained Tuple Access (`t.1.0`) & EOL Open Ranges (`0..`):** Naive paren-depth newline suppression swallows statement separators inside multi-statement `{ ... }` closures passed inside `for_each(...)`; naive float lexing mislexes `t.1.0` as `t`, `.`, `FLOAT_LIT(1.0)`; and including `..` in `CONT_AFTER` merges `let r = 0..\nlet y = 1`. -> Pinned by `test_lexer_nested_closure_nl_tuple_chain_and_eol_range` (**Task 2**) and `test_parse_nested_closure_in_call_and_chained_tuple` (**Task 3**).
3. **`MutSlice` Non-`mut` Parameter Bypass (`E0311`), External `invariant` Field Writes (`E0706`) & `?` Early-Return Cleanup Order:** Accepting `fn f(xs: MutSlice[i32])` bypasses call-site `mut`; writing `e.hp = -1.0` outside `Enemy`'s defining module bypasses `invariant`; and misordering `?` skips `defer`, `arena` resets, or `ensures` (with `result` bound to `Err`/`None`). -> Pinned by `test_mut_slice_param_rejected_e0311` (**Task 7**), `test_invariant_external_write_e0706_and_contract_rules` (**Task 8**), and `test_mir_try_early_return_runs_defer_arena_ensures_order` (**Task 9**).
4. **C11 Implicit FMA Contraction Leakage & Signed-Overflow/Shift/Div/NaN-Cast Hardware UB:** Omitting either compiler-guarded FP pragmas (`#pragma STDC FP_CONTRACT OFF` / `#pragma fp_contract(off)`) or per-compiler `compile_commands.json` flags (`-ffp-contract=off -fno-strict-aliasing` / `/fp:precise`), or emitting signed C wrap arithmetic / unguarded `INT_MIN / -1` / raw float-to-int casts, silently breaks G4 and G5 across GCC/Clang/MSVC. -> Pinned by `test_c11_strict_fp_pragmas_flags_and_zero_ub_codegen` in **Task 10**.
5. **WGSL GPU Safe Lowering vs. `--cpu-gpu-emulate` Traps & `@layout(gpu)` `vec3` 12B/Align-16 `std430` Padding:** WGSL/SPIR-V lack hardware trap instructions so `GpuMIR -> WGSL/Naga` must clamp OOB bounds, guard division via `select(1, b, b != 0)`, and preserve wrapping ints while `--cpu-gpu-emulate` traps deterministically on CPU; simultaneously `@layout(gpu)` must pack a following scalar at offset 12 after `vec3` (size 12, align 16), round struct size/array stride to 16B, and emit `E0504` on implicit `vec3`/uniform padding traps. -> Pinned by `test_layout_gpu_vec3_12b_align16_and_e0504_trap` (**Task 6**) and `test_wgsl_naga_safe_lowering_vs_cpu_emulate_traps` (**Task 12**).
6. **`hot module` `@hot_state` Migration, `FnPtr` Ban (`E0610`), Deleted `FnHandle` Dev Trap & 0B Release Strip:** Permitting `FnPtr` in `@hot_state` causes dangling pointers after reload; broken `@formerly("old")` drops live state; calling a deleted `FnHandle` target must trap with `"FnHandle target removed in reload"` in `debug`/`gamedev`; and `release_safe`/`release_fast` must strip `TypeSchema` and `FnHandle` tables to `0` bytes. -> Pinned by `test_hot_state_rejects_fnptr_e0610` (**Task 7**) and `test_hot_reload_migration_deleted_fnhandle_and_release_zero_bytes` (**Task 11**).

---

## File Structure

```text
Cargo.toml                                     # Workspace root: 3 crates (lngn-front, lngn-back, lngn-cli), Rust 2024
.cargo/config.toml                             # lld/mold linker configuration for fast incremental builds

crates/lngn-front/                             # Crate 1: std-only frontend, checker, MIR, JSON diagnostics & query oracle
├── Cargo.toml                                 # Zero external dependencies, zero proc-macros
└── src/
    ├── lib.rs                                 # #![deny(clippy::wildcard_enum_match_arm)], FrontendSession incremental API
    ├── arena.rs                               # Flat Arena<Id, T>, u32 newtype IDs, String Interner (StrId)
    ├── source.rs                              # SourceMap, Span, LineCol, canonical path normalizer, pure-Rust SHA-256
    ├── json.rs                                # Hand-written deterministic JSON writer (sorted keys, zero proc-macros)
    ├── diag.rs                                # Diagnostic/DiagBag, Section 6.4 JSON schema, --fix-safe applier, E0901..E0930 catalog
    ├── token.rs                               # 49 keywords, operators, NL/Semi/Eof, Trivia, ForeignTokenKind
    ├── lexer.rs                               # Single-pass UTF-8 lexer: delimiter-stack NL, CONT_AFTER, post-'.' INT_LIT, r"..."
    ├── ast.rs                                 # Zero-'a flat AST arenas (Decl, Stmt, Expr, Pat, TypeExpr, Attr, Contract, Pipeline)
    ├── parser.rs                              # Pure LL(1) parser (228 NTs), E0215 bitwise hygiene, E09xx recovery, --partial sealer
    ├── module_loader.rs                       # lngn.toml + src/ DAG loader, deterministic sort, E0130 cycle detection
    ├── resolve.rs                             # SymTable, std.prelude / E0109 universe shadow, E0115 pub rules, extern "C", E0240 coherence
    ├── types.rs                               # TypeTable, primitives/endian/math/SIMD/2nd-class/soa/Pool/Handle/GPU, monomorph cache
    ├── layout.rs                              # default / @layout(c|packed|gpu) layout engine (vec3 12B/align-16, E0503/E0504, 4 KiB soa stagger)
    ├── const_eval.rs                          # Strictly pure compile-time const evaluator (--max-const-steps=1_000_000, E0270)
    ├── hir.rs                                 # Zero-'a flat typed HIR arena, auto-view coercions, HoleRecord storage
    ├── typeck.rs                              # Bidirectional typeck, explicit casts, E0231/E0242/E0260/E0261/E0280/E0710, monomorphization
    ├── borrow.rs                              # MVS/E0305/E0310/E0311/E0312/E0315/E0320, Storable E0340, RegionId E0341/E0342, @snapshot E0620, @hot_state E0610, E0505
    ├── effects.rs                             # 4-bit EffectMask (E0412), @fp(strict|fast), @deterministic (E0425), par_for (E0430/E0431), contracts (E0702/E0703/W0705/E0706)
    ├── mir.rs                                 # Frozen CpuMIR & GpuMIR opcodes (Section 6.2), BuildProfile, PipelineManifest, TypeSchemaDesc
    ├── lower_mir.rs                           # HIR -> CpuMIR/GpuMIR lowering (4 profiles, ? cleanup order, soa dense cols, zero-pad @snapshot)
    ├── mir_verify.rs                          # Static SSA verifier + GpuMIR legality/no-recursion (E0510)/uniformity (E0515) verifier
    └── query.rs                               # Sub-50 ms Section 6.5 JSON oracle (api, layout, effects, callers, mutations, deps, hole)

crates/lngn-back/                              # Crate 2: 4 Stage-0 backends, CPU-GPU emulator, SPIR-V reflector, MIR fuzzer
├── Cargo.toml                                 # cranelift-*, naga (no serde), wasm-encoder, wasmparser, object, target-lexicon, [features] llvm = []
└── src/
    ├── lib.rs                                 # #![deny(clippy::wildcard_enum_match_arm)], TargetSpec, TargetArch
    ├── c11.rs                                 # Strict UB-free C11 emitter (#line, FMA pragmas, unsigned wrap, div/shift/NaN->0 guards)
    ├── bundle.rs                              # --emit-bundle (compile_commands.json w/ FP flags, manifest.sha256, embedded runtime/c, split compile)
    ├── cranelift.rs                           # Cranelift x86_64/aarch64/riscv64 object & JIT backend (debug/gamedev inlined math/SIMD)
    ├── hot_reload.rs                          # TypeSchema/FnHandle dev swap, @formerly migration, deleted target trap, 0B release_* strip
    ├── wgsl.rs                                # GpuMIR -> WGSL emitter (clamped bounds, select-guarded div, wrap ints, --gpu-debug-traps)
    ├── naga_pipe.rs                           # Embedded Naga -> SPIR-V/MSL/HLSL/GLSL/WGSL, PSO manifest emitter, SPIR-V reflector
    ├── gpu_emulate.rs                         # GpuMIR -> CpuMIR sequential workgroup emulation harness (CPU traps, barriers, debug_trace!)
    ├── wasm.rs                                # Direct WASM 2.0/3.0 emitter (wasm-encoder + wasmparser, COOP/COEP-free fallback, --wasm-threads, v128)
    └── mir_fuzz.rs                            # Deterministic CpuMIR generator + Differential MIR Fuzzer (C11 vs Cranelift vs WASM)

crates/lngn-cli/                               # Crate 3: hand-written CLI, canonical fmt, test/fuzz runner, audit/diff, interop
├── Cargo.toml                                 # Depends only on lngn-front & lngn-back (zero clap, zero proc-macros)
└── src/
    ├── lib.rs                                 # #![deny(clippy::wildcard_enum_match_arm)], library exports for integration tests
    ├── main.rs                                # #![deny(clippy::wildcard_enum_match_arm)], CLI binary entrypoint (exit codes 0/1/2)
    ├── args.rs                                # Hand-written CLI parser for all 12 Section 6.3 commands & flags
    ├── fmt.rs                                 # Zero-config idempotent canonical formatter (lngn fmt [--check])
    ├── driver.rs                              # Orchestrates check (--json/--partial/--fix-safe), build, run (--hot), query
    ├── test_runner.rs                         # lngn test (--fuzz/--cpu-gpu-emulate/--json), lngn fuzz (--minimize), .lngn-repro writer
    ├── audit.rs                               # lngn audit (--mutate, --check-traces, @human_spec protection) & lngn diff --spec-only
    └── interop.rs                             # lngn bindgen (<header.h>), lngn cxx-bridge (<.lngn.bridge>), lngn shader-import (<.spv>)

runtime/c/                                     # Minimal shipping C11 runtime (< 32 KB stripped) + dev-only hot-reload runtime
├── lngn_rt.h                                  # Fixed-width ABI, trap/.lngn-repro hook, Allocator/Arena/Pool/Handle/SnapshotSlab, @fp_guard
├── lngn_rt.c                                  # Core runtime + par_for pool (single-threaded WASM fallback)
├── lngn_math.c                                # Built-in <= 0.5 ULP CORE-MATH/LLVM-libc transcendentals, IEEE fma, canonical NaN/min/max
├── lngn_hot.h                                 # Dev/gamedev-only TypeSchema & FnHandle runtime header (excluded in release_*)
└── lngn_hot.c                                 # Dev/gamedev-only field-by-name migration & patch table (0B in release_*)

examples/physics_compute_demo/                 # End-to-end Stage-0 validation fixture (playable headless physics + GPU compute)
├── lngn.toml                                  # Demo package manifest
└── src/main.lngn                              # soa Pool, @deterministic, @snapshot, @gpu(compute), pipeline, hot module demo
```

---

## Stage-0 Implementation Tasks

### Task 1: Workspace Scaffold, Index-Arena Primitives, SourceMap & JSON Diagnostic Engine

**Files:**
- Create: `Cargo.toml`, `.cargo/config.toml`
- Create: `crates/lngn-front/Cargo.toml`, `crates/lngn-back/Cargo.toml`, `crates/lngn-cli/Cargo.toml`
- Create: `crates/lngn-front/src/lib.rs`, `crates/lngn-front/src/arena.rs`, `crates/lngn-front/src/source.rs`, `crates/lngn-front/src/json.rs`, `crates/lngn-front/src/diag.rs`
- Create: `crates/lngn-back/src/lib.rs`, `crates/lngn-cli/src/main.rs` (minimal stubs)
- Test: `crates/lngn-front/tests/core_primitives.rs`

**Interfaces:**
- Consumes: Rust `std` only.
- Produces (`lngn-front`):
  - `pub trait ArenaId: Copy { fn index(self) -> usize; fn from_index(i: usize) -> Self; }`
  - `u32` newtype IDs (`Copy, Clone, Debug, PartialEq, Eq, Hash, PartialOrd, Ord`): `FileId`, `StrId`, `NodeId`, `ExprId`, `StmtId`, `PatId`, `TypeId`, `SymId`, `ModuleId`, `MirFuncId`, `MirBlockId`, `MirInstId`, `MirValId`
  - `pub struct Arena<Id: ArenaId, T>` (`new`, `alloc(&mut self, T) -> Id`, `get(&self, Id) -> &T`, `get_mut(&mut self, Id) -> &mut T`, `len(&self) -> usize`, `iter(&self) -> impl Iterator<Item = (Id, &T)>`)
  - `pub struct Interner` (`new`, `intern(&mut self, s: &str) -> StrId`, `resolve(&self, id: StrId) -> &str`)
  - `pub struct Span { pub file: FileId, pub byte_start: u32, pub byte_end: u32 }`
  - `pub struct LineCol { pub line: u32, pub col: u32 }`
  - `pub struct SourceMap` (`new`, `add_file(&mut self, path: &str, src: String) -> FileId`, `source(&self, FileId) -> &str`, `path(&self, FileId) -> &str`, `line_col(&self, FileId, u32) -> LineCol`)
  - `pub fn sha256(bytes: &[u8]) -> [u8; 32]`, `pub fn sha256_hex(bytes: &[u8]) -> String`
  - `pub struct JsonWriter` (`new`, `begin_obj`, `end_obj`, `begin_arr`, `end_arr`, `key`, `str_val`, `u64_val`, `i64_val`, `bool_val`, `null_val`, `finish(self) -> String`)
  - `pub enum Severity { Error, Warning, Note }`, `pub enum DiagCategory { Syntax, TypeMismatch, Precedence, Ownership, ArenaEscape, EffectViolation, GpuLegality, HotReload, Contract, NegativeTransfer }`, `pub enum Applicability { MachineApplicable, HasPlaceholders, MaybeIncorrect }`
  - `pub struct TextEdit { pub file: FileId, pub byte_start: u32, pub byte_end: u32, pub replacement: String }`, `pub struct Fix { pub rank: u32, pub applicability: Applicability, pub description: String, pub edits: Vec<TextEdit> }`, `pub struct TypeDiff { pub expected: String, pub found: String, pub mismatch_path: String }`, `pub struct CauseFrame { pub symbol: String, pub declared_effects: Vec<String>, pub required_effects: Vec<String>, pub span: Span }`, `pub struct Diagnostic { pub code: &'static str, pub severity: Severity, pub category: DiagCategory, pub message: String, pub span: Span, pub type_diff: Option<TypeDiff>, pub cause_chain: Vec<CauseFrame>, pub fixes: Vec<Fix> }`
  - `pub struct DiagBag` (`new`, `push(&mut self, Diagnostic)`, `has_errors(&self) -> bool`, `diagnostics(&self) -> &[Diagnostic]`, `render_json(&self, &SourceMap, u64) -> String`)
  - `pub fn apply_machine_applicable_fixes(sm: &SourceMap, diags: &[Diagnostic]) -> Vec<(FileId, String)>`
  - `pub struct NegativeTransferEntry { pub code: &'static str, pub pattern: &'static str, pub rewrite: &'static str, pub applicability: Applicability }`
  - `pub fn negative_transfer_catalog() -> &'static [NegativeTransferEntry]`

- [ ] **Step 1: Scaffold workspace manifests and write failing tests in `crates/lngn-front/tests/core_primitives.rs`**

Create `Cargo.toml` (workspace with `lngn-front`, `lngn-back`, `lngn-cli`, `edition = "2024"`), `.cargo/config.toml` (`lld`/`mold`), minimal crate manifests (`lngn-back` depending on `lngn-front`, `lngn-cli` depending on `lngn-front` + `lngn-back`) + empty `src/lib.rs`/`src/main.rs` stubs with `#![deny(clippy::wildcard_enum_match_arm)]`, and the failing test file:

```rust
use lngn_front::arena::{Arena, Interner, NodeId};
use lngn_front::diag::{
    apply_machine_applicable_fixes, negative_transfer_catalog, Applicability, DiagBag,
    DiagCategory, Diagnostic, Fix, Severity, TextEdit,
};
use lngn_front::source::{sha256_hex, SourceMap, Span};

#[test]
fn test_arena_ids_and_zero_lifetime_storage() {
    let mut nodes: Arena<NodeId, u64> = Arena::new();
    let id = nodes.alloc(42);
    assert_eq!(*nodes.get(id), 42);
    let mut intern = Interner::new();
    assert_eq!(intern.intern("vec3"), intern.intern("vec3"));
    assert_eq!(intern.resolve(intern.intern("vec3")), "vec3");
    assert_eq!(
        sha256_hex(b""),
        "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
    );
}

#[test]
fn test_diagnostic_json_schema_and_fix_safe_applier() {
    let mut sm = SourceMap::new();
    let f = sm.add_file(r"src\physics.lngn", "if a && b {\n}\n".to_string());
    assert_eq!(sm.path(f), "src/physics.lngn");
    let lc = sm.line_col(f, 5);
    assert_eq!((lc.line, lc.col), (1, 6));

    let mut bag = DiagBag::new();
    bag.push(Diagnostic {
        code: "E0901",
        severity: Severity::Error,
        category: DiagCategory::NegativeTransfer,
        message: "use `and` instead of `&&`".to_string(),
        span: Span { file: f, byte_start: 5, byte_end: 7 },
        type_diff: None,
        cause_chain: vec![],
        fixes: vec![Fix {
            rank: 1,
            applicability: Applicability::MachineApplicable,
            description: "Replace `&&` with `and`".to_string(),
            edits: vec![TextEdit { file: f, byte_start: 5, byte_end: 7, replacement: "and".to_string() }],
        }],
    });
    let json = bag.render_json(&sm, 18);
    assert!(json.contains("\"schema_version\":\"1.0\""));
    assert!(json.contains("\"status\":\"error\""));
    assert!(json.contains("\"elapsed_ms\":18"));
    assert!(json.contains("\"code\":\"E0901\""));
    assert!(json.contains("\"applicability\":\"machine_applicable\""));

    let patched = apply_machine_applicable_fixes(&sm, bag.diagnostics());
    assert_eq!(patched[0].1, "if a and b {\n}\n");
}

#[test]
fn test_all_30_negative_transfer_codes_registered() {
    let cat = negative_transfer_catalog();
    assert_eq!(cat.len(), 30);
    assert_eq!(cat[0].code, "E0901");
    assert_eq!(cat[29].code, "E0930");
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cargo test -p lngn-front --test core_primitives`
Expected: FAIL with unresolved module errors (`arena`, `source`, `diag` not found in `lngn_front`).

- [ ] **Step 3: Implement `arena.rs`, `source.rs`, `json.rs`, and `diag.rs` in `crates/lngn-front/src/`**

- `arena.rs`: Implement `ArenaId`, all 13 `u32` newtype IDs via a local declarative `macro_rules! define_id` (zero proc-macros), `Arena<Id, T>` backed by `Vec<T>`, and `Interner` backed by `Vec<String>` + `HashMap<String, StrId>`.
- `source.rs`: Implement `SourceMap` normalizing `\` to `/` for G10 deterministic paths, precomputing per-file line-start UTF-8 byte offsets for `O(log L)` `line_col` lookup (1-indexed line & UTF-8 char column), and pure-Rust RFC 6234 `sha256` / `sha256_hex`.
- `json.rs`: Implement zero-allocation-friendly deterministic `JsonWriter` with proper RFC 8259 string escaping (`\"`, `\\`, `\n`, `\r`, `\t`, `\uXXXX`).
- `diag.rs`: Implement `DiagBag::render_json` matching the exact Section 6.4 schema (`schema_version`, `status`, `elapsed_ms`, `diagnostics` with `code`, `severity`, `category`, `message`, `span`, `type_diff`, `cause_chain`, `fixes`), `apply_machine_applicable_fixes` (applying non-overlapping `rank == 1` `MachineApplicable` edits back-to-front by `byte_start`), and the static 30-entry `E0901`..`E0930` table matching Section 6.4 verbatim.

- [ ] **Step 4: Run test to verify it passes**

Run: `cargo test -p lngn-front --test core_primitives`
Expected: PASS (`3 passed; 0 failed`).

- [ ] **Step 5: Commit**

```bash
git add Cargo.toml .cargo/config.toml crates/
git commit -m "feat(front): scaffold 3-crate DOD workspace, index arenas, SourceMap, and JSON diagnostic engine"
```

---

### Task 2: Single-Pass UTF-8 Lexer with Delimiter-Stack `NL` & Foreign-Token Recovery

**Files:**
- Create: `crates/lngn-front/src/token.rs`, `crates/lngn-front/src/lexer.rs`
- Modify: `crates/lngn-front/src/lib.rs`
- Test: `crates/lngn-front/tests/lexer.rs`

**Interfaces:**
- Consumes (`Task 1`): `FileId`, `Span`, `DiagBag`, `Diagnostic`, `Severity`, `DiagCategory`.
- Produces (`lngn-front::token`, `lngn-front::lexer`):
  - `pub enum ForeignTokenKind { AmpAmp, PipePipe, Bang, PlusPlus, MinusMinus, ColonColon }`
  - `pub enum TokenKind` (all 49 reserved keywords from Section 4.1, `Ident`, `IntLit`, `FloatLit`, `StringLit`, `RawStringLit`, `CharLit`, `Hole` (`_?`), `Underscore` (`_`), `DebugTrace` (`debug_trace!`), all 3/2/1-char operators & delimiters `DotDotEq`, `ShlEq`, `ShrEq`, `DotLBracket`, `DotLBrace`, `DotDot`, `Arrow`, `FatArrow`, `PlusPct`, `MinusPct`, `StarPct`, `PlusPipe`, `MinusPipe`, `StarPipe`, `Shl`, `Shr`, `PlusEq`, `MinusEq`, `StarEq`, `SlashEq`, `PctEq`, `AmpEq`, `PipeEq`, `CaretEq`, `EqEq`, `BangEq`, `LtEq`, `GtEq`, single-char ops/delims, `Nl`, `Semi`, `Foreign(ForeignTokenKind)`, `Eof`)
  - `pub enum TriviaKind { LineComment, DocComment, BlockComment }`
  - `pub struct Trivia { pub kind: TriviaKind, pub span: Span }`
  - `pub struct Token { pub kind: TokenKind, pub span: Span }`
  - `pub struct LexOutput { pub tokens: Vec<Token>, pub trivia: Vec<Trivia> }`
  - `pub fn lex(file: FileId, src: &str, diags: &mut DiagBag) -> LexOutput`

- [ ] **Step 1: Write failing tests in `crates/lngn-front/tests/lexer.rs` (includes Review Focus #2)**

```rust
use lngn_front::diag::DiagBag;
use lngn_front::lexer::lex;
use lngn_front::source::SourceMap;
use lngn_front::token::{ForeignTokenKind, TokenKind};

#[test]
fn test_lexer_49_keywords_literals_and_nestable_comments() {
    let mut sm = SourceMap::new();
    let f = sm.add_file("a.lngn", "/* outer /* inner */ */ let x = r\"raw\\n\"\nlet c = 'a'\nlet h = _?\ndebug_trace!(1_024u32, 0xFF, 0b1010, 0o77, 3.14f32)".into());
    let mut d = DiagBag::new();
    let out = lex(f, sm.source(f), &mut d);
    assert!(!d.has_errors());
    assert!(out.tokens.iter().any(|t| t.kind == TokenKind::RawStringLit));
    assert!(out.tokens.iter().any(|t| t.kind == TokenKind::CharLit));
    assert!(out.tokens.iter().any(|t| t.kind == TokenKind::Hole));
    assert!(out.tokens.iter().any(|t| t.kind == TokenKind::DebugTrace));
    // Verify contextual identifiers stay Ident, not keywords:
    let f2 = sm.add_file("ctx.lngn", "self result old pure alloc io gpu".into());
    let out2 = lex(f2, sm.source(f2), &mut d);
    assert_eq!(out2.tokens.iter().filter(|t| t.kind == TokenKind::Ident).count(), 7);
}

#[test]
fn test_lexer_nested_closure_nl_tuple_chain_and_eol_range() {
    let mut sm = SourceMap::new();
    // Review Focus #2: NL emitted inside { } even inside call args, t.1.0 -> INT_LIT, 0.. at EOL emits NL, pre-else suppresses NL
    let src = "for_each(xs, mut[s] |x| {\n    let a = x\n    s += a\n})\nlet v = t.1.0\nlet r = 0..\nlet y = 1\nif ok {\n}\nelse {\n}\n";
    let f = sm.add_file("rf2.lngn", src.into());
    let mut d = DiagBag::new();
    let out = lex(f, sm.source(f), &mut d);
    assert!(!d.has_errors());
    let kinds: Vec<TokenKind> = out.tokens.iter().map(|t| t.kind).collect();
    // Inside closure body inside `(...)`, `let a = x` and `s += a` MUST be separated by Nl:
    let pos_x = kinds.windows(4).position(|w| w == [TokenKind::Let, TokenKind::Ident, TokenKind::Eq, TokenKind::Ident]).unwrap();
    assert_eq!(kinds[pos_x + 4], TokenKind::Nl);
    // t.1.0 lexes as Ident Dot IntLit Dot IntLit (never FloatLit):
    assert!(kinds.windows(5).any(|w| w == [TokenKind::Ident, TokenKind::Dot, TokenKind::IntLit, TokenKind::Dot, TokenKind::IntLit]));
    // 0.. at EOL emits Nl before next `let`:
    assert!(kinds.windows(3).any(|w| w == [TokenKind::IntLit, TokenKind::DotDot, TokenKind::Nl]));
    // `}\nelse` suppresses Nl before `else`:
    assert!(!kinds.windows(2).any(|w| w == [TokenKind::Nl, TokenKind::Else]));
}

#[test]
fn test_lexer_foreign_tokens_for_e09xx() {
    let mut sm = SourceMap::new();
    let f = sm.add_file("for.lngn", "a && b || !c :: x++ --".into());
    let mut d = DiagBag::new();
    let out = lex(f, sm.source(f), &mut d);
    let foreign: Vec<ForeignTokenKind> = out.tokens.iter().filter_map(|t| match t.kind {
        TokenKind::Foreign(k) => Some(k),
        _ => None,
    }).collect();
    assert_eq!(foreign, vec![
        ForeignTokenKind::AmpAmp, ForeignTokenKind::PipePipe, ForeignTokenKind::Bang,
        ForeignTokenKind::ColonColon, ForeignTokenKind::PlusPlus, ForeignTokenKind::MinusMinus,
    ]);
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cargo test -p lngn-front --test lexer`
Expected: FAIL with unresolved imports `lngn_front::token` and `lngn_front::lexer`.

- [ ] **Step 3: Implement `token.rs` and `lexer.rs` in `crates/lngn-front/src/`**

- `token.rs`: Define `TokenKind` with all 49 exact reserved keywords from Section 4.1 (`and`..`while`), maximal-munch operators, `Nl`, `Semi`, `Foreign(ForeignTokenKind)`, `Eof`, and `keyword_from_str(&str) -> Option<TokenKind>` plus `is_cont_after(TokenKind) -> bool` (exact Section 4.2 list, explicitly EXCLUDING `DotDot` and `DotDotEq`).
- `lexer.rs`: Single-pass byte scanner maintaining `delim_stack: Vec<Delim>` (`Paren`, `Bracket`, `DotBracket`, `DotBrace`, `Brace`):
  - Emits `Nl` only when `delim_stack` is empty or top is `Brace`, previous emitted token is not `Nl` and not in `CONT_AFTER`, leading file newlines are dropped, and lookahead past trivia is not `else`.
  - Immediately after emitting `.` (`TokenKind::Dot`), digit runs ALWAYS lex as `IntLit` (never `FloatLit`), handling `t.1.0`.
  - Handles nestable `/* ... */` (tracking depth; diagnostic on unclosed), `///` vs `//` trivia, `STRING_LIT` escapes (`\n`, `\r`, `\t`, `\\`, `\"`, `\0`, `\u{HEX}`), `r"..."` raw strings, `CHAR_LIT` Unicode scalar validation, `_?`, `debug_trace!`, and maximal-munch operators/foreign tokens.

- [ ] **Step 4: Run test to verify it passes**

Run: `cargo test -p lngn-front --test lexer`
Expected: PASS (`3 passed; 0 failed`).

- [ ] **Step 5: Commit**

```bash
git add crates/lngn-front/src/token.rs crates/lngn-front/src/lexer.rs crates/lngn-front/src/lib.rs crates/lngn-front/tests/lexer.rs
git commit -m "feat(front): implement single-pass UTF-8 lexer with delimiter-stack NL and foreign-token detection"
```

---

### Task 3: Pure LL(1) Recursive-Descent Parser, `E0215` Bitwise Hygiene, `E09xx` Recovery & `--partial` Sealer

**Files:**
- Create: `crates/lngn-front/src/ast.rs`, `crates/lngn-front/src/parser.rs`
- Modify: `crates/lngn-front/src/lib.rs`
- Test: `crates/lngn-front/tests/parser.rs`

**Interfaces:**
- Consumes (`Tasks 1, 2`): `Arena`, `Interner`, `NodeId`, `ExprId`, `StmtId`, `PatId`, `TypeId`, `StrId`, `FileId`, `Span`, `DiagBag`, `Diagnostic`, `Fix`, `TextEdit`, `Applicability`, `negative_transfer_catalog`, `LexOutput`, `Token`, `TokenKind`, `ForeignTokenKind`.
- Produces (`lngn-front::ast`, `lngn-front::parser`):
  - `pub struct AstArena` (flat `decls: Arena<NodeId, Decl>`, `stmts: Arena<StmtId, Stmt>`, `exprs: Arena<ExprId, Expr>`, `pats: Arena<PatId, Pat>`, `types: Arena<TypeId, TypeExpr>`, `interner: Interner`)
  - `pub struct ModuleFile { pub file: FileId, pub attrs: Vec<Attr>, pub is_hot: bool, pub path: Vec<StrId>, pub items: Vec<NodeId>, pub span: Span }`
  - `pub enum DeclKind { Import(..), Const(..), TypeAlias(..), Struct(..), Enum(..), Interface(..), Impl(..), Fn(..), Extern(..), Pipeline(..), Test(..), Fuzz(..) }` (carrying `doc_comments: Vec<Span>`, `attrs: Vec<Attr>`, `is_pub: bool`, `span: Span`)
  - `pub enum ParamMode { Immut, Mut, Move }`, `pub struct Contract { pub kind: ContractKind, pub tag: Option<Attr>, pub expr: ExprId, pub span: Span }` (`Requires`, `Ensures`, `Invariant`)
  - `pub fn parse_module(file: FileId, src: &str, lex_out: &LexOutput, ast: &mut AstArena, diags: &mut DiagBag) -> ModuleFile`
  - `pub fn check_bitwise_hygiene(module: &ModuleFile, ast: &AstArena, src: &str, diags: &mut DiagBag)`
  - `pub fn seal_partial(file: FileId, lex_out: &LexOutput) -> LexOutput`

- [ ] **Step 1: Write failing tests in `crates/lngn-front/tests/parser.rs` (includes Review Focus #2)**

```rust
use lngn_front::ast::AstArena;
use lngn_front::diag::DiagBag;
use lngn_front::lexer::lex;
use lngn_front::parser::{check_bitwise_hygiene, parse_module, seal_partial};
use lngn_front::source::SourceMap;

#[test]
fn test_parse_full_core_v1_constructs_ll1() {
    let mut sm = SourceMap::new();
    let src = r#"
hot module demo.core
import std.math.{sin, cos as c}
pub interface Tickable {
    type Ctx
    fn tick(mut self, dt: f32) / pure
        requires @human_spec: dt > 0.0
}
@gpu(compute, workgroup: [64, 1, 1])
pub fn cull(@builtin(global_id) id: uvec3, @push_const pc: u32) / gpu {
    @workgroup let mut tile: [f32; 64] = [0.0; 64]
    guard id.x < pc else { return }
    tile[id.x & 63u32] = 1.0
}
pipeline CullPipe { compute: cull, bind_groups: [] }
"#;
    let f = sm.add_file("demo.lngn", src.into());
    let mut d = DiagBag::new();
    let lx = lex(f, sm.source(f), &mut d);
    let mut ast = AstArena::new();
    let m = parse_module(f, sm.source(f), &lx, &mut ast, &mut d);
    check_bitwise_hygiene(&m, &ast, sm.source(f), &mut d);
    assert!(!d.has_errors(), "unexpected diagnostics: {:?}", d.diagnostics());
    assert!(m.is_hot);
    assert_eq!(m.items.len(), 4);
}

#[test]
fn test_parse_nested_closure_in_call_and_chained_tuple() {
    // Review Focus #2: multi-statement closure in call arg + t.1.0 + Array[i32].Iter + arena forms
    let mut sm = SourceMap::new();
    let src = r#"
module t.rf2
pub fn run(xs: Slice[i32], t: (i32, (i32, i32)), mut b: ArenaBacking, _it: Array[i32].Iter) / pure -> i32 {
    let mut sum = 0
    arena s(mut b) {
        for_each(xs, mut[sum] |x| {
            let y = x + 1
            sum += y
        })
    }
    return sum + t.1.0
}
"#;
    let f = sm.add_file("rf2.lngn", src.into());
    let mut d = DiagBag::new();
    let lx = lex(f, sm.source(f), &mut d);
    let mut ast = AstArena::new();
    let m = parse_module(f, sm.source(f), &lx, &mut ast, &mut d);
    assert!(!d.has_errors(), "{:?}", d.diagnostics());
    assert_eq!(m.items.len(), 1);
}

#[test]
fn test_bitwise_hygiene_e0215_and_e09xx_rewrites() {
    let mut sm = SourceMap::new();
    let src = "module bad\npub fn f(a: u32, b: u32, c: u32) / pure -> bool {\n    let ok = a & ~b\n    let bad1 = a & b == 0\n    let bad2 = a & b | c\n    return bad1 and (bad2 == 0)\n}\n";
    let f = sm.add_file("bad.lngn", src.into());
    let mut d = DiagBag::new();
    let lx = lex(f, sm.source(f), &mut d);
    let mut ast = AstArena::new();
    let m = parse_module(f, sm.source(f), &lx, &mut ast, &mut d);
    check_bitwise_hygiene(&m, &ast, sm.source(f), &mut d);
    let e0215: Vec<_> = d.diagnostics().iter().filter(|x| x.code == "E0215").collect();
    assert_eq!(e0215.len(), 2); // `a & ~b` is exempt; `a & b == 0` and `a & b | c` both fire E0215

    let f2 = sm.add_file("nt.lngn", "mod foo\nfn g(x: Vec<i32>) -> i32 / alloc {\n    var y = !true && false\n    return 0\n}\n".into());
    let mut d2 = DiagBag::new();
    let lx2 = lex(f2, sm.source(f2), &mut d2);
    let _ = parse_module(f2, sm.source(f2), &lx2, &mut ast, &mut d2);
    let codes: Vec<&str> = d2.diagnostics().iter().map(|x| x.code).collect();
    for expected in ["E0913", "E0904", "E0911", "E0907", "E0903", "E0901"] {
        assert!(codes.contains(&expected), "missing {expected} in {codes:?}");
    }
}

#[test]
fn test_partial_sealer_soundness_invariant() {
    let mut sm = SourceMap::new();
    let prefix = "module partial\npub fn f(x: i32) / pure -> i32 {\n    let y = x + ";
    let f = sm.add_file("p.lngn", prefix.into());
    let mut d = DiagBag::new();
    let lx = lex(f, sm.source(f), &mut d);
    let sealed = seal_partial(f, &lx);
    let mut ast = AstArena::new();
    let _ = parse_module(f, sm.source(f), &sealed, &mut ast, &mut d);
    assert!(!d.has_errors(), "partial prefix must seal without syntax error: {:?}", d.diagnostics());
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cargo test -p lngn-front --test parser`
Expected: FAIL with unresolved imports `lngn_front::ast` and `lngn_front::parser`.

- [ ] **Step 3: Implement `ast.rs` and `parser.rs` in `crates/lngn-front/src/`**

- `ast.rs`: Define all zero-`'a` AST nodes in flat `Arena`s matching every declaration, statement, expression (with explicit `ExprKind::Paren(ExprId)` preserved so `E0215` distinguishes parenthesized vs. unparenthesized bitwise ops), pattern, type expression (`soa NamedType`, `[T; N]`, tuple, `fn(...) / E -> Ret`, `NamedType` supporting `Array[i32].Iter`), `Attr`, `Contract`, and `PipelineField`. Attach leading `///` doc comments from `LexOutput::trivia`.
- `parser.rs`:
  - Implement strict 1-token-lookahead recursive-descent matching Section 4.4's 228 non-terminals verbatim (including `ContractSeq` multi-line contracts on concrete `fn` and bodyless `interface` methods, `Param` attributes `@builtin`/`@push_const`, `AttrStmt` for `@workgroup let` and `@fp(fast) { ... }`, non-associative comparisons & ranges, and `soa IDENT` primary expr).
  - Implement `check_bitwise_hygiene`: walk all `Expr` nodes (ignoring `ExprKind::Paren` boundaries) and emit `E0215` with `MachineApplicable` parenthesization edits whenever a bitwise binary op (`&`, `|`, `^`, `<<`, `>>`) directly mixes with a binary arithmetic/comparison op or a distinct bitwise op (exempting unary `-` and `~`).
  - Implement error-recovery rules for all 27 syntactic `E09xx` patterns (`E0901`–`E0916`, `E0920`–`E0930`; name-resolution patterns `E0917`–`E0919` handled in Task 5 `resolve`), always emitting an `Error` diagnostic with the Section 6.4 ranked `Fix`.
  - Implement `seal_partial`: scan `LexOutput`, append a synthetic `Hole` (`_?`) if the trailing token expects an expression/statement operand, and close any unclosed `(`, `[`, `.[`, `.{`, `{` delimiters in LIFO order before `Eof`.

- [ ] **Step 4: Run test to verify it passes**

Run: `cargo test -p lngn-front --test parser`
Expected: PASS (`4 passed; 0 failed`).

- [ ] **Step 5: Commit**

```bash
git add crates/lngn-front/src/ast.rs crates/lngn-front/src/parser.rs crates/lngn-front/src/lib.rs crates/lngn-front/tests/parser.rs
git commit -m "feat(front): implement pure LL(1) parser, E0215 hygiene, E09xx recovery, and --partial sealer"
```

---

### Task 4: Zero-Config Canonical Formatter (`lngn fmt`)

**Files:**
- Create: `crates/lngn-cli/src/lib.rs`, `crates/lngn-cli/src/fmt.rs`
- Modify: `crates/lngn-cli/src/main.rs`
- Test: `crates/lngn-cli/tests/formatter.rs`

**Interfaces:**
- Consumes (`Tasks 1, 2, 3`): `SourceMap`, `DiagBag`, `Diagnostic`, `lex`, `AstArena`, `ModuleFile`, `parse_module`.
- Produces (`lngn-cli::fmt`):
  - `pub struct FormatResult { pub formatted: String, pub changed: bool }`
  - `pub fn format_source(path: &str, src: &str) -> Result<FormatResult, Vec<Diagnostic>>`

- [ ] **Step 1: Write failing tests in `crates/lngn-cli/tests/formatter.rs`**

```rust
use lngn_cli::fmt::format_source;

#[test]
fn test_fmt_strips_semicolons_canonicalizes_else_and_is_idempotent() {
    let messy = "/// Doc\nmodule   demo.fmt;\n\npub fn add( a:i32,b:i32 )/pure->i32\nrequires a>=0\n{\n  if a>0{\n    return a+b;\n  }\n  else{\n    return b;\n  }\n}\n";
    let r1 = format_source("fmt.lngn", messy).expect("valid source formats");
    assert!(r1.changed);
    assert!(!r1.formatted.contains(';'));
    assert!(r1.formatted.contains("} else {"));
    assert!(r1.formatted.contains("/// Doc\nmodule demo.fmt\n"));
    let r2 = format_source("fmt.lngn", &r1.formatted).expect("reformat succeeds");
    assert!(!r2.changed);
    assert_eq!(r1.formatted, r2.formatted);
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cargo test -p lngn-cli --test formatter`
Expected: FAIL with unresolved module `lngn_cli::fmt`.

- [ ] **Step 3: Implement `crates/lngn-cli/src/lib.rs` and `crates/lngn-cli/src/fmt.rs`**

- Lex and parse input with `lngn_front::lexer::lex` + `parse_module`; abort with `Err(diags)` if syntax errors exist.
- Pretty-print the parsed `ModuleFile` deterministically: 4-space indentation, single spaces around binary ops and `/ eff -> Ret`, strip statement-ending `;` (retaining `;` inside `[T; N]` / `[val; N]`), collapse `}\nelse {` to `} else {`, preserve `///` doc comments and `//`/`/* */` trivia anchored by byte offset, and end files with a single `\n`.

- [ ] **Step 4: Run test to verify it passes**

Run: `cargo test -p lngn-cli --test formatter`
Expected: PASS (`1 passed; 0 failed`).

- [ ] **Step 5: Commit**

```bash
git add crates/lngn-cli/src/lib.rs crates/lngn-cli/src/fmt.rs crates/lngn-cli/src/main.rs crates/lngn-cli/tests/formatter.rs
git commit -m "feat(cli): implement zero-config idempotent canonical lngn fmt formatter"
```

---

### Task 5: Module DAG Loader, Name Resolver, `std.prelude` & `extern "C"` Symbol Table

**Files:**
- Create: `crates/lngn-front/src/module_loader.rs`, `crates/lngn-front/src/resolve.rs`
- Modify: `crates/lngn-front/src/lib.rs`
- Test: `crates/lngn-front/tests/resolver.rs`

**Interfaces:**
- Consumes (`Tasks 1, 2, 3`): `Arena`, `ModuleId`, `SymId`, `NodeId`, `ExprId`, `StrId`, `FileId`, `Span`, `SourceMap`, `DiagBag`, `lex`, `AstArena`, `ModuleFile`, `parse_module`, `check_bitwise_hygiene`.
- Produces (`lngn-front::module_loader`, `lngn-front::resolve`):
  - `pub struct PackageManifest { pub name: String, pub version: String, pub root_dir: String, pub source_files: Vec<String> }`
  - `pub struct LoadedPackage { pub manifest: PackageManifest, pub source_map: SourceMap, pub ast: AstArena, pub modules: Arena<ModuleId, ModuleFile>, pub topo_order: Vec<ModuleId> }`
  - `pub fn load_package_dag(root_dir: &str, diags: &mut DiagBag) -> Result<LoadedPackage, String>`
  - `pub fn load_single_source(path: &str, src: &str, diags: &mut DiagBag) -> LoadedPackage`
  - `pub enum SymKind { Module, Const, TypeAlias, Struct, Enum, EnumVariant, Interface, Fn, ExternFn, Pipeline, Param, Local, GenericParam, PreludeFn, BuiltinType }`
  - `pub struct Symbol { pub id: SymId, pub module: ModuleId, pub name: StrId, pub kind: SymKind, pub is_pub: bool, pub is_extern_c: bool, pub span: Span, pub decl: Option<NodeId> }`
  - `pub struct ImplEntry { pub module: ModuleId, pub interface: Option<SymId>, pub target_type: SymId, pub decl: NodeId, pub span: Span }`
  - `pub struct ResolveResult { pub symbols: Arena<SymId, Symbol>, pub module_exports: Vec<Vec<(StrId, SymId)>>, pub node_syms: Vec<Option<SymId>>, pub expr_syms: Vec<Option<SymId>>, pub impls: Vec<ImplEntry> }`
  - `pub fn resolve_package(pkg: &LoadedPackage, diags: &mut DiagBag) -> ResolveResult`

- [ ] **Step 1: Write failing tests in `crates/lngn-front/tests/resolver.rs`**

```rust
use lngn_front::diag::DiagBag;
use lngn_front::module_loader::{load_package_dag, load_single_source};
use lngn_front::resolve::resolve_package;

#[test]
fn test_universe_shadow_e0109_invalid_pub_e0115_and_bare_option_e0918() {
    let src = r#"
module demo.bad
pub struct i32 { x: u32 }
pub impl Foo {}
pub extern "C" { fn c_fn() / unsafe }
pub fn f() / pure -> i32 {
    let a = None
    let b = Ok(1)
    let c = null
    return 0
}
"#;
    let mut d = DiagBag::new();
    let pkg = load_single_source("bad.lngn", src, &mut d);
    let _ = resolve_package(&pkg, &mut d);
    let codes: Vec<&str> = d.diagnostics().iter().map(|x| x.code).collect();
    for expected in ["E0109", "E0115", "E0917", "E0918", "E0919"] {
        assert!(codes.contains(&expected), "missing {expected} in {codes:?}");
    }
}

#[test]
fn test_cyclic_import_e0130_and_extern_c_and_orphan_e0240() {
    let tmp = std::env::temp_dir().join("lngn_test_cycle_dag");
    let _ = std::fs::remove_dir_all(&tmp);
    std::fs::create_dir_all(tmp.join("src")).unwrap();
    std::fs::write(tmp.join("lngn.toml"), "name = \"cyc\"\nversion = \"0.1.0\"\n").unwrap();
    std::fs::write(tmp.join("src/a.lngn"), "module cyc.a\nimport cyc.b\n").unwrap();
    std::fs::write(tmp.join("src/b.lngn"), "module cyc.b\nimport cyc.a\n").unwrap();
    let mut d = DiagBag::new();
    let _ = load_package_dag(tmp.to_str().unwrap(), &mut d);
    assert!(d.diagnostics().iter().any(|x| x.code == "E0130"));
    let _ = std::fs::remove_dir_all(&tmp);

    // Valid standalone pub extern "C" fn + overlapping impl coherence check E0240:
    let src2 = "module m\npub extern \"C\" fn sdl_init(flags: u32) / io + unsafe -> i32\npub interface Ping {}\npub struct Node {}\nimpl Ping for Node {}\nimpl Ping for Node {}\n";
    let mut d2 = DiagBag::new();
    let pkg2 = load_single_source("m.lngn", src2, &mut d2);
    let res2 = resolve_package(&pkg2, &mut d2);
    assert!(res2.symbols.iter().any(|(_, s)| s.is_extern_c && s.is_pub));
    assert!(d2.diagnostics().iter().any(|x| x.code == "E0240"));
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cargo test -p lngn-front --test resolver`
Expected: FAIL with unresolved modules `module_loader` and `resolve`.

- [ ] **Step 3: Implement `module_loader.rs` and `resolve.rs` in `crates/lngn-front/src/`**

- `module_loader.rs`: Parse minimal `lngn.toml` (`name`, `version`, `dependencies`), recursively collect sorted `.lngn` paths under `src/` (G10 determinism), lex & parse each file, build the module import graph, and run Kahn's topological sort emitting `E0130` with the exact cycle chain on any import cycle.
- `resolve.rs`:
  - Pre-populate non-shadowable universe types (Section 4.1: scalars, `le_*`/`be_*`, math/SIMD, 2nd-class views/arenas, containers, `Allocator`/`ArenaBacking`/`FnPtr`/`FnHandle`/`Atomic`/`Ordering`, `Gpu*`, `Ptr`/`MutPtr`) and auto-imported `std.prelude` functions (`fma`, `min_num`, `max_num`, `min_nan`, `max_nan`, `for_each`, `zip`, `swap`, `par_reduce`, `trap`). Reject shadowing of any universe name (`E0109`).
  - Reject `pub` on `impl`, `test`, `fuzz`, and `extern "C" { ... }` blocks (`E0115`), allowing `pub` on inner `ExternItem`s and standalone `pub extern "C" fn ...`.
  - Resolve `import`/`pub import`/`as`, populate `extern "C"` symbols, verify orphan & overlapping `impl Interface for Type` coherence (`E0240`), and catch unresolved `null`/`nil`/`nullptr` (`E0917`), bare `None`/`Some` (`E0918`), and bare `Ok`/`Err` (`E0919`) with `MachineApplicable` rewrites.

- [ ] **Step 4: Run test to verify it passes**

Run: `cargo test -p lngn-front --test resolver`
Expected: PASS (`2 passed; 0 failed`).

- [ ] **Step 5: Commit**

```bash
git add crates/lngn-front/src/module_loader.rs crates/lngn-front/src/resolve.rs crates/lngn-front/src/lib.rs crates/lngn-front/tests/resolver.rs
git commit -m "feat(front): implement DAG module loader, name resolver, std.prelude, and extern C table"
```

---

### Task 6: Type Checker, Generics, Canonical Layout Engine (`@layout(c|packed|gpu)` + `soa`) & `const` Evaluator

**Files:**
- Create: `crates/lngn-front/src/types.rs`, `crates/lngn-front/src/layout.rs`, `crates/lngn-front/src/const_eval.rs`, `crates/lngn-front/src/hir.rs`, `crates/lngn-front/src/typeck.rs`
- Modify: `crates/lngn-front/src/lib.rs`
- Test: `crates/lngn-front/tests/typeck_layout.rs`

**Interfaces:**
- Consumes (`Tasks 1, 3, 5`): `Arena`, `TypeId`, `SymId`, `ModuleId`, `NodeId`, `ExprId`, `StmtId`, `StrId`, `Span`, `DiagBag`, `LoadedPackage`, `ResolveResult`, `AstArena`.
- Produces (`lngn-front::types`, `layout`, `const_eval`, `hir`, `typeck`):
  - `pub enum LayoutMode { Default, C, Packed, Gpu }`, `pub enum TagWidth { U8, U16, U32, I32 }`
  - `pub struct FieldLayout { pub name: StrId, pub ty: TypeId, pub offset: u32, pub size: u32, pub align: u32 }`
  - `pub struct TypeLayout { pub mode: LayoutMode, pub size: u32, pub align: u32, pub padding_bytes: u32, pub gpu_std430_compatible: bool, pub fields: Vec<FieldLayout>, pub soa_column_stride: Option<u32> }`
  - `pub enum ConstVal { Int(i128), Uint(u128), Float(f64), Bool(bool), Char(char), Unit }`
  - `pub struct TypeTable` (`types: Arena<TypeId, Ty>`, `is_copy(TypeId) -> bool`, `is_storable(TypeId) -> bool`, `is_second_class(TypeId) -> bool`, `format_type(TypeId, &Interner) -> String`, primitive ID accessors `i32_id`, `i64_id`, `u32_id`, `f32_id`, `f64_id`, `bool_id`, `unit_id(&self) -> TypeId`)
  - `pub fn compute_type_layout(ty: TypeId, types: &TypeTable, mode: LayoutMode, is_uniform: bool, span: Span, diags: &mut DiagBag) -> TypeLayout`
  - `pub fn eval_const_expr(expr: ExprId, ast: &AstArena, max_steps: u64, diags: &mut DiagBag) -> Option<ConstVal>`
  - `pub struct HoleRecord { pub span: Span, pub expected_ty: TypeId, pub fn_sym: SymId, pub active_arenas: Vec<StrId>, pub in_scope_syms: Vec<SymId> }`
  - `pub struct HirArena` (`types: TypeTable`, `layouts: Vec<Option<TypeLayout>>`, `modules: Vec<HirModule>`, `fns: Vec<HirFn>`, `stmts: Arena<StmtId, HirStmt>`, `exprs: Arena<ExprId, HirExpr>`, `holes: Vec<HoleRecord>`, `find_struct_layout(&self, name: &str) -> Option<&TypeLayout>`)
  - `pub struct TypeckConfig { pub max_const_steps: u64, pub max_generic_instances: u32, pub partial_mode: bool }` (`impl Default` with `1_000_000`, `4096`, `false`)
  - `pub fn typecheck_package(pkg: &LoadedPackage, resolved: &ResolveResult, cfg: TypeckConfig, diags: &mut DiagBag) -> HirArena`

- [ ] **Step 1: Write failing tests in `crates/lngn-front/tests/typeck_layout.rs` (includes Review Focus #5 layout check)**

```rust
use lngn_front::diag::DiagBag;
use lngn_front::module_loader::load_single_source;
use lngn_front::resolve::resolve_package;
use lngn_front::typeck::{typecheck_package, TypeckConfig};

#[test]
fn test_layout_gpu_vec3_12b_align16_and_e0504_trap() {
    // Review Focus #5: vec3 in @layout(gpu) is size 12, align 16; following f32 packs at offset 12, struct rounds to 16B;
    // vec3 followed by vec3 triggers E0504 implicit padding trap; f64/usize triggers E0503.
    let src = r#"
module gpu.lay
@layout(gpu)
pub struct PackedVec3Scalar { pub pos: vec3, pub radius: f32 }
@layout(gpu)
pub struct TrapVec3 { pub a: vec3, pub b: vec3 }
@layout(gpu)
pub struct BadGpuField { pub bad: f64, pub idx: usize }
"#;
    let mut d = DiagBag::new();
    let pkg = load_single_source("lay.lngn", src, &mut d);
    let res = resolve_package(&pkg, &mut d);
    let hir = typecheck_package(&pkg, &res, TypeckConfig::default(), &mut d);

    let lay = hir.find_struct_layout("PackedVec3Scalar").unwrap();
    assert_eq!((lay.size, lay.align, lay.padding_bytes), (16, 16, 0));
    assert_eq!((lay.fields[0].offset, lay.fields[0].size, lay.fields[0].align), (0, 12, 16));
    assert_eq!((lay.fields[1].offset, lay.fields[1].size), (12, 4));
    assert!(d.diagnostics().iter().any(|x| x.code == "E0504"));
    assert!(d.diagnostics().iter().any(|x| x.code == "E0503"));
}

#[test]
fn test_explicit_casts_guard_defer_soa_defaults_and_generics() {
    let src = r#"
module tc.rules
pub struct Body { pub pos: vec3 = vec3.ZERO, pub mass: f32 }
pub fn bad_cases(x: f32, y: i32) / pure -> i32 {
    let _a = x.to_i32_trunc()
    let _b = Body.{ pos: vec3.ZERO }
    let _c: soa Array[i32] = _?
    guard y > 0 else { let _z = 1 }
    defer { return 0 }
    return y
}
"#;
    let mut d = DiagBag::new();
    let pkg = load_single_source("tc.lngn", src, &mut d);
    let res = resolve_package(&pkg, &mut d);
    let _ = typecheck_package(&pkg, &res, TypeckConfig::default(), &mut d);
    let codes: Vec<&str> = d.diagnostics().iter().map(|x| x.code).collect();
    assert!(codes.contains(&"E0231")); // missing required `mass`
    assert!(codes.contains(&"E0280")); // invalid `soa` element `i32`
    assert!(codes.contains(&"E0260")); // non-diverging `guard else`
    assert!(codes.contains(&"E0261")); // `return` in `defer`
    assert!(codes.contains(&"E0710")); // unresolved `_?`
    assert!(d.diagnostics().iter().any(|x| x.message.contains("to_i32_trunc")));
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cargo test -p lngn-front --test typeck_layout`
Expected: FAIL with unresolved modules `types`, `layout`, `const_eval`, `hir`, `typeck`.

- [ ] **Step 3: Implement `types.rs`, `layout.rs`, `const_eval.rs`, `hir.rs`, and `typeck.rs`**

- `types.rs`: Represent all Core v1 types (`i8..i64`, `u8..u64`, `f16`/`f32`/`f64`, `bool`, `char`, `usize`/`isize`, `unit`, all 16 `le_*`/`be_*`, `vec2..4`/`ivec2..4`/`uvec2..4`/`mat4`/`quat`, `simd[T, N]` for `N in {2,4,8,16}` + `mask[N]`, all 2nd-class types & transient wrappers, `soa` containers, `Pool`/`Handle`/`FixedPool`/`OrderedMap`/`SnapshotSlab`/`SlabRef`, `FnPtr`/`FnHandle`, `Atomic[T]`, `Gpu*`, `Ptr`/`MutPtr`, nominal `struct`/`enum`/`interface`). Enforce `copy` (`<= 64B` `@copy` POD) and `Storable`.
- `layout.rs`: Compute exact layouts for `Default` (deterministic descending-align reorder), `@layout(c)` (`@tag(u8|u16|u32|i32)` default `i32`), `@layout(packed)` (0 padding, align 1, rejects `usize`/`isize`/`Atomic` `E0503`), and `@layout(gpu)` (Stage-0 whitelist `{f32, i32, u32, f16 w/ @gpu_cap(f16), vec2..4, ivec2..4, uvec2..4, quat, mat4, [T; N], nested @layout(gpu)}` -> `E0503`; `vec3` size 12 align 16; `@uniform` 16B array stride & nested-struct align; implicit `vec3`/uniform padding trap -> `E0504`). Compute `soa` column stride with 4 KiB power-of-two cache-set staggering (`4096 -> 4224`) and `@soa_split`.
- `const_eval.rs`: Pure AST constant evaluator supporting integer/bool/float const expressions and unit-enum discriminants with step counter bounded by `max_const_steps` (default `1_000_000`, `E0270`).
- `typeck.rs` & `hir.rs`: Local bidirectional typing (`f32`/`i32` literal defaults), zero implicit coercions (reject `.to_<I>_trunc()` on floats; enforce `_sat`/`_checked`), auto-views (`Array`/`[T; N]`/`FixedArray`/`TempList` -> `Slice`; `StaticStr`/`String` -> `Str`), struct defaults (`E0231`), inherent-then-interface method resolution (`E0242`), `guard` divergence (`E0260`), `defer` jump/`?` ban (`E0261`), `soa` concrete-struct check (`E0280`), explicit `return` on non-`unit` `fn`, monomorphization bounded by `--max-generic-instances=4096`, and `_?` hole recording (`HoleRecord`, emitting `E0710` unless `partial_mode`).

- [ ] **Step 4: Run test to verify it passes**

Run: `cargo test -p lngn-front --test typeck_layout`
Expected: PASS (`2 passed; 0 failed`).

- [ ] **Step 5: Commit**

```bash
git add crates/lngn-front/src/types.rs crates/lngn-front/src/layout.rs crates/lngn-front/src/const_eval.rs crates/lngn-front/src/hir.rs crates/lngn-front/src/typeck.rs crates/lngn-front/src/lib.rs crates/lngn-front/tests/typeck_layout.rs
git commit -m "feat(front): implement type checker, generics, canonical layouts (std430/soa), and const eval"
```

---

### Task 7: Ownership, Second-Class `Storable`, `RegionId` Partial Order, `Arena`/`Temp*`, Disjoint `soa` Borrows, `mut[x]` Closures, `@snapshot` & `@hot_state` Checker

**Files:**
- Create: `crates/lngn-front/src/borrow.rs`
- Modify: `crates/lngn-front/src/lib.rs`
- Test: `crates/lngn-front/tests/borrow_check.rs`

**Interfaces:**
- Consumes (`Tasks 1, 5, 6`): `DiagBag`, `LoadedPackage`, `ResolveResult`, `HirArena`, `TypeId`, `StrId`, `Span`.
- Produces (`lngn-front::borrow`):
  - `#[derive(Copy, Clone, Debug, PartialEq, Eq)] pub enum RegionId { Block(u32), Param(u16), Static }`
  - `pub fn region_outlives(src: RegionId, dst: RegionId, block_parents: &[Option<u32>]) -> bool`
  - `#[derive(Copy, Clone, Debug, PartialEq, Eq)] pub enum MutationKind { Assign, MutArg, MutMethod, MutCapture, MutRef }`
  - `pub struct MutationSite { pub binding: StrId, pub span: Span, pub kind: MutationKind }`
  - `pub struct BorrowCheckResult { pub mutations: Vec<MutationSite>, pub snapshot_types: Vec<TypeId>, pub hot_state_types: Vec<TypeId> }`
  - `pub fn check_borrows_and_memory(pkg: &LoadedPackage, resolved: &ResolveResult, hir: &HirArena, diags: &mut DiagBag) -> BorrowCheckResult`

- [ ] **Step 1: Write failing tests in `crates/lngn-front/tests/borrow_check.rs` (includes Review Focus #1, #3, #6)**

```rust
use lngn_front::borrow::{check_borrows_and_memory, region_outlives, RegionId};
use lngn_front::diag::DiagBag;
use lngn_front::module_loader::load_single_source;
use lngn_front::resolve::resolve_package;
use lngn_front::typeck::{typecheck_package, TypeckConfig};

#[test]
fn test_region_cross_param_and_arena_multi_source_return() {
    // Review Focus #1: Param(0) vs Param(1) incomparable -> E0342; Arena counts as a source in view return -> E0341
    assert!(!region_outlives(RegionId::Param(1), RegionId::Param(0), &[]));
    assert!(region_outlives(RegionId::Static, RegionId::Param(0), &[]));

    let src = r#"
module mem.rf1
pub fn bad_cross(mut out: TempSlice[i32], mut a: Arena) / pure {
    out = a.slice.[i32](4)
}
pub fn bad_multi_source(xs: Slice[i32], mut scratch: Arena) / pure -> Slice[i32] {
    let t = scratch.list.[i32](4)
    return t.as_slice()
}
pub fn good_arena_return(mut scratch: Arena) / pure -> TempList[i32] {
    let mut a = scratch.list.[i32](4)
    let mut b = scratch.list.[i32](4)
    a.push(1)
    b.push(2)
    return a
}
"#;
    let mut d = DiagBag::new();
    let pkg = load_single_source("rf1.lngn", src, &mut d);
    let res = resolve_package(&pkg, &mut d);
    let hir = typecheck_package(&pkg, &res, TypeckConfig::default(), &mut d);
    let _ = check_borrows_and_memory(&pkg, &res, &hir, &mut d);
    let codes: Vec<&str> = d.diagnostics().iter().map(|x| x.code).collect();
    assert!(codes.contains(&"E0342"));
    assert!(codes.contains(&"E0341"));
}

#[test]
fn test_mut_slice_param_rejected_e0311() {
    // Review Focus #3: bare non-mut MutSlice param rejected (E0311)
    let src = "module m\npub fn bad(xs: MutSlice[i32]) / pure { xs[0] = 1 }\n";
    let mut d = DiagBag::new();
    let pkg = load_single_source("m.lngn", src, &mut d);
    let res = resolve_package(&pkg, &mut d);
    let hir = typecheck_package(&pkg, &res, TypeckConfig::default(), &mut d);
    let _ = check_borrows_and_memory(&pkg, &res, &hir, &mut d);
    assert!(d.diagnostics().iter().any(|x| x.code == "E0311"));
}

#[test]
fn test_hot_state_rejects_fnptr_e0610() {
    // Review Focus #6: FnPtr in @hot_state rejected (E0610); Ptr/Array in @snapshot rejected (E0620); 2nd-class field rejected (E0340)
    let src = r#"
hot module g.live
@hot_state
pub struct State { pub cb: FnPtr[fn(i32) / pure] }
@snapshot
pub struct Snap { pub arr: Array[i32] }
pub struct BadField { pub view: Slice[i32] }
"#;
    let mut d = DiagBag::new();
    let pkg = load_single_source("hot.lngn", src, &mut d);
    let res = resolve_package(&pkg, &mut d);
    let hir = typecheck_package(&pkg, &res, TypeckConfig::default(), &mut d);
    let _ = check_borrows_and_memory(&pkg, &res, &hir, &mut d);
    let codes: Vec<&str> = d.diagnostics().iter().map(|x| x.code).collect();
    assert!(codes.contains(&"E0610"));
    assert!(codes.contains(&"E0620"));
    assert!(codes.contains(&"E0340"));
}

#[test]
fn test_disjoint_soa_borrows_closures_and_packed_ptr_e0505() {
    let src = r#"
module m.b
pub struct Particle { pub pos: vec3, pub vel: vec3 }
@layout(packed)
pub struct Pkt { pub tag: u8, pub val: u32 }
fn step_cols(mut pos: Slice[vec3], vel: Slice[vec3]) / pure {}
fn pair(mut a: i32, mut b: i32) / pure {}
pub fn ok_disjoint(mut ps: soa Slice[Particle], xs: Slice[i32]) / pure {
    let mut acc = 0
    for_each(xs, mut[acc] |x| { acc += x })
    step_cols(mut ps.pos, ps.vel)
}
pub fn bad_overlap_and_packed(mut arr: Slice[i32], i: usize, j: usize, pkt: Pkt) / unsafe {
    let mut n = 0
    for_each(arr, |x| { n += x })
    pair(mut arr[i], mut arr[j])
    let _p: Ptr[u32] = Ptr.[u32].of(pkt.val)
}
"#;
    let mut d = DiagBag::new();
    let pkg = load_single_source("b.lngn", src, &mut d);
    let res = resolve_package(&pkg, &mut d);
    let hir = typecheck_package(&pkg, &res, TypeckConfig::default(), &mut d);
    let out = check_borrows_and_memory(&pkg, &res, &hir, &mut d);
    let codes: Vec<&str> = d.diagnostics().iter().map(|x| x.code).collect();
    assert!(codes.contains(&"E0320")); // undeclared mut[n] capture
    assert!(codes.contains(&"E0312")); // overlapping arr[*] borrows
    assert!(codes.contains(&"E0505")); // aligned pointer to @layout(packed) field
    assert!(!out.mutations.is_empty());
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cargo test -p lngn-front --test borrow_check`
Expected: FAIL with unresolved module `lngn_front::borrow`.

- [ ] **Step 3: Implement `crates/lngn-front/src/borrow.rs`**

Implement all Section 5.2 static memory safety passes in one modular file:
- Definite-initialization & affine move tracking (`E0305`), immutable assignment target (`E0302`), `mut self` receiver mutability (`E0310`), bare non-`mut` `MutSlice`/`soa MutSlice` parameter rejection (`E0311`), and move-out-of-`Ref`/`MutRef`/slice rejection (`E0315`).
- Place-prefix disjoint borrow checker normalizing dynamic indices to `root[*]`: permits disjoint struct fields and `soa` columns (`mut ps.pos` + `ps.vel`), rejects overlapping mutable borrows (`E0312`), and verifies `mut[x]` closure captures (`E0320`) + capture exclusivity.
- 4 Second-Class Rules: (1) `T: Storable` (`E0340`), (2) `region_outlives` partial order (`Block(in) < Block(out) < Param(i) < Static`, incomparable `Param(i)` vs `Param(j)`, `E0342`), (3) Single-Source Return Rule (`0` -> `Static` only; `1` `Arena` -> `Temp*`; `1` borrowed source counting `Arena` -> view; `>= 2` -> `E0341`), (4) non-aliasing fixed-capacity `TempList`/`TempSlice` tied to `RegionId(scratch)`.
- Structural audits: `@snapshot` transitive pointer/heap/`FnPtr`/`FnHandle` ban (`E0620`, permitting `FixedArray`, `FixedPool`, `soa FixedPool`, `SnapshotSlab`, `SlabRef`), `@hot_state` `FnPtr` ban (`E0610`), and aligned pointer-to-`@layout(packed)` field ban (`E0505`). Record all `MutationSite`s for Task 15 (`lngn query mutations`).

- [ ] **Step 4: Run test to verify it passes**

Run: `cargo test -p lngn-front --test borrow_check`
Expected: PASS (`4 passed; 0 failed`).

- [ ] **Step 5: Commit**

```bash
git add crates/lngn-front/src/borrow.rs crates/lngn-front/src/lib.rs crates/lngn-front/tests/borrow_check.rs
git commit -m "feat(front): implement MVS borrow checker, RegionId partial order, Storable, @snapshot, and @hot_state checks"
```

---

### Task 8: 4-Bit Capability Effects, `@deterministic`/`@fp(strict|fast)`, `par_for` Race Checker & Executable Contracts

**Files:**
- Create: `crates/lngn-front/src/effects.rs`
- Modify: `crates/lngn-front/src/lib.rs`
- Test: `crates/lngn-front/tests/effects_contracts.rs`

**Interfaces:**
- Consumes (`Tasks 1, 5, 6`): `DiagBag`, `CauseFrame`, `LoadedPackage`, `ResolveResult`, `HirArena`, `SymId`, `Span`.
- Produces (`lngn-front::effects`):
  - `#[derive(Copy, Clone, Debug, PartialEq, Eq)] pub struct EffectMask(pub u8)` (`PURE = 0`, `ALLOC = 1`, `IO = 2`, `GPU = 4`, `UNSAFE = 8`, `contains(self, EffectMask) -> bool`, `names(self) -> Vec<&'static str>`)
  - `#[derive(Copy, Clone, Debug, PartialEq, Eq)] pub enum FpMode { Strict, Fast }`
  - `#[derive(Copy, Clone, Debug, PartialEq, Eq)] pub enum CallKind { Direct, Interface, FnHandle }`
  - `pub struct CallEdge { pub caller: SymId, pub callee: SymId, pub introduced: EffectMask, pub span: Span, pub kind: CallKind }`
  - `pub struct EffectCheckResult { pub fn_effects: Vec<(SymId, EffectMask, bool)>, pub call_edges: Vec<CallEdge>, pub debug_trace_spans: Vec<Span>, pub human_spec_spans: Vec<Span> }`
  - `pub fn check_effects_and_contracts(pkg: &LoadedPackage, resolved: &ResolveResult, hir: &HirArena, diags: &mut DiagBag) -> EffectCheckResult`

- [ ] **Step 1: Write failing tests in `crates/lngn-front/tests/effects_contracts.rs` (includes Review Focus #3)**

```rust
use lngn_front::diag::DiagBag;
use lngn_front::effects::{check_effects_and_contracts, EffectMask};
use lngn_front::module_loader::{load_package_dag, load_single_source};
use lngn_front::resolve::resolve_package;
use lngn_front::typeck::{typecheck_package, TypeckConfig};

#[test]
fn test_4bit_effects_unchecked_deterministic_and_par_for_races() {
    assert!(EffectMask(EffectMask::ALLOC | EffectMask::IO).contains(EffectMask(EffectMask::IO)));
    let src = r#"
module eff.check
fn log() / io {}
@deterministic
pub fn sim(mut xs: Slice[i32], cb: FnPtr[fn(i32) / pure]) / pure {
    log()
    @unchecked { let _ = xs[0] }
    @fp(fast) { let _ = 1.0 + 2.0 }
    cb(1)
    let mut outer = 0
    par_for mut x in xs {
        outer += x
        if x == 0 { break }
    }
    debug_trace!("ok", xs.len())
}
"#;
    let mut d = DiagBag::new();
    let pkg = load_single_source("eff.lngn", src, &mut d);
    let res = resolve_package(&pkg, &mut d);
    let hir = typecheck_package(&pkg, &res, TypeckConfig::default(), &mut d);
    let out = check_effects_and_contracts(&pkg, &res, &hir, &mut d);
    let codes: Vec<&str> = d.diagnostics().iter().map(|x| x.code).collect();
    assert!(codes.contains(&"E0412")); // log() + @unchecked in / pure
    assert!(codes.contains(&"E0425")); // @fp(fast) + unverified FnPtr in @deterministic
    assert!(codes.contains(&"E0430")); // par_for capturing outer `mut`
    assert!(codes.contains(&"E0431")); // `break` inside par_for
    assert_eq!(out.debug_trace_spans.len(), 1); // debug_trace! legal in / pure
}

#[test]
fn test_invariant_external_write_e0706_and_contract_rules() {
    // Review Focus #3: writing field of invariant-bearing struct from another module triggers E0706;
    // impure contract triggers E0702; old(result) / nested old(old(x)) triggers E0703.
    let tmp = std::env::temp_dir().join("lngn_test_inv_e0706");
    let _ = std::fs::remove_dir_all(&tmp);
    std::fs::create_dir_all(tmp.join("src")).unwrap();
    std::fs::write(tmp.join("lngn.toml"), "name = \"inv\"\nversion = \"0.1.0\"\n").unwrap();
    std::fs::write(tmp.join("src/enemy.lngn"), "module inv.enemy\npub struct Enemy {\n    pub hp: f32 = 100.0\n    invariant @human_spec: self.hp >= 0.0\n}\n").unwrap();
    std::fs::write(tmp.join("src/caller.lngn"), r#"
module inv.caller
import inv.enemy.{Enemy}
fn bump(mut x: i32) / pure -> bool { x += 1; return true }
pub fn bad(mut e: Enemy, mut n: i32) / pure -> i32
    requires bump(mut n)
    ensures old(result) == 0 and old(old(n)) == n
{
    e.hp = -5.0
    return 0
}
"#).unwrap();
    let mut d = DiagBag::new();
    let pkg = load_package_dag(tmp.to_str().unwrap(), &mut d).unwrap();
    let res = resolve_package(&pkg, &mut d);
    let hir = typecheck_package(&pkg, &res, TypeckConfig::default(), &mut d);
    let out = check_effects_and_contracts(&pkg, &res, &hir, &mut d);
    let _ = std::fs::remove_dir_all(&tmp);
    let codes: Vec<&str> = d.diagnostics().iter().map(|x| x.code).collect();
    assert!(codes.contains(&"E0706"));
    assert!(codes.contains(&"E0702"));
    assert!(codes.contains(&"E0703"));
    assert_eq!(out.human_spec_spans.len(), 1);
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cargo test -p lngn-front --test effects_contracts`
Expected: FAIL with unresolved module `lngn_front::effects`.

- [ ] **Step 3: Implement `crates/lngn-front/src/effects.rs`**

- Check 4-bit capability subset `(caller & callee) == callee` (`E0412` with populated `cause_chain` and `debug_trace!` fix suggestion for `/ io` calls in `/ pure`), gate `@unchecked { ... }` under `/ unsafe` or enclosing `unsafe { ... }`, resolve `effect E` polymorphism, allow `arena s(mut backing)`/`arena sub(mut outer)`/`scratch.list(...)` in `/ pure` while requiring `/ alloc` for heap `Allocator` and `arena s(mut alloc, bytes)`.
- Verify `@deterministic` transitive closure (forbids `@fp(fast)`, `io`, `gpu`, `unsafe`, ptr-to-int, unordered maps, and unverified generic/interface/`FnPtr`/`FnHandle` calls -> `E0425`).
- Verify `par_for` bodies forbid outer `mut`/`Arena` captures (`E0430`) and `break`/`return`/`?` (`E0431`).
- Verify `requires`/`ensures`/`invariant` are strictly pure (`/ pure`, 0 `mut` args/captures, `E0702`), `old(expr)` references only params/`self` with `Storable + copy` type and no nesting (`E0703`, warn `W0705` if `sizeof > 256B`), interface contract inheritance, and external direct field writes on invariant-bearing structs (`E0706`). Record all `CallEdge`s, `debug_trace!` spans, and `@human_spec` spans.

- [ ] **Step 4: Run test to verify it passes**

Run: `cargo test -p lngn-front --test effects_contracts`
Expected: PASS (`2 passed; 0 failed`).

- [ ] **Step 5: Commit**

```bash
git add crates/lngn-front/src/effects.rs crates/lngn-front/src/lib.rs crates/lngn-front/tests/effects_contracts.rs
git commit -m "feat(front): implement 4-bit effect lattice, @deterministic, par_for race checks, and contract verification"
```

---

### Task 9: Frozen `CpuMIR` + `GpuMIR` Lowering, Static SSA/GPU Uniformity Verifier, Zero-UB Lowering & `pipeline` Manifests

**Files:**
- Create: `crates/lngn-front/src/mir.rs`, `crates/lngn-front/src/lower_mir.rs`, `crates/lngn-front/src/mir_verify.rs`
- Modify: `crates/lngn-front/src/lib.rs`
- Test: `crates/lngn-front/tests/mir_lower.rs`

**Interfaces:**
- Consumes (`Tasks 1, 5, 6, 7, 8`): `Arena`, `MirFuncId`, `MirBlockId`, `MirInstId`, `MirValId`, `TypeId`, `SymId`, `Span`, `DiagBag`, `LoadedPackage`, `ResolveResult`, `HirArena`, `TypeTable`, `TypeLayout`, `BorrowCheckResult`, `EffectCheckResult`, `FpMode`.
- Produces (`lngn-front::mir`, `lower_mir`, `mir_verify`):
  - `#[derive(Copy, Clone, Debug, PartialEq, Eq)] pub enum BuildProfile { Debug, GameDev, ReleaseSafe, ReleaseFast }`
  - `pub enum MirOp` (complete frozen Section 6.2 shared, `CpuMIR`-only, and `GpuMIR`-only opcodes — zero `undef`!)
  - `pub struct MirInst { pub result: Option<MirValId>, pub ty: TypeId, pub op: MirOp, pub span: Span }`
  - `pub struct MirBlock { pub id: MirBlockId, pub params: Vec<(MirValId, TypeId)>, pub insts: Vec<MirInstId>, pub term: MirTerm }`
  - `pub struct CpuMirFunc { pub sym: SymId, pub name: String, pub is_pub: bool, pub is_hot: bool, pub is_deterministic: bool, pub fp_mode: FpMode, pub params: Vec<(MirValId, TypeId)>, pub ret_ty: TypeId, pub blocks: Arena<MirBlockId, MirBlock>, pub insts: Arena<MirInstId, MirInst> }`
  - `pub struct GpuMirFunc { pub sym: SymId, pub name: String, pub stage: GpuStage, pub workgroup_size: [u32; 3], pub fp_mode: FpMode, pub params: Vec<GpuParam>, pub workgroup_vars: Vec<GpuWorkgroupVar>, pub blocks: Arena<MirBlockId, MirBlock>, pub insts: Arena<MirInstId, MirInst> }`
  - `pub struct PipelineManifest { pub name: String, pub kind: PipelineKind, pub bind_groups: Vec<String>, pub push_const: Option<String>, pub workgroup_size: Option<[u32; 3]> }`
  - `pub struct TypeSchemaField { pub name: String, pub formerly: Option<String>, pub ty: TypeId, pub offset: u32, pub size: u32, pub default_bytes: Vec<u8> }`
  - `pub struct TypeSchemaDesc { pub name: String, pub layout_hash: u64, pub size: u32, pub align: u32, pub fields: Vec<TypeSchemaField> }`
  - `pub struct MirModule { pub profile: BuildProfile, pub types: TypeTable, pub layouts: Vec<Option<TypeLayout>>, pub cpu_funcs: Arena<MirFuncId, CpuMirFunc>, pub gpu_funcs: Arena<MirFuncId, GpuMirFunc>, pub pipelines: Vec<PipelineManifest>, pub hot_schemas: Vec<TypeSchemaDesc> }`
  - `pub fn lower_to_mir(pkg: &LoadedPackage, resolved: &ResolveResult, hir: &HirArena, borrows: &BorrowCheckResult, effects: &EffectCheckResult, profile: BuildProfile, diags: &mut DiagBag) -> MirModule`
  - `pub fn verify_mir(mir: &MirModule, diags: &mut DiagBag) -> bool`

- [ ] **Step 1: Write failing tests in `crates/lngn-front/tests/mir_lower.rs` (includes Review Focus #3 `?` order)**

```rust
use lngn_front::borrow::check_borrows_and_memory;
use lngn_front::diag::DiagBag;
use lngn_front::effects::check_effects_and_contracts;
use lngn_front::lower_mir::lower_to_mir;
use lngn_front::mir::{BuildProfile, MirOp};
use lngn_front::mir_verify::verify_mir;
use lngn_front::module_loader::load_single_source;
use lngn_front::resolve::resolve_package;
use lngn_front::typeck::{typecheck_package, TypeckConfig};

#[test]
fn test_mir_try_early_return_runs_defer_arena_ensures_order() {
    // Review Focus #3: `?` early return lowers in exact order: (1) defer LIFO, (2) arena.reset/drops, (3) ensures(result)
    let src = r#"
module m.try_order
fn fail() / pure -> Option[i32] { return Option.[i32].None }
pub fn run(mut b: ArenaBacking) / pure -> Option[i32]
    ensures true
{
    arena s(mut b) {
        let _ = s.list.[i32](4)
        defer { debug_trace!("d1") }
        let v = fail()?
        return Option.[i32].Some(v)
    }
    return Option.[i32].None
}
"#;
    let mut d = DiagBag::new();
    let pkg = load_single_source("try.lngn", src, &mut d);
    let res = resolve_package(&pkg, &mut d);
    let hir = typecheck_package(&pkg, &res, TypeckConfig::default(), &mut d);
    let borrows = check_borrows_and_memory(&pkg, &res, &hir, &mut d);
    let eff = check_effects_and_contracts(&pkg, &res, &hir, &mut d);
    let mir = lower_to_mir(&pkg, &res, &hir, &borrows, &eff, BuildProfile::Debug, &mut d);
    assert!(verify_mir(&mir, &mut d), "{:?}", d.diagnostics());

    let f = mir.cpu_funcs.iter().find(|(_, f)| f.name.ends_with("run")).unwrap().1;
    let ops: Vec<&MirOp> = f.insts.iter().map(|(_, i)| &i.op).collect();
    let i_defer = ops.iter().position(|o| matches!(o, MirOp::DebugTrace { .. })).unwrap();
    let i_arena = ops.iter().position(|o| matches!(o, MirOp::ArenaReset { .. })).unwrap();
    let i_ensures = ops.iter().rposition(|o| matches!(o, MirOp::ContractCheck { .. })).unwrap();
    assert!(i_defer < i_arena && i_arena < i_ensures);
}

#[test]
fn test_mir_4_profiles_and_gpu_recursion_e0510_and_uniformity_e0515() {
    let src = r#"
module m.gpu_bad
@gpu(compute, workgroup: [64, 1, 1])
pub fn rec(@builtin(global_id) id: uvec3) / gpu {
    if id.x > 0u32 {
        workgroup_barrier()
    }
    rec(id)
}
pub fn add(a: i32, b: i32) / pure -> i32 {
    debug_trace!("add")
    return a + b
}
"#;
    let mut d = DiagBag::new();
    let pkg = load_single_source("g.lngn", src, &mut d);
    let res = resolve_package(&pkg, &mut d);
    let hir = typecheck_package(&pkg, &res, TypeckConfig::default(), &mut d);
    let borrows = check_borrows_and_memory(&pkg, &res, &hir, &mut d);
    let eff = check_effects_and_contracts(&pkg, &res, &hir, &mut d);
    let mir_fast = lower_to_mir(&pkg, &res, &hir, &borrows, &eff, BuildProfile::ReleaseFast, &mut d);
    assert!(!verify_mir(&mir_fast, &mut d));
    let codes: Vec<&str> = d.diagnostics().iter().map(|x| x.code).collect();
    assert!(codes.contains(&"E0510")); // GPU recursion
    assert!(codes.contains(&"E0515")); // non-uniform barrier under `id.x > 0u32`

    // In ReleaseFast: `a + b` lowers to IAddWrap (zero UB), debug_trace! stripped (0 ops):
    let add_fn = mir_fast.cpu_funcs.iter().find(|(_, f)| f.name.ends_with("add")).unwrap().1;
    assert!(add_fn.insts.iter().any(|(_, i)| matches!(i.op, MirOp::IAddWrap(_, _))));
    assert!(!add_fn.insts.iter().any(|(_, i)| matches!(i.op, MirOp::DebugTrace { .. })));
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cargo test -p lngn-front --test mir_lower`
Expected: FAIL with unresolved modules `mir`, `lower_mir`, `mir_verify`.

- [ ] **Step 3: Implement `mir.rs`, `lower_mir.rs`, and `mir_verify.rs`**

- `mir.rs`: Define all Section 6.2 frozen SSA opcodes (`ConstInt`/`ConstFloat`/`ConstVec`/`ConstZero`, `IAddTrap`/`IAddWrap`/`IAddSat` + sub/mul/div/rem, `Bit*`/`ShlMask`/`ShrArithMask`/`ShrLogicMask`, `FAdd{Strict,Fast}`..`FmaIeee`/`FMinNum`/`FMaxNum`/`FMinNan`/`FMaxNan`/`FCanonNan`, `F2ISat`/`F2IChecked`/`I2F`/`IntTrunc`/`IntSext`/`IntZext`/`Bitcast`/`Bswap`, `Vec*`/`Simd*`/`MathCore`, `StackAlloc`/`Load`/`Store`/`LoadUnaligned`/`StoreUnaligned`/`GepField`/`GepElem`/`BoundsCheck`/`ArenaEnter`/`ArenaBump`/`ArenaReset`/`PoolLookupGen`/`Atomic*`, `ParForDispatch`/`CallIndirect`/`CallFnHandle`/`FfiCall`/`FpGuardEnter`/`FpGuardExit`, `ContractCheck`/`EnforceCheck`/`DebugTrace`/`ProfileZoneBegin`/`ProfileZoneEnd`, and all `Gpu*` ops).
- `lower_mir.rs`:
  - Apply the exact Section 3 Tension 5 4-profile table: standard int `+ - *` -> `*Trap` in `Debug`/`GameDev`/`ReleaseSafe`, `*Wrap` in `ReleaseFast`; `/` & `%` -> `*Trap` in all 4 profiles; `@unchecked` still traps in `Debug`/`GameDev` and bypasses bounds only in `ReleaseSafe`/`ReleaseFast`; contracts ON in `Debug`/`GameDev`, `pub` `O(1)` `requires` ON in `ReleaseSafe`, ALL stripped in `ReleaseFast` (never UB hints); `enforce` ON in all 4 profiles; `debug_trace!` and `hot_schemas` (`TypeSchemaDesc`) stripped to empty in `ReleaseSafe`/`ReleaseFast`.
  - Lower `?` early returns in exact order: LIFO `defer`, inner `arena.reset`/RAII drops, `ensures` (with `result` bound to `Err`/`None`). Lower `@snapshot` construction with explicit `ConstZero` padding zeroing, `soa` element proxies to indexed column loads/stores, and closed `pipeline` declarations to `PipelineManifest`.
- `mir_verify.rs`: Verify SSA single-definition dominance and zero undefined values on all `CpuMirFunc`/`GpuMirFunc`; on `GpuMirFunc`, verify acyclic call graph (`E0510`), legal GPU types/address spaces, structured CFG, and WGSL/Bento static uniformity taint analysis rejecting `GpuBarrier*`/`GpuTexSample` inside divergent (`global_id`/`local_id`/storage-dependent) control flow (`E0515`).

- [ ] **Step 4: Run test to verify it passes**

Run: `cargo test -p lngn-front --test mir_lower`
Expected: PASS (`2 passed; 0 failed`).

- [ ] **Step 5: Commit**

```bash
git add crates/lngn-front/src/mir.rs crates/lngn-front/src/lower_mir.rs crates/lngn-front/src/mir_verify.rs crates/lngn-front/src/lib.rs crates/lngn-front/tests/mir_lower.rs
git commit -m "feat(front): implement frozen CpuMIR/GpuMIR lowering, 4-profile zero-UB semantics, and GPU uniformity verifier"
```

---

### Task 10: Strict C11 Backend, CORE-MATH/LLVM-libc C Runtime (`< 32 KB`) & `--emit-bundle` Console Packager

**Files:**
- Create: `runtime/c/lngn_rt.h`, `runtime/c/lngn_rt.c`, `runtime/c/lngn_math.c`
- Modify: `crates/lngn-back/Cargo.toml`, `crates/lngn-back/src/lib.rs`
- Create: `crates/lngn-back/src/c11.rs`, `crates/lngn-back/src/bundle.rs`
- Test: `crates/lngn-back/tests/c11_backend.rs`

**Interfaces:**
- Consumes (`Tasks 1, 9`): `MirModule`, `CpuMirFunc`, `MirOp`, `BuildProfile`, `SourceMap`, `sha256_hex`, `JsonWriter`.
- Produces (`lngn-back`):
  - `#[derive(Copy, Clone, Debug, PartialEq, Eq)] pub enum TargetArch { X86_64, Aarch64, Riscv64, Wasm32 }`
  - `#[derive(Copy, Clone, Debug, PartialEq, Eq)] pub enum CCompilerKind { Clang, Gcc, Msvc }`
  - `pub struct TargetSpec { pub triple: String, pub arch: TargetArch, pub wasm_threads: bool, pub profile_hooks: bool, pub gpu_debug_traps: bool }` (`pub fn host_default() -> Self`)
  - `pub struct C11Unit { pub name: String, pub header: String, pub source: String }`
  - `pub fn emit_c11(mir: &MirModule, sm: &SourceMap, target: &TargetSpec) -> Vec<C11Unit>`
  - `pub struct BundleManifest { pub out_dir: String, pub files: Vec<String>, pub sha256_manifest: String }`
  - `pub fn emit_c11_bundle(mir: &MirModule, sm: &SourceMap, target: &TargetSpec, out_dir: &str, compiler_kind: CCompilerKind) -> Result<BundleManifest, String>`

- [ ] **Step 1: Write failing tests in `crates/lngn-back/tests/c11_backend.rs` (includes Review Focus #4)**

```rust
use lngn_back::bundle::emit_c11_bundle;
use lngn_back::c11::emit_c11;
use lngn_back::{CCompilerKind, TargetSpec};
use lngn_front::borrow::check_borrows_and_memory;
use lngn_front::diag::DiagBag;
use lngn_front::effects::check_effects_and_contracts;
use lngn_front::lower_mir::lower_to_mir;
use lngn_front::mir::BuildProfile;
use lngn_front::module_loader::load_single_source;
use lngn_front::resolve::resolve_package;
use lngn_front::typeck::{typecheck_package, TypeckConfig};

#[test]
fn test_c11_strict_fp_pragmas_flags_and_zero_ub_codegen() {
    // Review Focus #4: compiler-guarded FMA pragmas + compile_commands.json flags + unsigned wrap + div/shift/NaN->0 guards
    let src = r#"
module c11.rf4
pub fn edge(a: i32, b: i32, x: f32) / pure -> i32 {
    let w = a +% b
    let sh = w << 35
    let sat = x.to_i32_sat()
    let q = sh / b
    return q +% sat
}
"#;
    let mut d = DiagBag::new();
    let pkg = load_single_source("rf4.lngn", src, &mut d);
    let res = resolve_package(&pkg, &mut d);
    let hir = typecheck_package(&pkg, &res, TypeckConfig::default(), &mut d);
    let borrows = check_borrows_and_memory(&pkg, &res, &hir, &mut d);
    let eff = check_effects_and_contracts(&pkg, &res, &hir, &mut d);
    let mir = lower_to_mir(&pkg, &res, &hir, &borrows, &eff, BuildProfile::ReleaseSafe, &mut d);
    let target = TargetSpec::host_default();
    let units = emit_c11(&mir, &pkg.source_map, &target);
    let c_src = &units[0].source;
    assert!(c_src.contains("#if defined(_MSC_VER)\n#pragma fp_contract(off)"));
    assert!(c_src.contains("#elif defined(__clang__)\n#pragma STDC FP_CONTRACT OFF"));
    assert!(c_src.contains("(uint32_t)")); // UB-free unsigned wrapping cast
    assert!(c_src.contains("lngn_idiv_i32_trap")); // div-0 & INT_MIN/-1 guard
    assert!(c_src.contains("& 31u")); // shift count mask mod 32
    assert!(c_src.contains("lngn_f32_to_i32_sat")); // NaN -> 0 saturating cast
    assert!(c_src.contains("#line "));

    let tmp = std::env::temp_dir().join("lngn_c11_bundle_test");
    let _ = std::fs::remove_dir_all(&tmp);
    let clang_b = emit_c11_bundle(&mir, &pkg.source_map, &target, tmp.to_str().unwrap(), CCompilerKind::Clang).unwrap();
    let cc_json = std::fs::read_to_string(tmp.join("compile_commands.json")).unwrap();
    assert!(cc_json.contains("-ffp-contract=off"));
    assert!(cc_json.contains("-fno-strict-aliasing"));
    assert!(clang_b.sha256_manifest.contains("lngn_rt.c"));
    let _ = std::fs::remove_dir_all(&tmp);

    // Also verify MSVC flag generation:
    let tmp_m = std::env::temp_dir().join("lngn_c11_bundle_msvc");
    let _ = std::fs::remove_dir_all(&tmp_m);
    let _ = emit_c11_bundle(&mir, &pkg.source_map, &target, tmp_m.to_str().unwrap(), CCompilerKind::Msvc).unwrap();
    let msvc_json = std::fs::read_to_string(tmp_m.join("compile_commands.json")).unwrap();
    assert!(msvc_json.contains("/fp:precise"));
    let _ = std::fs::remove_dir_all(&tmp_m);
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cargo test -p lngn-back --test c11_backend`
Expected: FAIL with unresolved modules `lngn_back::c11` and `lngn_back::bundle`.

- [ ] **Step 3: Implement `runtime/c/{lngn_rt.h,lngn_rt.c,lngn_math.c}`, `crates/lngn-back/src/c11.rs`, and `crates/lngn-back/src/bundle.rs`**

- `runtime/c/lngn_rt.h` & `lngn_rt.c`: Provide deterministic trap + `.lngn-repro` hook, UB-free checked/wrapping/saturating arithmetic helpers (`lngn_iadd_i32_trap`, `lngn_idiv_i32_trap` guarding `b == 0 || (a == INT32_MIN && b == -1)`, `lngn_f32_to_i32_sat` clamping `NaN -> 0`), `memcpy`-based bitcast & unaligned load/store helpers, `Allocator`/`Arena`/`Pool`/`Handle`/`SnapshotSlab` C11 structs, `@fp_guard` MXCSR/FPCR verify/restore, C11 `<stdatomic.h>` wrappers, and minimal `par_for` runner (kept `< 32 KB` stripped).
- `runtime/c/lngn_math.c`: Built-in correctly-rounded `<= 0.5 ULP` CORE-MATH/LLVM-libc algorithms for `sin`, `cos`, `tan`, `asin`, `acos`, `atan2`, `exp`, `log`, `pow`, `cbrt`, `hypot` (never calling OS `libm`), exact software-fallback IEEE-754 `lngn_fma_f32`/`f64`, canonical `min_num`/`max_num`/`min_nan`/`max_nan`, and canonical quiet NaN (`0x7FC00000u` / `0x7FF8000000000000ULL`) bitcast helpers.
- `c11.rs`: Lower every `CpuMIR` function and layout-verified struct (`_Alignas(N)`) into split C11 `.h`/`.c` units with `#line` directives, emitting the exact Section 6.1 compiler-guarded FP contraction pragmas, unsigned wrapping casts, `memcpy` bitcasts, shift masking (`& (BITS - 1)`), and explicit trap helpers.
- `bundle.rs`: Emit self-contained `--emit-bundle=<dir>` containing all `.c`/`.h` units, embedded `runtime/c/*` (excluding `lngn_hot.*` in `ReleaseSafe`/`ReleaseFast`), deterministic `compile_commands.json` (`-std=c11 -ffp-contract=off -fno-strict-aliasing` for Clang/GCC/console LLVM; `/std:c11 /fp:precise` for MSVC/Xbox GDK), and sorted `manifest.sha256` (zero timestamps, G10).

- [ ] **Step 4: Run test to verify it passes**

Run: `cargo test -p lngn-back --test c11_backend`
Expected: PASS (`1 passed; 0 failed`).

- [ ] **Step 5: Commit**

```bash
git add runtime/c/lngn_rt.h runtime/c/lngn_rt.c runtime/c/lngn_math.c crates/lngn-back/Cargo.toml crates/lngn-back/src/lib.rs crates/lngn-back/src/c11.rs crates/lngn-back/src/bundle.rs crates/lngn-back/tests/c11_backend.rs
git commit -m "feat(back): implement Strict C11 backend, CORE-MATH runtime, and --emit-bundle console packager"
```

---

### Task 11: Cranelift Fast-Dev/GameDev Backend & `hot module` / `@hot_state` / `FnHandle` Hot-Reload Harness

**Files:**
- Create: `runtime/c/lngn_hot.h`, `runtime/c/lngn_hot.c`
- Create: `crates/lngn-back/src/cranelift.rs`, `crates/lngn-back/src/hot_reload.rs`
- Modify: `crates/lngn-back/Cargo.toml`, `crates/lngn-back/src/lib.rs`
- Test: `crates/lngn-back/tests/cranelift_hot.rs`

**Interfaces:**
- Consumes (`Tasks 1, 9, 10`): `MirModule`, `CpuMirFunc`, `MirOp`, `BuildProfile`, `TypeSchemaDesc`, `TypeSchemaField`, `TargetSpec`, `TargetArch`, `sha256`.
- Produces (`lngn-back::cranelift`, `hot_reload`):
  - `pub struct ObjectArtifact { pub bytes: Vec<u8>, pub exported_symbols: Vec<String> }`
  - `pub fn compile_cranelift_object(mir: &MirModule, target: &TargetSpec) -> Result<ObjectArtifact, String>`
  - `pub fn jit_exec_i64(mir: &MirModule, entry_name: &str, args: &[i64]) -> Result<i64, String>`
  - `pub struct HotModuleImage { pub schema_bytes: Vec<u8>, pub fn_table: Vec<(String, u64)>, pub layout_hash: u64 }`
  - `pub struct HotSwapReport { pub elapsed_ms: u64, pub in_place: bool, pub migrated_fields: u32, pub reset_fields: u32, pub warnings: Vec<String> }`
  - `pub fn build_hot_module_image(mir: &MirModule) -> HotModuleImage`
  - `pub fn migrate_hot_state(old_schema: &TypeSchemaDesc, new_schema: &TypeSchemaDesc, old_buf: &[u8]) -> (Vec<u8>, HotSwapReport)`
  - `pub fn invoke_fnhandle(table: &[(String, Option<fn(u64) -> u64>)], handle_id: usize, arg: u64) -> Result<u64, String>`

- [ ] **Step 1: Write failing tests in `crates/lngn-back/tests/cranelift_hot.rs` (includes Review Focus #6)**

```rust
use lngn_back::cranelift::{compile_cranelift_object, jit_exec_i64};
use lngn_back::hot_reload::{build_hot_module_image, invoke_fnhandle, migrate_hot_state};
use lngn_back::TargetSpec;
use lngn_front::diag::DiagBag;
use lngn_front::effects::check_effects_and_contracts;
use lngn_front::lower_mir::lower_to_mir;
use lngn_front::mir::{BuildProfile, TypeSchemaDesc, TypeSchemaField};
use lngn_front::module_loader::load_single_source;
use lngn_front::resolve::resolve_package;
use lngn_front::typeck::{typecheck_package, TypeckConfig};

#[test]
fn test_cranelift_jit_and_object_emit_zero_ub() {
    let src = "module cl.demo\npub fn compute(a: i64, b: i64) / pure -> i64 { return (a +% b) *% 3 }\n";
    let mut d = DiagBag::new();
    let pkg = load_single_source("cl.lngn", src, &mut d);
    let res = resolve_package(&pkg, &mut d);
    let hir = typecheck_package(&pkg, &res, TypeckConfig::default(), &mut d);
    let borrows = lngn_front::borrow::check_borrows_and_memory(&pkg, &res, &hir, &mut d);
    let eff = check_effects_and_contracts(&pkg, &res, &hir, &mut d);
    let mir = lower_to_mir(&pkg, &res, &hir, &borrows, &eff, BuildProfile::GameDev, &mut d);

    let obj = compile_cranelift_object(&mir, &TargetSpec::host_default()).unwrap();
    assert!(!obj.bytes.is_empty());
    assert_eq!(jit_exec_i64(&mir, "cl__demo__compute", &[4, 6]).unwrap(), 30);
}

#[test]
fn test_hot_reload_migration_deleted_fnhandle_and_release_zero_bytes() {
    // Review Focus #6: @formerly field migration, deleted FnHandle dev trap, 0-byte release_* strip
    let src = "hot module g.live\n@hot_state\npub struct Enemy { @formerly(\"health\") pub hp: f32 = 100.0 }\npub fn tick() / pure -> i32 { return 1 }\n";
    let mut d = DiagBag::new();
    let pkg = load_single_source("live.lngn", src, &mut d);
    let res = resolve_package(&pkg, &mut d);
    let hir = typecheck_package(&pkg, &res, TypeckConfig::default(), &mut d);
    let borrows = lngn_front::borrow::check_borrows_and_memory(&pkg, &res, &hir, &mut d);
    let eff = check_effects_and_contracts(&pkg, &res, &hir, &mut d);

    let mir_dev = lower_to_mir(&pkg, &res, &hir, &borrows, &eff, BuildProfile::GameDev, &mut d);
    let img_dev = build_hot_module_image(&mir_dev);
    assert!(!img_dev.schema_bytes.is_empty());

    let mir_rel = lower_to_mir(&pkg, &res, &hir, &borrows, &eff, BuildProfile::ReleaseSafe, &mut d);
    let img_rel = build_hot_module_image(&mir_rel);
    assert_eq!(img_rel.schema_bytes.len(), 0);
    assert!(img_rel.fn_table.is_empty());

    let old_s = TypeSchemaDesc {
        name: "Enemy".into(), layout_hash: 1, size: 4, align: 4,
        fields: vec![TypeSchemaField { name: "health".into(), formerly: None, ty: mir_dev.types.f32_id(), offset: 0, size: 4, default_bytes: 100.0f32.to_le_bytes().to_vec() }],
    };
    let new_s = TypeSchemaDesc {
        name: "Enemy".into(), layout_hash: 2, size: 8, align: 4,
        fields: vec![
            TypeSchemaField { name: "hp".into(), formerly: Some("health".into()), ty: mir_dev.types.f32_id(), offset: 0, size: 4, default_bytes: 100.0f32.to_le_bytes().to_vec() },
            TypeSchemaField { name: "armor".into(), formerly: None, ty: mir_dev.types.f32_id(), offset: 4, size: 4, default_bytes: 25.0f32.to_le_bytes().to_vec() },
        ],
    };
    let (migrated, report) = migrate_hot_state(&old_s, &new_s, &42.5f32.to_le_bytes());
    assert!(!report.in_place);
    assert_eq!(f32::from_le_bytes(migrated[0..4].try_into().unwrap()), 42.5);
    assert_eq!(f32::from_le_bytes(migrated[4..8].try_into().unwrap()), 25.0);

    let err = invoke_fnhandle(&[("removed_cb".into(), None)], 0, 0).unwrap_err();
    assert_eq!(err, "FnHandle target removed in reload");
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cargo test -p lngn-back --test cranelift_hot`
Expected: FAIL with unresolved modules `cranelift` and `hot_reload`.

- [ ] **Step 3: Implement `cranelift.rs`, `hot_reload.rs`, and `runtime/c/lngn_hot.{h,c}`**

- Add `cranelift-codegen`, `cranelift-frontend`, `cranelift-module`, `cranelift-object`, `cranelift-jit`, `object`, and `target-lexicon` to `crates/lngn-back/Cargo.toml` (plus `[features] llvm = []` stub).
- `cranelift.rs`: Lower `CpuMIR` to Cranelift CLIF for `x86_64`, `aarch64`, and `riscv64` with `opt_level = "none"` (`Debug`) or `opt_level = "speed"` on deps + inlined math/SIMD/`soa` intrinsics with inspectable locals (`GameDev`). Disable implicit FMA contraction for `@fp(strict)` (`enable_fma = false` except explicit `FmaIeee` runtime/intrinsic call), link built-in `std.math` symbols, and implement `compile_cranelift_object` + `jit_exec_i64`.
- `hot_reload.rs` & `runtime/c/lngn_hot.{h,c}`: Serialize `TypeSchemaDesc` and `FnHandle` tables exclusively in `Debug`/`GameDev` (0 bytes in `ReleaseSafe`/`ReleaseFast`). Implement `migrate_hot_state`: identical `layout_hash` -> `in_place = true` (`0 ms`); changed schema -> copy matching fields by `name` or `@formerly("old")`, initialize added fields from `default_bytes`, reset incompatible-type fields with console warning. Implement `invoke_fnhandle` returning `"FnHandle target removed in reload"` when the slot is tombstoned.

- [ ] **Step 4: Run test to verify it passes**

Run: `cargo test -p lngn-back --test cranelift_hot`
Expected: PASS (`2 passed; 0 failed`).

- [ ] **Step 5: Commit**

```bash
git add runtime/c/lngn_hot.h runtime/c/lngn_hot.c crates/lngn-back/Cargo.toml crates/lngn-back/src/lib.rs crates/lngn-back/src/cranelift.rs crates/lngn-back/src/hot_reload.rs crates/lngn-back/tests/cranelift_hot.rs
git commit -m "feat(back): implement Cranelift dev/gamedev backend and hot module @hot_state migration harness"
```

---

### Task 12: WGSL -> Naga GPU Backend (`SPIR-V`/`MSL`/`HLSL`/`GLSL`/`WGSL`) & `--cpu-gpu-emulate` CPU Verification Runner

**Files:**
- Create: `crates/lngn-back/src/wgsl.rs`, `crates/lngn-back/src/naga_pipe.rs`, `crates/lngn-back/src/gpu_emulate.rs`
- Modify: `crates/lngn-back/Cargo.toml`, `crates/lngn-back/src/lib.rs`
- Test: `crates/lngn-back/tests/wgsl_naga.rs`

**Interfaces:**
- Consumes (`Tasks 1, 9, 11`): `MirModule`, `MirFuncId`, `GpuMirFunc`, `MirOp`, `PipelineManifest`, `JsonWriter`, `jit_exec_i64`.
- Produces (`lngn-back::wgsl`, `naga_pipe`, `gpu_emulate`):
  - `#[derive(Copy, Clone, Debug, PartialEq, Eq)] pub enum GpuTarget { Spirv, Msl, Hlsl, Glsl, Wgsl }`
  - `pub struct GpuCompiledShader { pub wgsl: String, pub target: GpuTarget, pub bytes: Vec<u8>, pub pso_manifest_json: String }`
  - `pub fn emit_wgsl(mir: &MirModule, func: MirFuncId, debug_traps: bool) -> Result<String, String>`
  - `pub fn compile_gpu_shader(mir: &MirModule, func: MirFuncId, target: GpuTarget, debug_traps: bool) -> Result<GpuCompiledShader, String>`
  - `pub fn emit_pso_manifests_json(mir: &MirModule) -> String`
  - `pub fn lower_gpu_to_cpu_emulate(mir: &MirModule, func: MirFuncId) -> Result<MirModule, String>`
  - `pub struct EmulatedGpuResult { pub trapped: Option<String>, pub traces: Vec<String>, pub storage_buffers: Vec<Vec<u8>> }`
  - `pub fn run_cpu_gpu_emulate(mir: &MirModule, func: MirFuncId, dispatch_xyz: [u32; 3], storage_buffers: Vec<Vec<u8>>) -> EmulatedGpuResult`
  - `pub fn reflect_spirv_to_lngn(spv_bytes: &[u8], module_name: &str) -> Result<String, String>`

- [ ] **Step 1: Write failing tests in `crates/lngn-back/tests/wgsl_naga.rs` (includes Review Focus #5)**

```rust
use lngn_back::gpu_emulate::run_cpu_gpu_emulate;
use lngn_back::naga_pipe::{compile_gpu_shader, emit_pso_manifests_json, reflect_spirv_to_lngn, GpuTarget};
use lngn_front::diag::DiagBag;
use lngn_front::effects::check_effects_and_contracts;
use lngn_front::lower_mir::lower_to_mir;
use lngn_front::mir::BuildProfile;
use lngn_front::module_loader::load_single_source;
use lngn_front::resolve::resolve_package;
use lngn_front::typeck::{typecheck_package, TypeckConfig};

#[test]
fn test_wgsl_naga_safe_lowering_vs_cpu_emulate_traps() {
    // Review Focus #5: WGSL guards div with select(1, b, b != 0) & clamps OOB; Naga emits SPIR-V/MSL/HLSL/GLSL/WGSL;
    // --cpu-gpu-emulate traps deterministically on div-by-0 and captures debug_trace!
    let src = r#"
module gpu.rf5
@bind_group(set: 0)
pub struct BufBind { @binding(0) @storage(read_write) pub vals: GpuSlice[u32] }

@gpu(compute, workgroup: [4, 1, 1])
pub fn div_kernel(@builtin(global_id) id: uvec3, b: BufBind) / gpu {
    guard id.x < b.vals.len() else { return }
    let denom = b.vals[id.x]
    debug_trace!("lane", id.x)
    b.vals[id.x] = 100u32 / denom
}
pipeline DivPipe { compute: div_kernel, bind_groups: [BufBind] }
"#;
    let mut d = DiagBag::new();
    let pkg = load_single_source("rf5.lngn", src, &mut d);
    let res = resolve_package(&pkg, &mut d);
    let hir = typecheck_package(&pkg, &res, TypeckConfig::default(), &mut d);
    let borrows = lngn_front::borrow::check_borrows_and_memory(&pkg, &res, &hir, &mut d);
    let eff = check_effects_and_contracts(&pkg, &res, &hir, &mut d);
    let mir = lower_to_mir(&pkg, &res, &hir, &borrows, &eff, BuildProfile::Debug, &mut d);
    let gpu_id = mir.gpu_funcs.iter().next().unwrap().0;

    for target in [GpuTarget::Spirv, GpuTarget::Msl, GpuTarget::Hlsl, GpuTarget::Glsl, GpuTarget::Wgsl] {
        let out = compile_gpu_shader(&mir, gpu_id, target, false).unwrap();
        assert!(out.wgsl.contains("select(1u,"));
        assert!(!out.bytes.is_empty());
        if target == GpuTarget::Spirv {
            // Verify round-trip SPIR-V reflection for `lngn shader-import`:
            let reflected = reflect_spirv_to_lngn(&out.bytes, "imported.div").unwrap();
            assert!(reflected.contains("@bind_group(set: 0)"));
        }
    }
    assert!(emit_pso_manifests_json(&mir).contains("\"DivPipe\""));

    // Emulation on valid data [2u32, 4u32] -> [50u32, 25u32] + debug_trace!:
    let mut ok_buf = Vec::new();
    ok_buf.extend_from_slice(&2u32.to_le_bytes());
    ok_buf.extend_from_slice(&4u32.to_le_bytes());
    let ok_res = run_cpu_gpu_emulate(&mir, gpu_id, [1, 1, 1], vec![ok_buf]);
    assert!(ok_res.trapped.is_none());
    assert_eq!(u32::from_le_bytes(ok_res.storage_buffers[0][0..4].try_into().unwrap()), 50);
    assert_eq!(ok_res.traces.len(), 2);

    // Emulation on div-by-0 data [0u32] MUST trap deterministically on CPU:
    let bad_res = run_cpu_gpu_emulate(&mir, gpu_id, [1, 1, 1], vec![0u32.to_le_bytes().to_vec()]);
    assert!(bad_res.trapped.as_deref().unwrap_or("").contains("division by zero"));
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cargo test -p lngn-back --test wgsl_naga`
Expected: FAIL with unresolved modules `wgsl`, `naga_pipe`, `gpu_emulate`.

- [ ] **Step 3: Implement `wgsl.rs`, `naga_pipe.rs`, and `gpu_emulate.rs`**

- Add `naga = { version = "24", default-features = false, features = ["wgsl-in", "spv-in", "spv-out", "msl-out", "hlsl-out", "glsl-out", "wgsl-out"] }` to `crates/lngn-back/Cargo.toml`.
- `wgsl.rs`: Emit clean validated WGSL from `GpuMIR` (`@group(S) @binding(B)`, `var<workgroup>`, `@compute @workgroup_size(X, Y, Z)` / `@vertex` / `@fragment`, `arrayLength(&buf)` for `GpuSlice.len()`). Lower `BoundsCheck` to WGSL safe index clamping, `IDivTrap`/`UDivTrap` to `select(1, b, b != 0)` total guarded division, integer wrap ops to defined two's-complement wrap, and when `debug_traps == true` record trap coordinates in an injected atomic debug buffer. Keep precise IEEE float semantics unless `@fp(fast)`.
- `naga_pipe.rs`: Parse WGSL via `naga::front::wgsl::parse_str`, validate with `naga::valid::Validator`, emit all 5 backends (`spv`, `msl`, `hlsl`, `glsl`, `wgsl`), emit deterministic JSON PSO manifests from `mir.pipelines`, and implement `reflect_spirv_to_lngn` using `naga::front::spv::parse_u8_slice` to output typed `@layout(gpu)` + `@bind_group` `.lngn` source.
- `gpu_emulate.rs`: Lower `GpuMIR` to `CpuMIR` (`lower_gpu_to_cpu_emulate`) and execute workgroups sequentially on CPU with exact trap checking (`division by zero`, `bounds check`, `integer overflow`, `assert`/`enforce`), lockstep `workgroup_barrier()` phase simulation, and `debug_trace!` capture.

- [ ] **Step 4: Run test to verify it passes**

Run: `cargo test -p lngn-back --test wgsl_naga`
Expected: PASS (`1 passed; 0 failed`).

- [ ] **Step 5: Commit**

```bash
git add crates/lngn-back/Cargo.toml crates/lngn-back/src/lib.rs crates/lngn-back/src/wgsl.rs crates/lngn-back/src/naga_pipe.rs crates/lngn-back/src/gpu_emulate.rs crates/lngn-back/tests/wgsl_naga.rs
git commit -m "feat(back): implement WGSL->Naga multi-API GPU backend, SPIR-V reflector, and CPU-GPU emulator"
```

---

### Task 13: Direct WebAssembly 2.0/3.0 Backend (`wasm-encoder` + `wasmparser`)

**Files:**
- Create: `crates/lngn-back/src/wasm.rs`
- Modify: `crates/lngn-back/Cargo.toml`, `crates/lngn-back/src/lib.rs`
- Test: `crates/lngn-back/tests/wasm_backend.rs`

**Interfaces:**
- Consumes (`Tasks 1, 9, 10`): `MirModule`, `CpuMirFunc`, `MirOp`, `BuildProfile`, `TargetSpec`, `TargetArch`.
- Produces (`lngn-back::wasm`):
  - `pub struct WasmArtifact { pub wasm_bytes: Vec<u8>, pub js_glue: String, pub uses_threads: bool }`
  - `pub fn emit_wasm(mir: &MirModule, target: &TargetSpec) -> Result<WasmArtifact, String>`
  - `pub fn validate_wasm(bytes: &[u8]) -> Result<(), String>`

- [ ] **Step 1: Write failing tests in `crates/lngn-back/tests/wasm_backend.rs`**

```rust
use lngn_back::wasm::{emit_wasm, validate_wasm};
use lngn_back::{TargetArch, TargetSpec};
use lngn_front::diag::DiagBag;
use lngn_front::effects::check_effects_and_contracts;
use lngn_front::lower_mir::lower_to_mir;
use lngn_front::mir::BuildProfile;
use lngn_front::module_loader::load_single_source;
use lngn_front::resolve::resolve_package;
use lngn_front::typeck::{typecheck_package, TypeckConfig};

#[test]
fn test_direct_wasm_validates_coop_coep_free_and_threads_flag() {
    let src = r#"
module web.demo
pub fn sat_cast(x: f32, a: i32, b: i32) / pure -> i32 {
    return x.to_i32_sat() +% (a << b)
}
"#;
    let mut d = DiagBag::new();
    let pkg = load_single_source("web.lngn", src, &mut d);
    let res = resolve_package(&pkg, &mut d);
    let hir = typecheck_package(&pkg, &res, TypeckConfig::default(), &mut d);
    let borrows = lngn_front::borrow::check_borrows_and_memory(&pkg, &res, &hir, &mut d);
    let eff = check_effects_and_contracts(&pkg, &res, &hir, &mut d);
    let mir = lower_to_mir(&pkg, &res, &hir, &borrows, &eff, BuildProfile::ReleaseSafe, &mut d);

    let default_target = TargetSpec {
        triple: "wasm32-webgpu".into(),
        arch: TargetArch::Wasm32,
        wasm_threads: false,
        profile_hooks: false,
        gpu_debug_traps: false,
    };
    let art = emit_wasm(&mir, &default_target).unwrap();
    validate_wasm(&art.wasm_bytes).expect("wasmparser must validate emitted module");
    assert!(!art.uses_threads);
    assert!(!art.js_glue.contains("SharedArrayBuffer"));
    assert!(art.js_glue.contains("requestAnimationFrame"));
    assert!(art.wasm_bytes.len() < 150 * 1024);

    let mut threaded = default_target;
    threaded.wasm_threads = true;
    let art_t = emit_wasm(&mir, &threaded).unwrap();
    validate_wasm(&art_t.wasm_bytes).unwrap();
    assert!(art_t.uses_threads);
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cargo test -p lngn-back --test wasm_backend`
Expected: FAIL with unresolved module `lngn_back::wasm`.

- [ ] **Step 3: Implement `crates/lngn-back/src/wasm.rs`**

- Add `wasm-encoder` and `wasmparser` to `crates/lngn-back/Cargo.toml`.
- Lower `CpuMIR` directly to WebAssembly 2.0/3.0 binary sections (`Type`, `Function`, `Memory`, `Export`, `Code`, `Data`) using `wasm-encoder`:
  - Map `F2ISat` directly to `i32.trunc_sat_f32_s` (`NaN -> 0`), `ShlMask`/`Shr*Mask` to WASM's native bitwidth-masked shifts, `IAddTrap`/`IDivTrap` to checked trap guards (`unreachable`), `simd[T, N]` to `v128` SIMD instructions, and `MathCore` to compiled CORE-MATH WASM helpers (never JS `Math.sin`).
  - Default (`wasm_threads == false`): emit unshared linear memory and sequential `par_for` loop lowering (100% COOP/COEP-free) plus minimal `requestAnimationFrame` `std.app.App` JS glue (`< 150 KB` gzipped target).
  - `--wasm-threads`: emit shared memory + WASM atomics (`i32.atomic.*`) and Worker-pool JS bootstrap.
  - Implement `validate_wasm` using `wasmparser::Validator::new_with_features` (SIMD + threads when enabled).

- [ ] **Step 4: Run test to verify it passes**

Run: `cargo test -p lngn-back --test wasm_backend`
Expected: PASS (`1 passed; 0 failed`).

- [ ] **Step 5: Commit**

```bash
git add crates/lngn-back/Cargo.toml crates/lngn-back/src/lib.rs crates/lngn-back/src/wasm.rs crates/lngn-back/tests/wasm_backend.rs
git commit -m "feat(back): implement Direct WASM 2.0/3.0 backend with COOP/COEP-free fallback and v128 SIMD"
```

---

### Task 14: Differential MIR Fuzzer (C11 vs. Cranelift vs. WASM + `@fp(strict)` Parity)

**Files:**
- Create: `crates/lngn-back/src/mir_fuzz.rs`
- Modify: `crates/lngn-back/src/lib.rs`
- Test: `crates/lngn-back/tests/diff_fuzzer.rs`

**Interfaces:**
- Consumes (`Tasks 1, 9, 10, 11, 13`): `MirModule`, `BuildProfile`, `verify_mir`, `sha256`, `emit_c11_bundle`, `jit_exec_i64`, `emit_wasm`, `validate_wasm`, `TargetSpec`, `CCompilerKind`.
- Produces (`lngn-back::mir_fuzz`):
  - `pub struct FuzzConfig { pub seed: u64, pub iterations: u32, pub profile: BuildProfile }`
  - `pub struct DifferentialMismatch { pub seed: u64, pub c11_hash: [u8; 32], pub cranelift_hash: [u8; 32], pub wasm_hash: [u8; 32] }`
  - `pub struct DifferentialReport { pub iterations: u32, pub mismatches: Vec<DifferentialMismatch> }`
  - `pub fn generate_random_cpu_mir(seed: u64, profile: BuildProfile) -> MirModule`
  - `pub fn run_differential_mir_fuzz(cfg: FuzzConfig) -> Result<DifferentialReport, String>`

- [ ] **Step 1: Write failing tests in `crates/lngn-back/tests/diff_fuzzer.rs`**

```rust
use lngn_back::mir_fuzz::{generate_random_cpu_mir, run_differential_mir_fuzz, FuzzConfig};
use lngn_front::diag::DiagBag;
use lngn_front::mir::BuildProfile;
use lngn_front::mir_verify::verify_mir;

#[test]
fn test_differential_mir_fuzzer_zero_mismatches_across_c11_cranelift_wasm() {
    let mut d = DiagBag::new();
    let sample = generate_random_cpu_mir(0xC0FFEE, BuildProfile::ReleaseSafe);
    assert!(verify_mir(&sample, &mut d), "generated MIR must be valid SSA");

    let report = run_differential_mir_fuzz(FuzzConfig {
        seed: 0xC0FFEE,
        iterations: 25,
        profile: BuildProfile::ReleaseSafe,
    }).expect("differential runner succeeds");
    assert_eq!(report.iterations, 25);
    assert!(report.mismatches.is_empty(), "backend parity mismatch: {:?}", report.mismatches);
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cargo test -p lngn-back --test diff_fuzzer`
Expected: FAIL with unresolved module `lngn_back::mir_fuzz`.

- [ ] **Step 3: Implement `crates/lngn-back/src/mir_fuzz.rs`**

- `generate_random_cpu_mir`: Seeded xoshiro256** generator emitting verified SSA `CpuMIR` modules exercising edge-case signed/unsigned wrap/saturating/trapping arithmetic, overshifts, div-by-0 & `INT_MIN / -1` guarded branches, `@fp(strict)` `a * b + c` (no FMA contraction), explicit `fma`, `min_num`/`max_num`, `f2i.sat` with `NaN`/`Inf`, canonical NaN bitcasts, `std.math` `sin`/`cos`/`exp`, structs, and bounded loops.
- `run_differential_mir_fuzz`: For each iteration seed, compile and execute the identical `MirModule` via: (1) Strict C11 (`emit_c11_bundle` + host `cc`/`clang` with `-ffp-contract=off -fno-strict-aliasing`), (2) Cranelift (`jit_exec_i64`), and (3) Direct WASM (`emit_wasm` + `validate_wasm` + `node`/`wasmtime` invocation). Hash the exact canonical result bytes with `sha256` and record any mismatch.

- [ ] **Step 4: Run test to verify it passes**

Run: `cargo test -p lngn-back --test diff_fuzzer`
Expected: PASS (`1 passed; 0 failed`, `0` mismatches across 25 random modules).

- [ ] **Step 5: Commit**

```bash
git add crates/lngn-back/src/mir_fuzz.rs crates/lngn-back/src/lib.rs crates/lngn-back/tests/diff_fuzzer.rs
git commit -m "feat(back): implement Differential MIR Fuzzer verifying bit-exact parity across C11, Cranelift, and WASM"
```

---

### Task 15: AI-Native Semantic Query Oracle (`lngn query`) & Incremental `< 100 ms` Check Session

**Files:**
- Create: `crates/lngn-front/src/query.rs`
- Modify: `crates/lngn-front/src/lib.rs`
- Test: `crates/lngn-front/tests/query_oracle.rs`

**Interfaces:**
- Consumes (`Tasks 1–9`): `SourceMap`, `sha256`, `JsonWriter`, `DiagBag`, `Diagnostic`, `load_package_dag`, `resolve_package`, `typecheck_package`, `TypeckConfig`, `check_borrows_and_memory`, `BorrowCheckResult`, `check_effects_and_contracts`, `EffectCheckResult`, `lower_to_mir`, `verify_mir`, `BuildProfile`, `MirModule`.
- Produces (`lngn-front::query`, `lngn-front::FrontendSession`):
  - `pub enum QueryKind { Api(String), Layout(String), Effects(String), Callers(String), Mutations { file: String, line: u32, col: u32 }, Deps, Hole { file: String, line: u32, col: u32 } }`
  - `pub struct CheckOutput { pub json: String, pub has_errors: bool, pub elapsed_ms: u64 }`
  - `pub struct FrontendSession` (`new(root_dir: &str) -> Self`, `check_incremental(&mut self, profile: BuildProfile, partial: bool) -> CheckOutput`, `query_json(&self, kind: &QueryKind) -> Result<String, String>`, `lower_checked_mir(&self, profile: BuildProfile, diags: &mut DiagBag) -> Result<MirModule, String>`, `source_map(&self) -> &SourceMap`, `diagnostics(&self) -> &[Diagnostic]`, `last_effects(&self) -> Option<&EffectCheckResult>`)

- [ ] **Step 1: Write failing tests in `crates/lngn-front/tests/query_oracle.rs`**

```rust
use lngn_front::mir::BuildProfile;
use lngn_front::query::QueryKind;
use lngn_front::FrontendSession;

#[test]
fn test_all_7_query_schemas_and_incremental_check_under_100ms() {
    let tmp = std::env::temp_dir().join("lngn_query_oracle_test");
    let _ = std::fs::remove_dir_all(&tmp);
    std::fs::create_dir_all(tmp.join("src")).unwrap();
    std::fs::write(tmp.join("lngn.toml"), "name = \"demo\"\nversion = \"0.1.0\"\n").unwrap();
    std::fs::write(tmp.join("src/sim.lngn"), r#"
@deterministic
module demo.sim
@layout(gpu)
pub struct PointLight { pub pos_radius: vec4, pub color_intensity: vec4 }
pub fn helper(x: i32) / pure -> i32 { return x }
pub fn step(mut n: i32, mut scratch: Arena) / pure -> i32
    requires @human_spec: n >= 0
{
    n += helper(1)
    let h: i32 = _?
    return n + h
}
"#.trim_start()).unwrap();

    let mut sess = FrontendSession::new(tmp.to_str().unwrap());
    let first = sess.check_incremental(BuildProfile::Debug, false);
    assert!(first.has_errors); // E0710 from `_?`

    let api = sess.query_json(&QueryKind::Api("demo.sim".into())).unwrap();
    assert!(api.contains("\"schema_version\":\"1.0\"") && api.contains("\"attributes\":[\"deterministic\"]"));
    let lay = sess.query_json(&QueryKind::Layout("demo.sim.PointLight".into())).unwrap();
    assert!(lay.contains("\"layout_mode\":\"gpu\"") && lay.contains("\"size_bytes\":32") && lay.contains("\"padding_bytes\":0"));
    let eff = sess.query_json(&QueryKind::Effects("demo.sim.step".into())).unwrap();
    assert!(eff.contains("\"declared_mask\":\"0b0000\"") && eff.contains("\"is_deterministic\":true"));
    let cal = sess.query_json(&QueryKind::Callers("demo.sim.helper".into())).unwrap();
    assert!(cal.contains("\"call_kind\":\"direct\"") && cal.contains("demo.sim.step"));
    let muts = sess.query_json(&QueryKind::Mutations { file: "src/sim.lngn".into(), line: 6, col: 17 }).unwrap();
    assert!(muts.contains("\"kind\":\"assign\""));
    let deps = sess.query_json(&QueryKind::Deps).unwrap();
    assert!(deps.contains("\"packages\"") && deps.contains("\"demo.sim\""));
    let hole = sess.query_json(&QueryKind::Hole { file: "src/sim.lngn".into(), line: 10, col: 18 }).unwrap();
    assert!(hole.contains("\"expected_type\":\"i32\"") && hole.contains("\"active_arenas\":[\"scratch\"]") && hole.contains("\"in_scope_matches\""));

    // Single-file incremental edit must complete in < 100 ms (G6):
    let second = sess.check_incremental(BuildProfile::Debug, false);
    assert!(second.elapsed_ms < 100, "incremental check took {} ms", second.elapsed_ms);
    let _ = std::fs::remove_dir_all(&tmp);
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cargo test -p lngn-front --test query_oracle`
Expected: FAIL with unresolved `lngn_front::query` and `FrontendSession`.

- [ ] **Step 3: Implement `crates/lngn-front/src/query.rs` and `FrontendSession` in `crates/lngn-front/src/lib.rs`**

- `FrontendSession`: Cache per-file SHA-256 content hashes and parsed `LexOutput`/`ModuleFile` entries in memory so unchanged modules skip lex/parse on incremental re-check (`check_incremental`), returning `CheckOutput` with exact wall-clock `elapsed_ms`.
- `query.rs`: Emit exact Section 6.5 JSON schemas via `JsonWriter` (every response includes `"schema_version":"1.0"` and `"elapsed_ms"`):
  - `Api`: module attributes, types (`name`, `kind`, `layout`, `size_bytes`, `align_bytes`), functions (`name`, `signature`, `effects`, `requires`, `ensures`).
  - `Layout`: `type`, `layout_mode`, `size_bytes`, `align_bytes`, `padding_bytes`, `gpu_std430_compatible`, `snapshot_compatible`, `fields`, `warnings`.
  - `Effects`: `symbol`, `declared_mask` (`"0bXXXX"`), `declared_effects`, `is_deterministic`, `edges`.
  - `Callers`: `symbol`, `callers` (`symbol`, `file`, `line`, `col`, `call_kind`).
  - `Mutations`: `binding`, `sites` (`file`, `line`, `col`, `kind`).
  - `Deps`: `packages` (`name`, `version`, `modules`, `exports`).
  - `Hole`: `span`, `expected_type`, `allowed_effects`, `active_arenas`, and `in_scope_matches` (filtering in-scope locals/constructors/functions whose return type matches `expected_ty` and whose effect mask is a subset of `allowed_effects`).

- [ ] **Step 4: Run test to verify it passes**

Run: `cargo test -p lngn-front --test query_oracle`
Expected: PASS (`1 passed; 0 failed`).

- [ ] **Step 5: Commit**

```bash
git add crates/lngn-front/src/query.rs crates/lngn-front/src/lib.rs crates/lngn-front/tests/query_oracle.rs
git commit -m "feat(front): implement all 7 Section 6.5 JSON query oracles and incremental FrontendSession"
```

---

### Task 16: Full Hand-Written CLI Driver, Test/Fuzz Runner, Mutation Auditor (`--mutate` / `--spec-only`) & C/C++/SPIR-V Interop Tools

**Files:**
- Create: `crates/lngn-cli/src/args.rs`, `crates/lngn-cli/src/driver.rs`, `crates/lngn-cli/src/test_runner.rs`, `crates/lngn-cli/src/audit.rs`, `crates/lngn-cli/src/interop.rs`
- Modify: `crates/lngn-cli/Cargo.toml`, `crates/lngn-cli/src/lib.rs`, `crates/lngn-cli/src/main.rs`
- Test: `crates/lngn-cli/tests/cli_tooling.rs`

**Interfaces:**
- Consumes (`Tasks 1–15`): `FrontendSession`, `QueryKind`, `apply_machine_applicable_fixes`, `BuildProfile`, `EffectCheckResult`, `format_source`, `emit_c11_bundle`, `CCompilerKind`, `TargetSpec`, `TargetArch`, `compile_cranelift_object`, `jit_exec_i64`, `build_hot_module_image`, `migrate_hot_state`, `compile_gpu_shader`, `GpuTarget`, `emit_pso_manifests_json`, `run_cpu_gpu_emulate`, `reflect_spirv_to_lngn`, `emit_wasm`, `validate_wasm`, `run_differential_mir_fuzz`, `FuzzConfig`.
- Produces (`lngn-cli`):
  - `pub enum CliCommand { Check { .. }, Build { .. }, Run { .. }, Test { .. }, Fuzz { .. }, Fmt { .. }, Query { .. }, Audit { .. }, DiffSpecOnly { .. }, Bindgen { .. }, CxxBridge { .. }, ShaderImport { .. } }`
  - `pub fn parse_cli_args(args: &[String]) -> Result<CliCommand, String>`
  - `pub fn run_cli(cmd: CliCommand) -> i32`
  - `pub fn run_tests(root: &str, fuzz: bool, seed: u64, cpu_gpu_emulate: bool, json: bool) -> i32`
  - `pub fn run_audit(root: &str, mutate_fn: Option<&str>, check_traces: bool, json: bool) -> i32`
  - `pub fn run_diff_spec_only(old_src: &str, new_src: &str) -> String`
  - `pub fn generate_c_bindgen(header_src: &str, module_name: &str) -> Result<String, String>`
  - `pub fn generate_cxx_bridge(manifest_src: &str) -> Result<(String, String), String>`

- [ ] **Step 1: Write failing tests in `crates/lngn-cli/tests/cli_tooling.rs`**

```rust
use lngn_cli::args::{parse_cli_args, CliCommand};
use lngn_cli::audit::run_diff_spec_only;
use lngn_cli::interop::{generate_c_bindgen, generate_cxx_bridge};

#[test]
fn test_handwritten_cli_parses_all_12_commands() {
    for argv in [
        vec!["lngn", "check", "--json", "--partial", "--fix-safe"],
        vec!["lngn", "build", "--profile=release_safe", "--emit-bundle=out", "--wasm-threads"],
        vec!["lngn", "run", "--hot"],
        vec!["lngn", "test", "--fuzz", "--seed=42", "--cpu-gpu-emulate", "--json"],
        vec!["lngn", "fuzz", "comm", "--iters=50", "--minimize", "--json"],
        vec!["lngn", "fmt", "--check"],
        vec!["lngn", "query", "hole", "src/a.lngn:10:5", "--json"],
        vec!["lngn", "audit", "--mutate", "step", "--check-traces", "--json"],
        vec!["lngn", "diff", "--spec-only", "HEAD~1..HEAD"],
        vec!["lngn", "bindgen", "sdl.h"],
        vec!["lngn", "cxx-bridge", "jolt.lngn.bridge"],
        vec!["lngn", "shader-import", "pbr.spv"],
    ] {
        let s: Vec<String> = argv.into_iter().map(String::from).collect();
        assert!(parse_cli_args(&s).is_ok(), "failed to parse {:?}", s);
    }
    assert!(matches!(parse_cli_args(&["lngn".into(), "unknown".into()]), Err(_)));
}

#[test]
fn test_spec_only_diff_bindgen_and_cxx_bridge() {
    let old = "module m\npub fn f(x: i32) / pure -> i32\n    requires x >= 0\n{ return x + 1 }\n";
    let new = "module m\npub fn f(x: i32) / pure -> i32\n    requires x >= 0\n{ return x + 2 }\n";
    assert!(run_diff_spec_only(old, new).is_empty()); // body-only diff hidden!

    let lngn_hdr = generate_c_bindgen("typedef struct Vec2 { float x; float y; } Vec2;\nint add(int a, int b);\n", "c.math").unwrap();
    assert!(lngn_hdr.contains("@layout(c)") && lngn_hdr.contains("extern \"C\""));

    let (cpp, lngn_wrap) = generate_cxx_bridge("module = \"jolt\"\nheader = \"Jolt/Jolt.h\"\nstruct Body { size = 64, align = 16, field pos: vec3 = 0 }\n").unwrap();
    assert!(cpp.contains("static_assert(sizeof(") && cpp.contains("offsetof("));
    assert!(lngn_wrap.contains("extern \"C\""));
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cargo test -p lngn-cli --test cli_tooling`
Expected: FAIL with unresolved modules `args`, `audit`, `interop`.

- [ ] **Step 3: Implement `args.rs`, `driver.rs`, `test_runner.rs`, `audit.rs`, `interop.rs`, and `main.rs`**

- `args.rs`: Hand-written zero-proc-macro argument parser covering all 12 Section 6.3 subcommands and every flag (`--json`, `--partial`, `--fix-safe`, `--profile=debug|gamedev|release_safe|release_fast`, `--target`, `--emit-bundle`, `--wasm-threads`, `--profile-hooks`, `--gpu-debug-traps`, `--debug-info=full|line-tables|none`, `--hot`, `--fuzz`, `--seed`, `--cpu-gpu-emulate`, `--iters`, `--minimize`, `--check`, `--mutate`, `--check-traces`, `--spec-only`). Default `build --release` selects `BuildProfile::ReleaseSafe`; default `run` selects `BuildProfile::GameDev`.
- `driver.rs`: Wire `check`, `build` (dispatching C11/Cranelift/WGSL-Naga/WASM per target/profile/flags), `run` (`--hot` file-polling rebuild & `migrate_hot_state` loop), `fmt`, and `query`.
- `test_runner.rs`: Execute inline `test` blocks, `--cpu-gpu-emulate` GPU kernels, and `--fuzz` / `lngn fuzz` boundary+random generators (`0`, `-1`, `MIN`, `MAX`, `NaN`, `Inf`, empty slices) with delta-shrinking `--minimize` counterexamples; emit `.lngn-repro` bundle (snapshot bytes + seed/input + trace) on any `@deterministic` trap.
- `audit.rs`: `--mutate [<fn>]` mutates AST binary operators/bounds (`+`<->`-`, `<`<->`<=`, `==`<->`!=`), re-runs tests, and reports mutant survival score in JSON; `--check-traces` fails with exit `1` if `debug_trace_spans` is non-empty; `run_diff_spec_only` extracts canonical signatures, effects, `@layout`, and `requires`/`ensures`/`invariant` clauses and diffs only those lines.
- `interop.rs`: `bindgen` parses C99/C11 struct/typedef/prototype declarations into `@layout(c)` + `extern "C"` `.lngn`; `cxx-bridge` parses `.lngn.bridge` manifests into `extern "C"` `.cpp` shims with `static_assert(sizeof(...))`/`offsetof(...)` ABI guards plus safe RAII `.lngn` wrappers; `shader-import` delegates to `lngn_back::naga_pipe::reflect_spirv_to_lngn`.

- [ ] **Step 4: Run test to verify it passes**

Run: `cargo test -p lngn-cli --test cli_tooling`
Expected: PASS (`2 passed; 0 failed`).

- [ ] **Step 5: Commit**

```bash
git add crates/lngn-cli/Cargo.toml crates/lngn-cli/src/ crates/lngn-cli/tests/cli_tooling.rs
git commit -m "feat(cli): implement all 12 CLI subcommands, test/fuzz runner, mutation auditor, and C/C++/SPIR-V interop"
```

---

### Task 17: End-to-End Stage-0 Gate — `rosetta.lngn`, Playable Headless Physics/Compute Demo Across All 4 Backends & Quantitative Budget Verification

**Files:**
- Create: `examples/physics_compute_demo/lngn.toml`, `examples/physics_compute_demo/src/main.lngn`
- Create: `crates/lngn-cli/tests/stage0_gate.rs`

**Interfaces:**
- Consumes (`Tasks 1–16`): Complete `lngn-front`, `lngn-back`, `lngn-cli` crates (`DiagBag`, `load_single_source`, `resolve_package`, `typecheck_package`, `check_borrows_and_memory`, `check_effects_and_contracts`, `lower_to_mir`, `verify_mir`, `BuildProfile`, `FrontendSession`, `emit_c11_bundle`, `CCompilerKind`, `TargetArch`, `TargetSpec`, `jit_exec_i64`, `build_hot_module_image`, `migrate_hot_state`, `compile_gpu_shader`, `GpuTarget`, `run_cpu_gpu_emulate`, `emit_wasm`, `validate_wasm`, `run_differential_mir_fuzz`), `docs/specs/LNGN_SPEC.md`, `docs/specs/STDLIB_INDEX.md`, `docs/specs/rosetta.lngn`, `runtime/c/*`.
- Produces: Executable Stage-0 acceptance test suite proving every measurable Stage-0 exit gate (G1–G10, `< 25 KLOC`, 4-backend bit-exact parity, zero warnings under `-D clippy::wildcard_enum_match_arm`).

- [ ] **Step 1: Write failing end-to-end gate tests in `crates/lngn-cli/tests/stage0_gate.rs`**

```rust
use lngn_back::bundle::emit_c11_bundle;
use lngn_back::cranelift::jit_exec_i64;
use lngn_back::gpu_emulate::run_cpu_gpu_emulate;
use lngn_back::hot_reload::build_hot_module_image;
use lngn_back::naga_pipe::{compile_gpu_shader, GpuTarget};
use lngn_back::wasm::{emit_wasm, validate_wasm};
use lngn_back::{CCompilerKind, TargetArch, TargetSpec};
use lngn_front::diag::DiagBag;
use lngn_front::mir::BuildProfile;
use lngn_front::FrontendSession;

#[test]
fn test_stage0_gate_rosetta_and_cold_start_token_budget() {
    // G1 & Cold-Start Pack budgets: LNGN_SPEC <= 3,800 tok (<= 13,300 chars),
    // STDLIB_INDEX <= 1,500 tok (<= 5,250 chars), rosetta.lngn <= 2,000 tok (<= 7,000 chars), combined <= 7,300 tok
    let spec = std::fs::read_to_string("../../docs/specs/LNGN_SPEC.md").unwrap();
    let stdlib = std::fs::read_to_string("../../docs/specs/STDLIB_INDEX.md").unwrap();
    let rosetta = std::fs::read_to_string("../../docs/specs/rosetta.lngn").unwrap();
    let (c_spec, c_std, c_ros) = (spec.chars().count(), stdlib.chars().count(), rosetta.chars().count());
    assert!(c_spec <= 13_300 && (c_spec as f64 / 3.5) <= 3800.0, "LNGN_SPEC.md exceeded G1 budget: {c_spec}");
    assert!(c_std <= 5_250 && (c_std as f64 / 3.5) <= 1500.0, "STDLIB_INDEX.md exceeded budget: {c_std}");
    assert!(c_ros <= 7_000 && (c_ros as f64 / 3.5) <= 2000.0, "rosetta.lngn exceeded budget: {c_ros}");
    assert!(((c_spec + c_std + c_ros) as f64 / 3.5) <= 7300.0, "combined Cold-Start Pack exceeded 7,300 tokens");

    // Rosetta Stone compiles cleanly through full Stage-0 frontend + MIR verifier:
    let mut d = DiagBag::new();
    let pkg = lngn_front::module_loader::load_single_source("docs/specs/rosetta.lngn", &rosetta, &mut d);
    let res = lngn_front::resolve::resolve_package(&pkg, &mut d);
    let hir = lngn_front::typeck::typecheck_package(&pkg, &res, Default::default(), &mut d);
    let borrows = lngn_front::borrow::check_borrows_and_memory(&pkg, &res, &hir, &mut d);
    let eff = lngn_front::effects::check_effects_and_contracts(&pkg, &res, &hir, &mut d);
    let mir = lngn_front::lower_mir::lower_to_mir(&pkg, &res, &hir, &borrows, &eff, BuildProfile::ReleaseSafe, &mut d);
    assert!(!d.has_errors() && lngn_front::mir_verify::verify_mir(&mir, &mut d), "{:?}", d.diagnostics());
}

#[test]
fn test_stage0_gate_physics_compute_demo_all_4_backends_and_budgets() {
    let mut sess = FrontendSession::new("../../examples/physics_compute_demo");
    let first = sess.check_incremental(BuildProfile::ReleaseSafe, false);
    assert!(!first.has_errors, "{}", first.json);
    let inc = sess.check_incremental(BuildProfile::ReleaseSafe, false);
    assert!(inc.elapsed_ms < 100, "G6 incremental check exceeded 100ms: {} ms", inc.elapsed_ms);

    let mut d = DiagBag::new();
    let mir = sess.lower_checked_mir(BuildProfile::ReleaseSafe, &mut d).unwrap();
    assert_eq!(build_hot_module_image(&mir).schema_bytes.len(), 0); // G7/G8: 0B hot metadata in release_safe

    // 1. Strict C11 --emit-bundle (deterministic SHA-256 across 2 runs — G10):
    let b1 = std::env::temp_dir().join("lngn_gate_b1");
    let b2 = std::env::temp_dir().join("lngn_gate_b2");
    let _ = std::fs::remove_dir_all(&b1);
    let _ = std::fs::remove_dir_all(&b2);
    let m1 = emit_c11_bundle(&mir, sess.source_map(), &TargetSpec::host_default(), b1.to_str().unwrap(), CCompilerKind::Clang).unwrap();
    let m2 = emit_c11_bundle(&mir, sess.source_map(), &TargetSpec::host_default(), b2.to_str().unwrap(), CCompilerKind::Clang).unwrap();
    assert_eq!(m1.sha256_manifest, m2.sha256_manifest); // G10 reproducible build
    let c11_hash = compile_and_run_c11_bundle(&b1, "demo__sim__run_100_ticks_checksum");
    let _ = std::fs::remove_dir_all(&b1);
    let _ = std::fs::remove_dir_all(&b2);

    // 2. Cranelift JIT execution produces bit-identical simulation checksum (G5):
    let cl_hash = jit_exec_i64(&mir, "demo__sim__run_100_ticks_checksum", &[]).unwrap();
    assert_eq!(c11_hash, cl_hash);

    // 3. WGSL -> Naga compiles compute shader to all 5 GPU targets & CPU-GPU emulate passes:
    let gpu_id = mir.gpu_funcs.iter().next().unwrap().0;
    for t in [GpuTarget::Spirv, GpuTarget::Msl, GpuTarget::Hlsl, GpuTarget::Glsl, GpuTarget::Wgsl] {
        assert!(!compile_gpu_shader(&mir, gpu_id, t, false).unwrap().bytes.is_empty());
    }
    let emu = run_cpu_gpu_emulate(&mir, gpu_id, [1, 1, 1], vec![vec![0u8; 64]]);
    assert!(emu.trapped.is_none());

    // 4. Direct WASM validates, matches C11/Cranelift checksum (G5), & stays < 150 KB (G8):
    let wasm = emit_wasm(&mir, &TargetSpec {
        triple: "wasm32-webgpu".into(), arch: TargetArch::Wasm32,
        wasm_threads: false, profile_hooks: false, gpu_debug_traps: false,
    }).unwrap();
    validate_wasm(&wasm.wasm_bytes).unwrap();
    assert!(wasm.wasm_bytes.len() < 150 * 1024);
    assert_eq!(run_wasm_i64(&wasm.wasm_bytes, "demo__sim__run_100_ticks_checksum"), cl_hash);
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cargo test -p lngn-cli --test stage0_gate`
Expected: FAIL with unresolved helper functions `compile_and_run_c11_bundle` / `run_wasm_i64` (and missing `examples/physics_compute_demo`).

- [ ] **Step 3: Create `examples/physics_compute_demo/lngn.toml` & `src/main.lngn` and wire release runtime size, hot-reload & KLOC verification**

- Author `examples/physics_compute_demo/src/main.lngn` implementing a complete headless rigid-body physics + GPU light-culling compute demo (`hot module demo.sim` with `@hot_state`, `@snapshot` using `FixedPool` + `SnapshotSlab`, `soa FixedPool`, `arena` scratch, `par_for`, `requires`/`ensures`/`invariant`, `@deterministic` applied on the physics `fn`s — NOT the module header, since the same file also declares the `@gpu(compute)` `/ gpu` kernel and `pipeline` — and `run_100_ticks_checksum() -> i64`).
- Add test helpers `compile_and_run_c11_bundle` (invoking `compile_commands.json` C11 build) and `run_wasm_i64` (invoking `node`/`wasmtime`) plus budget checks in `stage0_gate.rs`: compile `runtime/c/lngn_rt.c` + `lngn_math.c` with `cc -Os -ffp-contract=off -c` and assert stripped `.o` size `< 32 KB` (G8), time Cranelift `GameDev` rebuild + `migrate_hot_state` `< 250 ms` (G7), time `@snapshot` flat `memcpy` `< 0.1 ms` (G9), and assert `crates/` total non-blank non-comment Rust LOC `< 25,000` (Section 6.1 Rule 3).

- [ ] **Step 4: Run full workspace test, Clippy exhaustive-match gate, and Stage-0 acceptance gate**

Run:
```bash
cargo test --workspace
cargo clippy --workspace --all-targets -- -D clippy::wildcard_enum_match_arm -D warnings
cargo test -p lngn-cli --test stage0_gate -- --nocapture
```
Expected: PASS — all workspace tests pass, `0` Clippy warnings/wildcard arms, `rosetta.lngn` compiles cleanly, `physics_compute_demo` passes across C11/Cranelift/WGSL-Naga/WASM with bit-exact parity, incremental check `< 100 ms`, hot-reload `< 250 ms`, stripped runtime `< 32 KB`, `LNGN_SPEC.md <= 3,800` tokens, and Stage-0 compiler `< 25 KLOC`.

- [ ] **Step 5: Commit**

```bash
git add examples/physics_compute_demo/ crates/lngn-cli/tests/stage0_gate.rs
git commit -m "test(gate): add Stage-0 end-to-end validation gate for rosetta.lngn and 4-backend physics/compute demo"
```
