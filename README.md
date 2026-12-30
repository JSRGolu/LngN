# LngN

**LngN** (`*.lngn`) is an Ahead-of-Time (AOT) compiled systems and game-development programming language curated from first principles for **Gemini + Human co-authoring**, **effortless multi-hardware compilation**, and **gaming industry excellence**.

> **Status:** Wave 1 research baselines, the locked Core v1 language specification, the 7,200-token Cold-Start Gemini prompt pack, the syntax showcase, the Stage-0 TDD compiler plan, and the master roadmap are complete and formally verified. Ready to begin Stage-0 (`lngnc0`) implementation.

---

## At-a-Glance Design Highlights

| Pillar | Core v1 Design |
| :--- | :--- |
| **Pure LL(1) Grammar (`0` Conflicts)** | Context-free grammar (**228 non-terminals**, **49 reserved keywords**, `0` LL(1) conflicts, `0` symbol-table feedback): `[T]` generics & `.[T]` instantiation, `.{...}` struct literals, `.` paths/variants, single `mut` keyword, `and`/`or`/`not`, mandatory `{...}` blocks, and one canonical formatter (`lngn fmt`). |
| **Zero-GC & Zero-`'a` Memory Safety** | Mutable Value Semantics + call-site-explicit `mut`/`move` second-class borrows (no lifetime annotations), explicit scoped `Arena`/`TempList`/`TempSlice`, native `soa` containers & 64-bit generational `Pool[T]`/`Handle[T]`, pointer-free `@snapshot` layouts (`< 0.1 ms` flat `memcpy`), and dev-only `hot module`/`@hot_state` hot-reload (`0 B` in release). |
| **4-Bit Capability Effects & Contracts** | Explicit `/ pure` (default, `0` heap allocations), `alloc`, `io`, `gpu`, `unsafe` bitmask (plus single-level `effect E` and dev-only `debug_trace!`), paired with strictly-pure executable contracts (`requires`/`ensures`/`invariant` — never UB hints) and inline `test`/`fuzz`. |
| **`@fp(strict)` Default & Zero Hardware UB** | Bit-identical cross-ISA math by default (strict IEEE-754, no auto-FMA, built-in CORE-MATH `std.math`) with lexical `@fp(fast)` opt-in for rendering/VFX/audio and transitive `@deterministic`. Zero hardware UB across all 4 build profiles (`debug`, `gamedev`, `release_safe`, `release_fast`). |
| **Unified CPU + GPU (`@gpu` via WGSL → Naga)** | Single-source `@layout(gpu)` structs, typed `@bind_group` descriptors, statically verified `@gpu` compute/vertex/fragment kernels, and static `pipeline` manifests compiling through **WGSL → Naga** to SPIR-V, MSL, HLSL, GLSL, and WGSL — plus CPU emulation tests (`--cpu-gpu-emulate`). |
| **DOD Rust Stage-0 Compiler & 4 Backends** | Lean 3-crate Data-Oriented Design Index-Arena Rust workspace (`lngn-front`, `lngn-back`, `lngn-cli`; flat `Vec<T>` pools + `u32` IDs, `0` `'a` lifetimes in AST/HIR/MIR, `0` proc-macros) lowering frozen dual-dialect SSA `CpuMIR`/`GpuMIR` to **Strict C11** (`--emit-bundle` for universal & NDA console SDKs), **Cranelift** (sub-second dev/`gamedev`/hot-reload), **WGSL → Naga**, and **Direct WASM** (`wasm-encoder`), continuously verified by a **Differential MIR Fuzzer** *(LLVM 22+ joins in Stage 1)*. |
| **AI-Native JSON Diagnostics & Queries** | Sub-100 ms `lngn check --json`, deterministic `--fix-safe` with top-30 `E09xx` negative-transfer rewrites, typed holes (`_?`), semantic queries (`lngn query api\|layout\|effects\|callers\|mutations\|deps\|hole --json`), and mutation auditing (`lngn audit --mutate`). |

---

## A Taste of LngN (Core v1)

One self-contained module showing `soa` data layout, unified `@gpu` compute + static `pipeline`, `@deterministic` simulation, scoped `arena` scratch allocation, explicit call-site `mut`, 4-bit effects (`/ gpu`, `/ pure`), and executable contracts:

