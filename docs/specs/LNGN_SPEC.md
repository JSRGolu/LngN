# LngN Core v1 — Cold-Start Reference Card

> Complete single-prompt spec for **LngN Core v1** (AOT systems/game language, LL(1), 0 GC, 0 `'a`, 0 hardware UB, default `@fp(strict)`).

## 1. Core Syntax & Lexical Rules
- **Single-file modules** (no headers/macros): `[attrs] [hot] module a.b.c`. `pub` invalid on `impl`/`test`/`fuzz`/`extern "C" { ... }`.
- **Mandatory `{ ... }` blocks:** `if`, `else`, `guard`, `while`, `loop`, `for`, `par_for`, `arena`, `defer`, `unsafe`.
- **Newlines (`NL`; `;` optional, stripped by `lngn fmt`):** Delimiter stack suppresses `NL` when top is `(`, `[`, `.[`, `.{`, and **emits `NL` inside `{`** (incl. closures in call args). Suppressed after ops/`,`/`:`/`->`/`=>`/`.`/`.[`/`.{`/`{`/`@`/leading keywords (NOT `..`/`..=`) and before `else`.
- **Generics:** `[T]` in types/decls (`Array[f32]`, `FixedPool[Enemy, 1024]`, `Array[i32].Iter`, `fn f[T: B, const N: usize, effect E](...)`). Expr instantiation: `parse.[i32](s)`, `Option.[i32].None`, `Array.[f32].new(mut a)`.
- **Struct/enum-struct literals & patterns:** `.{ ... }` (`vec3.{ x: 0.0, y: 1.0, z: 0.0 }`, `Enemy.{ hp: 50.0, ..prev }`, `Event.Spawn.{ pos, kind }`). Never bare `Type { ... }` in exprs.
- **Paths & variants use `.`:** `Option.Some(v)`, `Option.None`, `Result.Ok(x)`, `Result.Err(e)`, `vec3.ZERO`, `mat4.IDENTITY`, chained tuple index `t.1.0`.
- **ONE mutation keyword `mut` (no `var`/`inout`):** `let x = 1`, `let mut x = 1`, `let (a, mut b) = p()`, `let _ = f()`.
- **Effects BEFORE `-> Ret`:** `fn f(x: T) / eff -> Ret` (omitted `/ ...` = `/ pure`; omitted `-> Ret` = `unit` `()`). Same on `fn(T) / E -> U` & `|x| / E -> U { ... }`. Non-`unit` `fn` requires explicit `return expr`; `if`/`match`/closure blocks yield final expr.
- **Hole, comments, literals:** `_?` (`lngn query hole file:line:col --json`); `//`, `///`, nestable `/* ... */`; `42`, `1_000u32`, `0xFF`, `0b1010`, `3.14` (`f32` default), `1.0f64`, `"utf8"` (`StaticStr`, no interp), `r"raw"`, `'a'` (`char`), `true`, `false`, `[1, 2]`, `[0.0; 16]`, `(a, b)`, `()`.

### All 49 Reserved Keywords
`and` `arena` `as` `assert` `break` `const` `continue` `defer` `effect` `else` `enforce` `ensures` `enum` `exists` `extern` `false` `fn` `for` `forall` `fuzz` `guard` `hot` `if` `impl` `implies` `import` `in` `interface` `invariant` `let` `loop` `match` `module` `move` `mut` `not` `or` `par_for` `pipeline` `pub` `requires` `return` `soa` `struct` `test` `true` `type` `unsafe` `while`
*(Contextual: `self`, `result`, `old`, `pure`, `alloc`, `io`, `gpu`. Token: `debug_trace!`. Prelude: `fma`, `min_num`, `max_num`, `min_nan`, `max_nan`, `for_each`, `zip`, `swap`, `par_reduce`, `trap`.)*

### Declarations & Control Flow
```lngn
module game.core
import math.{clamp}
import ecs.world as w
pub const MAX_UNITS: usize = 1024
pub type EntityId = Handle[Unit]
pub struct Unit { pub pos: vec3 = vec3.ZERO, pub hp: f32 = 100.0, invariant self.hp >= 0.0 }
pub enum Action { Idle, Move(vec3), Attack { target: Handle[Unit], dmg: f32 } }
pub enum Mode { A = 0, B = 1 }
pub interface Tickable {
    type Ctx
    fn tick(mut self, mut ctx: Ctx, dt: f32) / pure
        requires dt > 0.0
}
impl Tickable for Unit {
    type Ctx = f32
    fn tick(mut self, mut ctx: f32, dt: f32) / pure { self.hp = max_num(0.0, self.hp - dt * ctx) }
}
test "unit" { assert 1 + 1 == 2 }
fuzz "comm" (a: i32, b: i32) / pure { enforce (a +% b) == (b +% a) }
```
- **Stmts:** `if [let P =] c { ... } [else ...]`, `guard [let P =] c else { return/break/continue }` (must diverge), `while [let ...] c { ... }`, `loop { ... }`, `for pat in it { ... }`, `par_for mut x in xs { ... }` (bans outer `mut`/`Arena` capture `E0430` & `break`/`return`/`?` `E0431`), `defer { ... }` (bans jumps/`?`), `return [e]`, `break`, `continue`, `assert`/`enforce e [, msg]`.
- **Exprs:** `if c { a } else { b }` (mandatory `else`), `match x { Pat [if g] => body }` (`{...}`/`return`/`break`/`continue`/expr), `unsafe { ... }`, `e?` (`Option`/`Result`, runs `defer`/drops/`ensures`, no implicit `From`).
- **Closures (`fn(...) / E -> Ret`):** **2nd-class non-storable** borrowed callables (0 alloc). `f: fn(...)` accepts read-only `|x| { ... }` or named fns; `mut f: fn(...)` also accepts `mut[x] |a| { x += a }`. Storable non-capturing ptrs: `FnPtr[Sig]`, `FnHandle[Sig]`.

## 2. Operators & Precedence (1 Lowest -> 15 Highest)
1. `forall`/`exists x in r: e`, `if c { a } else { b }` | 2. `implies` (R) | 3. `or` | 4. `and` | 5. `not` (prefix)
6. `== != < <= > >=` (**non-assoc**) | 7. `.. ..=` (`lo..hi`, `..hi`, `lo..`, `..`, **non-assoc**)
8. `|` | 9. `^` | 10. `&` | 11. `<< >>` | 12. `+ - +% -% +| -|` (checked/wrap/sat) | 13. `* / % *% *|`
14. `- ~` (prefix) | 15. `.field .0 .[T] .{...} (args) [idx] ?` (postfix)
- **Bitwise Hygiene (`E0215`):** Mixing `& | ^ << >>` with binary arithmetic/comparisons OR mixing distinct bitwise ops without parens fails -> `(flags & M) == 0` (unary `-`/`~` exempt).
- **Assign (stmt only):** `= += -= *= /= %= &= |= ^= <<= >>=`.

## 3. Types, Layouts, Math/SIMD, Zero-UB & FP Determinism
- **Scalars:** `i8..i64`, `u8..u64`, `f16`, `f32`, `f64`, `bool` (1B, 0/1), `char` (4B), `usize`/`isize` (index-only; banned in `@layout(packed|gpu)`), `unit` `()`. Endian: `le_*`/`be_*` (`u16..64`/`i16..64`/`f32..64`).
- **Explicit casts:** Int->int: `.to_<I>_checked()`, `.to_<I>_sat()`, `.to_<I>_trunc()`, widening `.to_i64()`. Float->int: **ONLY** `.to_<I>_sat()` (`NaN->0`) & `.to_<I>_checked()` (no `_trunc` on floats). To float: `.to_f32_lossy()`, `.to_f64()`. Structural `==`/`!=` automatic on structs/enums; IEEE-754 `NaN != NaN` (`.bit_eq`).
- **Math/SIMD:** `vec2/3/4`, `ivec2/3/4`, `uvec2/3/4`, `mat4` (**column-major**, 64B, align 16), `quat`, `simd[T, N]` (`N` in `{2,4,8,16}`), `mask[N]`, swizzles `.xyz`/`.rgb`. `soa` (`soa Array/Pool/FixedPool/Slice/MutSlice`): `T` = `struct`; `soa Pool` packed dense; field slices `e.pos`, `@soa_split`, 4 KiB stagger; `soa Array.[T].new(mut a)`.
- **Layouts:** Default (reordered), `@layout(c)` (`@tag(u8..i32)` unit enums), `@layout(packed)` (0 pad, safe unaligned loads), `@layout(gpu)` (`std430`/WGSL; `vec3` size 12 align 16; Stage-0 whitelist: `f32`/`i32`/`u32`/opt `@gpu_cap(f16)` `f16`/`vec*`/`ivec*`/`uvec*`/`quat`/`mat4`/`[T; N]`/nested `@layout(gpu)`; `E0504` on implicit `vec3`/uniform pad).
- **Zero UB (all profiles):** Int `+ - *` trap (`debug`/`gamedev`/`release_safe`), wrap (`release_fast`); `+% -% *%` wrap; `+| -| *|` saturate; `/` & `%` trap on `0`/`MIN / -1`; `<< >>` mask mod bitwidth.
- **FP:** **`@fp(strict)` default** (`FE_TONEAREST`, subnormals kept, NO auto-FMA/reassoc, CORE-MATH `std.math`, never OS `libm`; explicit `fma`, `min_num`/`max_num`, `min_nan`/`max_nan`). Lexical **`@fp(fast)`** on `module`/`fn`/`{}` (no MXCSR/FPCR mutation). **`@deterministic`** bans `@fp(fast)`, `io`, `gpu`, `unsafe`, ptr-to-int, unordered maps (`OrderedMap`), unverified indirect calls (`E0425`).