```lngn
module game.sim

import std.math.{dot}

@copy
pub struct Body {
    @soa_split pub pos: vec3 = vec3.ZERO
    pub vel: vec3 = vec3.ZERO
    pub inv_mass: f32 = 1.0
}

@layout(gpu) @copy
pub struct Light { pub pos_rad: vec4, pub col_int: vec4 }

@bind_group(set: 0)
pub struct LightBind {
    @binding(0) @storage(read) pub lights: GpuSlice[Light]
}

@gpu(compute, workgroup: [64, 1, 1])
pub fn cull_lights(@builtin(global_id) gid: uvec3, b: LightBind) / gpu {
    @workgroup let mut tile: [f32; 64] = [0.0; 64]
    guard gid.x < b.lights.len() else { return }
    tile[gid.x & 63u32] = b.lights[gid.x].pos_rad.w
}

pipeline LightCullPipe { compute: cull_lights, bind_groups: [LightBind] }

@deterministic
pub fn step_world(mut bodies: soa Slice[Body], mut backing: ArenaBacking, dt: f32) / pure -> f32
    requires @human_spec: dt > 0.0 and dt <= 0.1
    ensures result >= 0.0
{
    par_for mut b in bodies {
        b.vel += vec3.{ x: 0.0, y: -9.81 * b.inv_mass, z: 0.0 } * dt
        b.pos += b.vel * dt
    }
    let mut energy = 0.0
    arena scratch(mut backing) {
        let mut speeds: TempList[f32] = scratch.list.[f32](bodies.len())
        for v in bodies.vel { let _ = speeds.try_push(dot(v, v)) }
        for_each(speeds.as_slice(), mut[energy] |s| { energy += s })
    }
    return energy
}
```

Explore 7 full game-engine scenarios with side-by-side comparisons and AI diagnostic traces in the [10-Minute Syntax Showcase](docs/specs/2026-12-30-lngn-syntax-showcase.md), or read the complete single-file idiom reference in [`rosetta.lngn`](docs/specs/rosetta.lngn).

---

## Documentation Map

### Specifications & Cold-Start Pack (`docs/specs/`)

| Document | Purpose |
| :--- | :--- |
| [`docs/specs/2026-12-30-lngn-language-design.md`](docs/specs/2026-12-30-lngn-language-design.md) | **Canonical Core v1 Language Design Specification** — full formal LL(1) EBNF grammar, zero-`'a` `RegionId`/memory model, 4-bit effects, zero-UB build profiles, `@gpu`/`GpuMIR` contract, compiler architecture, and AI JSON protocol. |
| [`docs/specs/LNGN_SPEC.md`](docs/specs/LNGN_SPEC.md) | **Cold-Start Reference Card** (`3,786` tokens / `13,252` chars) — complete Core v1 syntax, semantics, top-16 `E09xx` pitfalls, CLI, and end-to-end example in one compact prompt file. |
| [`docs/specs/STDLIB_INDEX.md`](docs/specs/STDLIB_INDEX.md) | **Core v1 Standard Library Index** (`1,487` tokens / `5,206` chars) — exact signatures across `std.prelude`, `std.math`, `std.alloc`, `std.collections`, `std.gpu`, `std.io`/`fs`/`net`/`app`, and `std.ffi`. |
| [`docs/specs/rosetta.lngn`](docs/specs/rosetta.lngn) | **Idiomatic Core v1 Rosetta Stone** (`1,926` tokens / `6,742` chars) — 206-line verified `.lngn` file exercising every Core v1 feature (layouts, `@hot_state`, `@snapshot`, contracts, `soa`, `par_for`, `arena`, `@gpu`, FFI, `test`, `fuzz`). |
| [`docs/specs/2026-12-30-lngn-syntax-showcase.md`](docs/specs/2026-12-30-lngn-syntax-showcase.md) | **10-Minute Syntax Showcase** — 7 end-to-end game-engine walkthroughs (physics, ECS/pools, rollback snapshots, GPU compute, hot-reload, C FFI, and AI `--fix-safe`/`_?`/mutation audit loops). |

### Compiler Plans & Execution Roadmap (`docs/plans/`)