## 4. Memory, Borrows, Arenas, Pools, Snapshots & Hot-Reload
- **MVS & `copy`:** Single-owner LIFO drop after `defer`. Primitives, vectors, `Handle`, `StaticStr`, `Ptr`/`MutPtr`, `FnPtr`, `FnHandle`, `Allocator` (stored for drop), `SlabRef`, `@copy` POD `<= 64B` copy; owning types move-only (`.clone(mut a)`).
- **Modes:** `x: T` (immut), `mut x: T` (`noalias`, call-site `f(mut p)`), `move x: T` (`f(move x)`). `mut self` needs `mut` receiver. Disjoint fields/cols (`mut w.pos`, `w.vel`) OK. Mut-slice params use `mut x: [soa] Slice[T]` (bare `MutSlice` param `E0311`; `MutSlice` is for returns/locals). Auto-views: `Array`/`[T; N]`/`FixedArray`/`TempList` -> `Slice`; `StaticStr`/`String` -> `Str`.
- **2nd-Class (0 `'a`, non-storable):** `Slice`, `MutSlice`, `soa Slice/MutSlice`, `Str`, `Ref`, `MutRef`, `Arena`, `TempSlice`, `TempList`, `fn(...) / E -> Ret`, plus `Option`/`Result`/tuples wrapping them.
  1. Banned in struct/enum/container fields (`T: Storable`, `E0340`); no move out of `Ref`/`MutRef`/slice (`E0315`).
  2. Strict `RegionId` `Block(in) < Block(out) < Param(i) < Static` (`Param(i)` vs `Param(j)` incomparable): `dst = src` needs `RegionId(src) >= RegionId(dst)` (`E0342` blocks escape & cross-param UAF).
  3. **Single-Source Return:** 0 sources -> `Static`; 1 `Arena` -> `Temp*`; 1 source (incl. `Arena`) -> view; `>= 2` -> `E0341`. Promote: `.clone_into(mut a)` (`/ alloc`).
- **Arenas:** `arena s(mut backing) {}`, `arena sub(mut outer) {}`, fixed-cap `scratch.list.[T](cap)`/`slice.[T](len)` (non-aliasing) are `/ pure`; `arena s(mut alloc, bytes) {}` needs `/ alloc`.
- **`Pool`/`Handle`:** 64-bit `(index: u32, gen: u32)` (`0` invalid, `u32.MAX` retired). `get(h) -> Option[Ref[T]]`, `get_mut(h) -> Option[MutRef[T]]` (`Option.Some(mut e)`).
- **`@snapshot` & `hot module`:** `@snapshot` bans ptrs/heap (`FixedArray`, `FixedPool`, `soa FixedPool`, `SnapshotSlab[BYTES]`/`SlabRef[T]`), zeroed pad (`< 0.1 ms` `memcpy`). `@hot_state` bans `FnPtr` (`E0610`); use `FnHandle.of(fn)`/`h.call(...)`, defaults, `@formerly("old")` (**0B** in `release_*`).

## 5. 4-Bit Effects & Contracts
- **4-Bit Mask:** `pure` (`0b0000`, default), `alloc` (`0b0001`), `io` (`0b0010`), `gpu` (`0b0100`), `unsafe` (`0b1000`: `Ptr`, `extern "C"`, `unsafe {}`, `@unchecked {}`). Combine `/ alloc + io`; generic `effect E`. `debug_trace!(...)` legal in `/ pure`/`/ gpu` (0 insns in `release_*`).
- **Contracts (strictly pure, NEVER UB hints):** `requires [@human_spec:] e`, `ensures [@human_spec:] e` (`result`, copy param-only non-nested `old(e)`), `invariant [@human_spec:] e` (fields read-only outside defining module `E0706`; checked on construct/`mut self`/`MutRef` release; `impl` inherits `interface` contracts). `enforce` stays ON in `release_fast`.

## 6. `@gpu` Kernels, Pipelines & C FFI
- **Kernels:** `@gpu(compute, workgroup: [64, 1, 1])`, `@gpu(vertex)`, `@gpu(fragment)` with `/ gpu`. Param attrs `@builtin(...)`/`@push_const`; local `@workgroup let mut tile: [f32; 64] = [0.0; 64]`. Bans recursion/`alloc`/`io`/`unsafe`/closures/`Pool`; requires `@uniform`/`@storage(read|read_write)`/`@bind_group(set: N)`/`@binding(M)` & static uniformity (`workgroup_barrier()`, `sample()`). `GpuSlice[T].len() -> u32`, `GpuRef[T]` uniform. WGSL->Naga clamps bounds/guards div/wraps ints; `--cpu-gpu-emulate` traps on CPU.
- **Pipelines & FFI:** `pipeline P { compute: f, bind_groups: [B] }` (or `vertex`/`fragment`/`targets`/`depth`/`blend`/`cull`). `@layout(c)` + `extern "C" { @fp_guard pub fn c(p: MutPtr[u8]) / io + unsafe -> i32 }`; `Ptr[T]`/`MutPtr[T]`.

## 7. Top-16 Negative-Transfer Pitfalls (`E09xx`)
| Don't Write | Write in LngN | Don't Write | Write in LngN |
| :--- | :--- | :--- | :--- |
| `&&`, `\|\|`, `!x` | `and`, `or`, `not x` | `Vec<T>`, `f::<i32>()` | `Array[T]`, `f.[i32]()` |
| `Type { x: 1 }` (expr) | `Type.{ x: 1 }` | `var x` / `inout x` | `let mut x` / `mut x` |
| `f(&mut x)` / `f(&x)` | `f(mut x)` / `f(x)` | `fn f() -> T / io` | `fn f() / io -> T` |
| `fn f() uses alloc` | `fn f() / alloc` | `mod a` / `T::Var` | `module a` / `T.Var` |
| `x as i32` / `(int)x` | `x.to_i32_sat()` | `*const T` / `*mut T` | `Ptr[T]` / `MutPtr[T]` |
| `null`/`nil`/`None` | `Option.None`, `Option.Some(v)` | `Ok(v)`/`Err(e)` bare | `Result.Ok(v)`, `Result.Err(e)` |
| `x++` / `c ? a : b` | `x += 1` / `if c { a } else { b }` | `trait` / `#[repr(C)]` | `interface` / `@layout(c)` |
| `a & M == 0` | `(a & M) == 0` (`E0215`) | `int`/`float`/`elif` | `i32`/`f32`/`else if` |

## 8. CLI & 4 Build Profiles
- **Profiles:** `debug` (Cranelift `-O0`, all checks/hot-reload), `gamedev` (60 FPS debug: fast deps + inlined math + inspectable locals + hot-reload), **`release_safe`** *(default `--release`)* (`-O3`/LTO, bounds+overflow trap, `pub` `O(1)` `requires` ON, hot-reload 0B), `release_fast` (`-O3`/LTO, wrapping ints, safe bounds ON, only `enforce` ON).
- **Commands:** `lngn check --json [--partial] [--fix-safe]` | `lngn query api|layout|effects|callers|mutations|deps|hole <t> --json` | `lngn build --profile=gamedev|release_safe [--target=...] [--emit-bundle=dir]` | `lngn run --hot` | `lngn test [--fuzz] [--cpu-gpu-emulate]` | `lngn audit --mutate` | `lngn diff --spec-only` | `lngn fmt` | `lngn bindgen <h>` | `lngn cxx-bridge <m>`.

## 9. Canonical End-to-End Example
```lngn
module demo.sim

@layout(gpu)
pub struct Light { pub pos_rad: vec4, pub col_int: vec4 }

@bind_group(set: 0)
pub struct LightBind { @binding(0) @storage(read) pub lights: GpuSlice[Light] }

@gpu(compute, workgroup: [64, 1, 1])
pub fn cull(@builtin(global_id) id: uvec3, b: LightBind) / gpu {
    @workgroup let mut tile: [f32; 64] = [0.0; 64]
    guard id.x < b.lights.len() else { return }
    tile[id.x & 63u32] = b.lights[id.x].pos_rad.w
    debug_trace!("light", id.x)
}

pipeline CullPipe { compute: cull, bind_groups: [LightBind] }

@deterministic
pub fn step(mut ps: soa Slice[Body], mut backing: ArenaBacking, dt: f32) / pure -> f32
    requires @human_spec: dt > 0.0 and dt <= 0.1
    ensures result >= 0.0
{
    let mut energy = 0.0
    arena scratch(mut backing) {
        let mut active = scratch.list.[u32](64)
        par_for mut b in ps { b.pos += b.vel * dt }
        for_each(ps.vel, mut[energy] |v| {
            let sq = v.x * v.x
            energy += sq
        })
        let _ = active
    }
    return energy
}
```