| Document | Purpose |
| :--- | :--- |
| [`docs/plans/2026-12-30-stage0-compiler-plan.md`](docs/plans/2026-12-30-stage0-compiler-plan.md) | **Stage-0 TDD Compiler Implementation Plan (`lngnc0`)** — 17 sequenced tasks (85 checkbox steps) across `lngn-front`, `lngn-back`, and `lngn-cli`, covering all 67 spec error codes, 4 Stage-0 backends, and the Differential MIR Fuzzer. |
| [`docs/plans/2026-12-30-lngn-master-roadmap.md`](docs/plans/2026-12-30-lngn-master-roadmap.md) | **Master Roadmap & Execution Strategy** — Stage 0 through Stage 3 self-hosting (`lngnc1`) & production adoption, 16 quantitative exit gates (`G1`–`G11`), 6 pivot triggers, 20-task Cold-Start Benchmark Suite (`T01`–`T20`), risk register, and Human + Gemini playbook. |

### Wave 1 Research Baselines (`docs/research/`)

| Document | Purpose |
| :--- | :--- |
| [`docs/research/01-gaming-industry-gaps.md`](docs/research/01-gaming-industry-gaps.md) | **Gaming Industry Language Gap Analysis** — 10-language production audit covering GC pauses, DOD/`soa`, rollback snapshots, stateful hot-reload, shader boundaries, and C++ middleware interop. |
| [`docs/research/02-hardware-compilation-gaps.md`](docs/research/02-hardware-compilation-gaps.md) | **Multi-Hardware Compilation Gap Analysis** — cross-ISA divergence matrix (`x86_64`, `ARM64`, `RISC-V`, `WASM`), CPU/GPU backend evaluation, deterministic FP/CORE-MATH, and NDA console bundling. |
| [`docs/research/03-ai-human-coauthoring-gaps.md`](docs/research/03-ai-human-coauthoring-gaps.md) | **AI-Human Co-Authoring Gap Analysis** — empirical LLM error-mode synthesis, LL(1) grammar locality, 4-bit effect auditability, anti-overconfidence contracts/mutation testing, and 6-pillar Cold-Start Fluency. |
| [`docs/research/04-prior-art-and-benchmarks.md`](docs/research/04-prior-art-and-benchmarks.md) | **Prior Art, Memory Models & Bootstrapping Benchmarks** — 21-language survey, 4-model memory-safety trade-off matrix, and compiler host-language evaluation (DOD Rust vs. Go vs. Zig). |

---

## Getting Started

### 1. Load the Cold-Start Gemini Prompt Pack (7,200 Tokens Total)

LngN is engineered so a fresh Gemini session can write accurate, idiomatic Core v1 code on Day 1 without fine-tuning. Attach these three files (`25,200` chars ≈ **`7,200` tokens** at `chars / 3.5`) as system/context input:

1. [`docs/specs/LNGN_SPEC.md`](docs/specs/LNGN_SPEC.md) — `3,786` tokens (grammar, semantics, pitfalls, CLI)
2. [`docs/specs/STDLIB_INDEX.md`](docs/specs/STDLIB_INDEX.md) — `1,487` tokens (exact stdlib signatures)
3. [`docs/specs/rosetta.lngn`](docs/specs/rosetta.lngn) — `1,926` tokens (complete idiomatic reference file)

### 2. Kick Off Stage-0 Compiler Implementation (`lngnc0`)

Follow [`docs/plans/2026-12-30-stage0-compiler-plan.md`](docs/plans/2026-12-30-stage0-compiler-plan.md) task-by-task using TDD:

- **Prerequisites:** Rust 2024 toolchain (`rustc >= 1.85`), `lld`/`mold` linker, host C11 compiler (`clang`/`gcc`), and a WASM runtime (`wasmtime`/`node`) for differential tests.
- **Execution Order:** Start at **Task 1** (workspace scaffold for `lngn-front`, `lngn-back`, `lngn-cli` with `#![deny(clippy::wildcard_enum_match_arm)]` and zero proc-macros) and progress sequentially through **Task 17** (Differential MIR Fuzzer, end-to-end game-loop vertical slice, and exit-gate verification against [`docs/plans/2026-12-30-lngn-master-roadmap.md`](docs/plans/2026-12-30-lngn-master-roadmap.md)).

---

## License

LngN is licensed under the **GNU General Public License v3.0** — see [`LICENSE`](LICENSE) for full details. *(Planned Stage-3 standard-library/runtime linking exceptions for NDA console certification are tracked in Risk R09 of [`docs/plans/2026-12-30-lngn-master-roadmap.md`](docs/plans/2026-12-30-lngn-master-roadmap.md).)*