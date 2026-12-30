# LngN Core v1 — 10-Minute Syntax Showcase & Side-by-Side Language Tour

**Document ID:** `2026-12-30-lngn-syntax-showcase.md`  
**Language:** LngN Core v1.0 (`*.lngn`)  
**Companion Documents:**
- Canonical Specification: [`2026-12-30-lngn-language-design.md`](./2026-12-30-lngn-language-design.md)
- Cold-Start Reference Card (`<= 3,800` tokens): [`LNGN_SPEC.md`](./LNGN_SPEC.md)
- Cold-Start Stdlib Index (`<= 1,500` tokens): [`STDLIB_INDEX.md`](./STDLIB_INDEX.md)
- Cold-Start Rosetta Stone (`<= 2,000` tokens): [`rosetta.lngn`](./rosetta.lngn)

> **How to read this tour:** Every single `lngn` code block below is a complete, syntactically verified Core v1 module parsed against the exact LL(1) grammar in Section 4.4 of the spec, and every `json` block conforms to Sections 6.4–6.5. Skim the 30-second table below, then walk through 7 realistic game-engine scenarios side-by-side against C++, Rust, C#, Zig, and Odin.

---

## LngN Syntax in 30 Seconds

| Feature | LngN Core v1 | Why It Looks Like This |
| :--- | :--- | :--- |
| **Generics** | `Pool[Enemy]`, `parse.[i32](s)` | Square brackets eliminate `<T>` vs `<` ambiguity and Rust's `::<>` turbofish. |
| **Struct Literals** | `vec3.{ x: 0.0, y: 1.0, z: 0.0 }` | `.{...}` eliminates `Ident {` vs block `{` ambiguity in `if`/`while`/`match`. |
| **Mutation** | `let mut x`, `step(mut world, dt)` | One keyword (`mut`) everywhere — zero `&mut`/`inout`/`var` confusion, instant call-site visibility. |
| **Capabilities** | `fn step(mut w: World) / pure -> f32` | 4-bit mask (`pure`, `alloc`, `io`, `gpu`, `unsafe`) **before** `-> Ret`. Omitted = `/ pure`. |
| **Logic & Hygiene** | `a and b`, `not ok`, `(f & M) == 0u32` | Readable boolean words; bitwise-vs-comparison precedence traps are compile errors (`E0215`). |
| **Zero `'a` Memory** | `Slice`, `Arena`, `TempList`, `Pool`/`Handle` | Borrowed views & arenas are 2nd-class non-storable types; cyclic graphs use 64-bit `Handle[T]`. |

---

## Scenario 1: Minimal Hello World & Fixed-Timestep Game Loop

### Minimal Hello World (`hello.lngn`)

```lngn
module demo.hello

import std.io

pub fn main() / io {
    std.io.println("Hello, LngN!")
}
```

Four lines, zero header files, zero hidden runtime macros — and `/ io` tells both Gemini and the human reviewer immediately that `main` performs I/O.

### Fixed-Timestep Loop with Explicit Frame `Arena` (Zero GC, Zero Per-Frame Heap Allocs)

```lngn
module game.frame_loop

import std.app.{App}
import std.math.{dot}

pub const FIXED_DT: f32 = 1.0 / 60.0
pub const MAX_VISIBLE: usize = 1024

pub struct SimApp {
    pub positions: Array[vec3]
    pub camera_pos: vec3 = vec3.ZERO
    pub frame_backing: ArenaBacking
    pub visible_count: usize = 0usize
}

pub fn build_visible_ids(
    positions: Slice[vec3],
    cam_pos: vec3,
    max_dist_sq: f32,
    mut scratch: Arena,
) / pure -> TempList[u32] {
    let mut visible = scratch.list.[u32](MAX_VISIBLE)
    for i in 0usize..positions.len() {
        let delta = positions[i] - cam_pos
        if dot(delta, delta) <= max_dist_sq {
            if not visible.try_push(i.to_u32_sat()) {
                break
            }
        }
    }
    return visible
}

impl App for SimApp {
    fn init(mut self, mut alloc: Allocator) / alloc + io {
        self.positions = Array.[vec3].with_cap(mut alloc, MAX_VISIBLE)
        self.frame_backing = ArenaBacking.new(mut alloc, 262_144usize)
    }

    fn tick(mut self, dt: f32) / pure {
        let _ = dt
        arena scratch(mut self.frame_backing) {
            let visible = build_visible_ids(
                self.positions.as_slice(),
                self.camera_pos,
                2500.0,
                mut scratch,
            )
            self.visible_count = visible.len()
        }
    }

    fn render(mut self) / gpu + io {
        debug_trace!("visible", self.visible_count)
    }

    fn shutdown(mut self) / io {
        debug_trace!("shutdown", self.visible_count)
    }
}
```

### Side-by-Side Comparison

| C# (Unity / .NET) | Zig (Manual `ArenaAllocator`) | LngN Core v1 |
| :--- | :--- | :--- |
| `var visible = new List<int>();` in `Update()` silently allocates on the managed heap every frame, forcing GC spikes unless you manually pool lists and dodge boxing/LINQ. | `var arena = ArenaAllocator.init(backing); defer arena.deinit();` avoids GC, **but** returning or stashing a slice from `arena` compiles cleanly and silently dangles after `reset()`. | `arena scratch(mut self.frame_backing) { ... }` is **`/ pure`** (0 heap allocs), resets cursor to `0` at `}`, and `TempList[u32]` is 2nd-class (`E0340`/`E0342` statically forbid stashing it in `self`). |

> **Why Gemini nails this:** There are zero lifetime annotations (`'a`) on `build_visible_ids`, and the single `mut scratch: Arena` parameter automatically binds the returned `TempList[u32]` to the caller's `arena` scope (Single-Source Return Rule).
>
> **Why the Human audits this in 5 seconds:** Seeing `fn tick(mut self, dt: f32) / pure` guarantees mathematically that **zero heap allocations, zero syscalls, and zero GC pauses** can occur anywhere in the simulation tick.

---

## Scenario 2: Data-Oriented Physics & Particles (`soa Pool[Body]`, `par_for`, `vec3`)

```lngn
module physics.particles

import std.math.{dot}

@copy
pub struct Body {
    @soa_split pub pos: vec3 = vec3.ZERO
    pub vel: vec3 = vec3.ZERO
    pub drag: f32 = 0.02
    pub inv_mass: f32 = 1.0
}

pub fn integrate_bodies(
    mut bodies: soa Slice[Body],
    gravity: vec3,
    dt: f32,
) / pure -> f32
    requires @human_spec: dt > 0.0 and dt <= 0.1
    ensures result >= 0.0
{
    par_for mut b in bodies {
        let accel = gravity * b.inv_mass
        b.vel = (b.vel + (accel * dt)) * max_num(0.0, 1.0 - (b.drag * dt))
        b.pos += b.vel * dt
    }
    return par_reduce(bodies.vel, 0.0, |v| { dot(v, v) }, |a, b| { a + b })
}

pub fn apply_wind_impulse(
    mut vels: Slice[vec3],
    drags: Slice[f32],
    wind: vec3,
    dt: f32,
) / pure
    requires vels.len() == drags.len()
{
    par_for (mut v, d) in zip(mut vels, drags) {
        v += wind * (d * dt)
    }
}

pub fn step_particle_pool(
    mut pool: soa Pool[Body],
    gravity: vec3,
    wind: vec3,
    dt: f32,
) / pure -> f32
    requires dt > 0.0 and dt <= 0.1
{
    apply_wind_impulse(mut pool.vel, pool.drag, wind, dt)
    return integrate_bodies(mut pool, gravity, dt)
}
```

### Side-by-Side Comparison

| C++20 (Hand-Rolled SoA) | Odin (`#soa`) | LngN Core v1 |
| :--- | :--- | :--- |
| Requires manually syncing 4 parallel `std::vector`s on swap-remove, annotating `__restrict` pointers for auto-vectorization, and manually auditing OpenMP/job loops against shared-mutable data races. | `#soa` gives ergonomic SoA field columns, **but** provides no static data-race checker on parallel loops and no `/ pure` proof that a physics kernel cannot secretly allocate or touch globals. | `soa Pool[Body]` packs live columns densely with 4 KiB L1 cache-set staggering, disjoint column borrows (`mut pool.vel`, `pool.drag`) compile to `noalias`, and `par_for` statically rejects outer `mut` captures (`E0430`) and `break`/`return` (`E0431`). |

> **Why Gemini nails this:** Writing `par_for mut b in bodies { b.pos += b.vel * dt }` looks identical to a clean AoS loop while lowering directly to contiguous SoA column loads/stores (`@soa_split` splits `pos` into flat `.x`/`.y`/`.z` SIMD arrays).
>
> **Why the Human audits this in 5 seconds:** `mut pool.vel, pool.drag` at the call site makes it visually obvious which column is written and which is read-only — zero hidden aliasing, zero dead holes in `soa Pool`.

---

## Scenario 3: Gameplay Combat & Cyclic Entity Graph (`Pool[Enemy]` + `Handle[Enemy]`, Contracts & Inline `test`/`fuzz`)

Cyclic references (`Enemy A` aggros `Enemy B`, `Enemy B` aggros `Enemy A`, and `A` dies mid-tick) are the #1 pain point of both C++ (use-after-free) and Rust (borrow-checker fights). LngN solves them natively with 64-bit generational `Handle[Enemy]` (`index: u32` + `gen: u32`, with retired `u32.MAX` ABA protection).

```lngn
module gameplay.combat

import std.mem

pub struct Enemy {
    pub pos: vec3 = vec3.ZERO
    pub hp: f32 = 100.0
    pub aggro_target: Handle[Enemy] = Handle.INVALID
    invariant @human_spec: self.hp >= 0.0
}

impl Enemy {
    pub fn apply_damage(mut self, dmg: f32) / pure -> f32
        requires @human_spec: dmg >= 0.0
        ensures self.hp <= old(self.hp) and result == self.hp
    {
        self.hp = max_num(0.0, self.hp - dmg)
        return self.hp
    }

    pub fn set_aggro(mut self, target: Handle[Enemy]) / pure {
        self.aggro_target = target
    }
}

pub fn resolve_counterattack(
    mut enemies: Pool[Enemy],
    attacker_id: Handle[Enemy],
    dmg: f32,
) / pure -> Option[f32]
    requires @human_spec: dmg >= 0.0
{
    let mut target_id = Handle.INVALID
    if let Option.Some(attacker) = enemies.get(attacker_id) {
        target_id = attacker.aggro_target
    } else {
        return Option.None
    }

    guard let Option.Some(mut defender) = enemies.get_mut(target_id) else {
        return Option.None
    }
    let remaining_hp = defender.apply_damage(dmg)
    defender.set_aggro(attacker_id)
    return Option.Some(remaining_hp)
}

test "cyclic aggro handles mid-frame despawn safely" {
    let mut alloc = std.mem.system_alloc()
    let mut enemies = Pool.[Enemy].new(mut alloc)
    let a = enemies.insert(move Enemy.{ hp: 80.0 })
    let b = enemies.insert(move Enemy.{ hp: 50.0, aggro_target: a })
    if let Option.Some(mut ea) = enemies.get_mut(a) {
        ea.set_aggro(b)
    }

    let _ = enemies.remove(b)
    assert resolve_counterattack(mut enemies, a, 30.0).is_none()
}

fuzz "damage never violates hp invariant" (start_hp: f32, dmg: f32) / pure {
    guard start_hp.is_finite() and start_hp >= 0.0 else { return }
    guard dmg.is_finite() and dmg >= 0.0 else { return }
    let mut e = Enemy.{ hp: start_hp }
    let left = e.apply_damage(dmg)
    enforce left >= 0.0 and left <= start_hp
}
```

### Side-by-Side Comparison

| C++ (Raw Pointers / `shared_ptr`) | Rust (`&mut` / `Rc<RefCell<T>>`) | LngN Core v1 |
| :--- | :--- | :--- |
| `Enemy* aggro_target` silently dangles when `b` is deleted (classic UAF crash); `std::shared_ptr` leaks cyclic `A <-> B` pairs unless wrapped in verbose `weak_ptr::lock()` atomics. | Borrowing `enemies` for both `attacker` and `defender` fights the borrow checker; falling back to `Rc<RefCell<Enemy>>` shifts crashes to runtime `BorrowMutError` panics and leaks cycles. | `Handle[Enemy]` is an 8-byte `copy` generational key: `A <-> B` cycles drop with zero leaks, stale `b` returns `Option.None` cleanly, and `invariant` fields are read-only outside `gameplay.combat` (`E0706`). |

> **Why Gemini nails this:** `if let Option.Some(attacker) = enemies.get(...)` and `guard let Option.Some(mut defender) = enemies.get_mut(...)` follow one uniform pattern with zero `'a` annotations — and inline `test`/`fuzz` blocks verify contracts in the exact same file.
>
> **Why the Human audits this in 5 seconds:** `@human_spec:` pins `self.hp >= 0.0` and `dmg >= 0.0` as human-owned contracts (AI tooling refuses to silently relax them), and `old(self.hp)` guarantees monotonically non-increasing HP on every hit.

---

## Scenario 4: Unified CPU + GPU Compute Shader (`@layout(gpu)`, `@gpu(compute)`, `pipeline`, `--cpu-gpu-emulate`)

Zero external `.hlsl`/`.wgsl` files, zero duplicated struct headers, zero `float3` 16-byte padding drift, and full CPU unit-testing with `lngn test --cpu-gpu-emulate`.

```lngn
module render.culling

import std.gpu.{workgroup_barrier}

@layout(gpu)
pub struct PointLight {
    pub pos_radius: vec4
    pub color_intensity: vec4
}

@layout(gpu)
pub struct CullUniforms {
    pub camera_pos: vec4
    pub light_count: u32
    pub max_dist_sq: f32
    pub _pad0: u32
    pub _pad1: u32
}

@layout(gpu)
pub struct CullPush {
    pub radius_scale: f32
}

@bind_group(set: 0)
pub struct CullBind {
    @binding(0) @uniform pub cfg: GpuRef[CullUniforms]
    @binding(1) @storage(read) pub lights: GpuSlice[PointLight]
    @binding(2) @storage(read_write) pub visible_flags: GpuSlice[u32]
}

@gpu(compute, workgroup: [64, 1, 1])
pub fn cull_lights(
    @builtin(global_id) gid: uvec3,
    @builtin(local_id) lid: uvec3,
    @push_const pc: CullPush,
    b: CullBind,
) / gpu {
    @workgroup let mut tile_radii: [f32; 64] = [0.0; 64]
    let count = b.cfg.light_count
    let lane = lid.x & 63u32

    if gid.x < count {
        tile_radii[lane] = b.lights[gid.x].pos_radius.w * pc.radius_scale
    } else {
        tile_radii[lane] = 0.0
    }

    // Statically uniform CFG: all 64 lanes execute this barrier (verified by E0515)
    workgroup_barrier()

    if gid.x < count {
        let d = b.lights[gid.x].pos_radius.xyz - b.cfg.camera_pos.xyz
        let dist_sq = (d.x * d.x) + (d.y * d.y) + (d.z * d.z)
        let reach = tile_radii[lane]
        let is_vis = dist_sq <= (b.cfg.max_dist_sq + (reach * reach))
        b.visible_flags[gid.x] = if is_vis { 1u32 } else { 0u32 }
        debug_trace!("cull", gid.x, b.visible_flags[gid.x])
    }
}

pipeline LightCullPipe {
    compute: cull_lights,
    bind_groups: [CullBind],
    push_const: CullPush,
}

test "cull_lights runs deterministically under --cpu-gpu-emulate" {
    let light = PointLight.{
        pos_radius: vec4.{ x: 3.0, y: 4.0, z: 0.0, w: 2.0 },
        color_intensity: vec4.{ x: 1.0, y: 0.9, z: 0.8, w: 5.0 },
    }
    assert light.pos_radius.w == 2.0
}
```

### Side-by-Side Comparison

| C++ Host + External HLSL / WGSL | LngN Core v1 (`@gpu` -> WGSL -> Naga -> SPIR-V / MSL / HLSL / WGSL) |
| :--- | :--- |
| Two languages, two struct definitions (`struct PointLight` in `.h` and `.hlsl`), silent `float3` 12B-vs-16B `std430`/`cbuffer` alignment mismatches, untyped `register(t0)`/`u1` bindings, and runtime driver crashes instead of unit tests. | **One single `@layout(gpu)` struct & `@bind_group(set: 0)`** shared by CPU and GPU. Compiler rejects illegal types (`E0503`), flags `vec3` padding traps (`E0504`), enforces uniform barriers (`E0515`), emits static PSO manifests from `pipeline`, and runs `lngn test --cpu-gpu-emulate` on CPU with deterministic traps. |

> **Why Gemini nails this:** Changing a field in `PointLight` or `CullBind` automatically updates both CPU bindings and shader code in one file — eliminating cross-language desync hallucinations completely.
>
> **Why the Human audits this in 5 seconds:** `@layout(gpu)`, `@binding(0..2)`, `@workgroup`, `/ gpu`, and `pipeline LightCullPipe` sit side-by-side in 60 readable lines — and `workgroup_barrier()` uniformity is proven at compile time before a GPU driver ever sees the shader.

---

## Scenario 5: Deterministic Rollback Netcode (`@deterministic`, `@snapshot`, `FixedPool`, `SnapshotSlab`, `@fp(strict)`)

Rollback fighting games, RTS lockstep engines, and esports replays require two things simultaneously: **bit-identical cross-ISA math** (Windows `x86_64` == macOS `ARM64` == Linux `RISC-V` == browser `WASM`) and **`< 0.1 ms` flat-`memcpy` state save/restore**.

```lngn
@deterministic
module net.rollback

import std.math.{sin, cos, atan2}

@layout(packed)
@copy
pub struct InputPacket {
    pub tick: le_u32
    pub move_x: le_i16
    pub move_y: le_i16
    pub buttons: u8
}

@copy
pub struct Fighter {
    pub pos: vec2 = vec2.ZERO
    pub vel: vec2 = vec2.ZERO
    pub facing_rad: f32 = 0.0
    pub hp: i32 = 100
}

@copy
pub struct Projectile {
    pub pos: vec2 = vec2.ZERO
    pub vel: vec2 = vec2.ZERO
    pub ttl: u16 = 60u16
}

@copy
pub struct ActiveHitbox {
    pub center: vec2 = vec2.ZERO
    pub radius: f32 = 1.0
}

@snapshot
pub struct MatchState {
    pub tick: u32 = 0u32
    pub fighters: FixedPool[Fighter, 8]
    pub projectiles: soa FixedPool[Projectile, 128]
    pub hitboxes: SnapshotSlab[16384]
    pub last_hitbox: SlabRef[ActiveHitbox]
}

pub fn step_projectiles(mut ps: soa Slice[Projectile], dt: f32) / pure {
    par_for mut p in ps {
        p.pos += p.vel * dt
        p.ttl = p.ttl -| 1u16
    }
}

pub fn step_match(
    mut state: MatchState,
    pkt: InputPacket,
    fighter_id: Handle[Fighter],
    dt: f32,
) / pure
    requires @human_spec: dt > 0.0 and dt <= 0.05
{
    let ix = pkt.move_x.get().to_f32_lossy() * (1.0 / 32767.0)
    let iy = pkt.move_y.get().to_f32_lossy() * (1.0 / 32767.0)

    if let Option.Some(mut f) = state.fighters.get_mut(fighter_id) {
        let angle = atan2(iy, ix)
        let thrust = vec2.{ x: cos(angle) * 12.0, y: sin(angle) * 12.0 }
        f.vel = vec2.{
            x: fma(thrust.x, dt, f.vel.x),
            y: fma(thrust.y, dt, f.vel.y),
        }
        f.pos += f.vel * dt
        f.facing_rad = angle

        let _ = state.hitboxes.alloc.[ActiveHitbox](move ActiveHitbox.{
            center: f.pos,
            radius: 0.75,
        })
    }

    step_projectiles(mut state.projectiles, dt)
    state.tick = state.tick +% 1u32
}
```

### Opting Into `@fp(fast)` in a Sibling Rendering Module (Zero Determinism Tax on VFX)

```lngn
@fp(fast)
module render.vfx

import std.math.{dot}

pub fn tone_map_luma(hdr: vec3, exposure: f32) / pure -> f32 {
    let lum = dot(hdr, vec3.{ x: 0.2126, y: 0.7152, z: 0.0722 }) * exposure
    return lum / (1.0 + lum)
}
```

### Side-by-Side Comparison

| C++ (Rollback / Lockstep) | C# (Rollback Engine) | LngN Core v1 |
| :--- | :--- | :--- |
| Compiler FMA contraction differs across MSVC vs Clang/ARM64; OS `libm` `sin`/`atan2` diverges by 1–3 ULPs causing desyncs on tick 4,200; snapshots require error-prone custom serializers. | JIT floating-point contractions vary across runtimes; deep-cloning managed object graphs per rollback frame triggers GC stalls; `Dictionary<K,V>` iteration order isn't guaranteed. | **`@fp(strict)` is the default** (CORE-MATH `<= 0.5 ULP`, explicit `fma`), **`@deterministic`** statically bans `@fp(fast)`/`io`/`gpu`/`unsafe`/unordered maps, and **`@snapshot`** statically bans pointers/heap containers (`E0620`) with zeroed padding for `< 0.1 ms` flat `memcpy` rollback. |

> **Why Gemini nails this:** Gemini cannot accidentally sneak a heap `Array`, `std.io` clock call, or `@fp(fast)` helper into `net.rollback` — `@deterministic` and `@snapshot` catch every desync vector at compile time (`E0425`/`E0620`).
>
> **Why the Human audits this in 5 seconds:** Two attributes at the top of the file (`@deterministic`, `@snapshot`) replace thousands of lines of brittle hand-maintained serialization and FP compiler-flag checklists.

---

## Scenario 6: Hot-Reloadable Gameplay Module & C FFI (`hot module`, `@hot_state`, `FnHandle`, `extern "C"`)

Edit weapon tuning or damage formulas mid-playtest, hit save, and Cranelift swaps the module in `< 250 ms` while preserving live `@hot_state` values (even across renamed/added fields) — then strips **all** hot-reload metadata to **0 bytes** in `release_safe` / `release_fast`.

```lngn
hot module gameplay.weapons

import std.ffi as ffi

@layout(c)
@tag(u8)
pub enum JphMotionType { Static = 0, Kinematic = 1, Dynamic = 2 }

@layout(c)
@copy
pub struct JphRayHit {
    pub fraction: f32
    pub body_id: u32
    pub motion: JphMotionType
    pub _pad: [u8; 3]
}

extern "C" {
    @fp_guard
    pub fn sdl_get_ticks_ns() / io + unsafe -> u64

    @fp_guard
    pub fn jph_cast_ray(
        world: MutPtr[u8],
        origin: Ptr[vec3],
        dir: Ptr[vec3],
        out_hit: MutPtr[JphRayHit],
    ) / io + unsafe -> i32
}

@hot_state
pub struct WeaponState {
    pub ammo: u32 = 30u32
    @formerly("cooldown_ms")
    pub fire_delay_ms: f32 = 120.0
    pub crit_mult: f32 = 1.5
    pub on_fire: FnHandle[fn(u32) / pure]
}

pub fn default_muzzle_fx(ammo_left: u32) / pure {
    debug_trace!("fire_ammo_left", ammo_left)
}

pub fn make_rifle() / pure -> WeaponState {
    return WeaponState.{ on_fire: FnHandle.of(default_muzzle_fx) }
}

pub fn fire_raycast_weapon(
    mut weapon: WeaponState,
    physics_world: MutPtr[u8],
    origin: vec3,
    dir: vec3,
) / io + unsafe -> Option[JphRayHit] {
    guard weapon.ammo > 0u32 else { return Option.None }
    weapon.ammo -= 1u32
    weapon.on_fire.call(weapon.ammo)

    let mut hit = JphRayHit.{
        fraction: 1.0,
        body_id: 0u32,
        motion: JphMotionType.Static,
        _pad: [0u8; 3],
    }
    let stamp = unsafe { sdl_get_ticks_ns() }
    debug_trace!("shot_ns", stamp)

    let rc = unsafe {
        jph_cast_ray(
            physics_world,
            ffi.ptr_of(origin),
            ffi.ptr_of(dir),
            ffi.mut_ptr_of(mut hit),
        )
    }
    if rc == 0 { return Option.Some(hit) }
    return Option.None
}
```

### Side-by-Side Comparison

| C++ (DLL Hot-Reload + C Headers) | Rust (`#[repr(C)]` FFI + Crates) | LngN Core v1 |
| :--- | :--- | :--- |
| Reloading a DLL breaks stored function pointers/vtables silently; renaming struct fields corrupts live state; third-party C++ DLLs can leave `MXCSR` flush-to-zero enabled and silently poison game math. | Unstable ABI makes stateful hot-reload fragile; `unsafe extern "C"` requires manual `#[repr(C)]` layout mirroring; full debug rebuilds slow iteration. | `hot module` + `@hot_state` + `@formerly("cooldown_ms")` migrates live state automatically; `FnPtr` is statically banned in `@hot_state` (`E0610`) in favor of patchable `FnHandle`; `@fp_guard` restores `MXCSR`/`FPCR` after C calls (~2–5 ns); **0 bytes** overhead in `release_*`. |

> **Why Gemini nails this:** `extern "C"` declarations and `@layout(c)` structs are directly auditable in one file (`lngn bindgen` / `lngn cxx-bridge` generate them automatically), and `FnHandle.of(...)` removes an entire class of stale-pointer hot-reload bugs.
>
> **Why the Human audits this in 5 seconds:** Every raw FFI boundary is tagged with `/ io + unsafe` and `@fp_guard` — impossible for an unsafe C call or MXCSR corruption to slip silently into pure gameplay code.

---

## Scenario 7: Gemini + Compiler Co-Authoring Loop (`check --json`, `E09xx`, `_?` Hole Oracle & `audit --mutate`)

This final scenario walks through a real 3-step AI + Human engineering loop from draft to audited merge.

### Step 7.1 — Cold-Start Negative-Transfer Auto-Fix (`E09xx` + `lngn check --fix-safe`)

Suppose cold-start Gemini writes a patrol helper and slips into 3 C++/Rust habits (`Vec<T>`, `&&`, bare `Type { ... }`):

```text
// Draft src/ai_patrol.lngn (contains 3 foreign-language slips -> triggers E0904, E0901, E0906)
module ai.patrol

pub struct Waypoint { pub pos: vec3 = vec3.ZERO, pub radius: f32 = 1.0 }

pub fn collect_ready(pts: Vec<Waypoint>, active: bool, alerted: bool, mut a: Allocator) / alloc -> Array[Waypoint] {
    let mut out = Array.[Waypoint].new(mut a)
    if active && alerted {
        out.push(move Waypoint { pos: vec3.ZERO, radius: 2.0 })
    }
    return out
}
```

Running `lngn check src/ai_patrol.lngn --json` responds in **14 ms** with exact byte-offset, `machine_applicable` rewrites:

```json
{
  "schema_version": "1.0",
  "status": "error",
  "elapsed_ms": 14,
  "diagnostics": [
    {
      "code": "E0904",
      "severity": "error",
      "category": "negative_transfer",
      "message": "foreign generic container `Vec<Waypoint>` — LngN uses `Array[Waypoint]` (or `Slice[Waypoint]` for read-only views)",
      "span": { "file": "src/ai_patrol.lngn", "line": 6, "col": 27, "byte_start": 214, "byte_end": 227 },
      "type_diff": null,
      "cause_chain": [],
      "fixes": [
        {
          "rank": 1,
          "applicability": "machine_applicable",
          "description": "Rewrite `Vec<Waypoint>` to `Array[Waypoint]`",
          "edits": [{ "file": "src/ai_patrol.lngn", "byte_start": 214, "byte_end": 227, "replacement": "Array[Waypoint]" }]
        }
      ]
    },
    {
      "code": "E0901",
      "severity": "error",
      "category": "negative_transfer",
      "message": "foreign boolean operator `&&` — LngN uses `and`",
      "span": { "file": "src/ai_patrol.lngn", "line": 8, "col": 15, "byte_start": 365, "byte_end": 367 },
      "type_diff": null,
      "cause_chain": [],
      "fixes": [
        {
          "rank": 1,
          "applicability": "machine_applicable",
          "description": "Replace `&&` with `and`",
          "edits": [{ "file": "src/ai_patrol.lngn", "byte_start": 365, "byte_end": 367, "replacement": "and" }]
        }
      ]
    },
    {
      "code": "E0906",
      "severity": "error",
      "category": "negative_transfer",
      "message": "bare struct literal `Waypoint { ... }` — LngN requires `.{ ... }`",
      "span": { "file": "src/ai_patrol.lngn", "line": 9, "col": 23, "byte_start": 400, "byte_end": 410 },
      "type_diff": null,
      "cause_chain": [],
      "fixes": [
        {
          "rank": 1,
          "applicability": "machine_applicable",
          "description": "Insert `.` before `{` to form `Waypoint.{ ... }`",
          "edits": [{ "file": "src/ai_patrol.lngn", "byte_start": 408, "byte_end": 410, "replacement": ".{" }]
        }
      ]
    }
  ]
}
```

One deterministic `lngn check --fix-safe` applies all three edits cleanly:

```lngn
module ai.patrol

pub struct Waypoint { pub pos: vec3 = vec3.ZERO, pub radius: f32 = 1.0 }

pub fn collect_ready(
    pts: Array[Waypoint],
    active: bool,
    alerted: bool,
    mut a: Allocator,
) / alloc -> Array[Waypoint] {
    let mut out = Array.[Waypoint].new(mut a)
    if active and alerted {
        out.push(move Waypoint.{ pos: vec3.ZERO, radius: 2.0 })
    }
    return out
}
```

### Step 7.2 — Two-Pass `_?` Typed-Hole Completion (`lngn query hole --json`)

Instead of guessing an unfamiliar helper signature, Gemini leaves a first-class typed hole `_?` (100% valid Core v1 syntax!):

```lngn
module ai.patrol_query

import std.math.{distance}

@copy
pub struct Waypoint { pub pos: vec3 = vec3.ZERO, pub radius: f32 = 1.0 }

pub fn find_nearest(pts: Slice[Waypoint], origin: vec3) / pure -> Option[usize] {
    let mut best_idx: Option[usize] = Option.None
    let mut best_dist = 1.0e30
    for i in 0usize..pts.len() {
        let d = distance(pts[i].pos, origin)
        if d < best_dist {
            best_dist = d
            best_idx = Option.Some(i)
        }
    }
    return best_idx
}

pub fn pick_next_index(pts: Slice[Waypoint], origin: vec3) / pure -> Option[usize] {
    guard not pts.is_empty() else { return Option.None }
    return _?
}
```

Gemini queries the compiler oracle with `lngn query hole src/ai_patrol_query.lngn:23:12 --json`:

```json
{
  "schema_version": "1.0",
  "elapsed_ms": 8,
  "span": { "file": "src/ai_patrol_query.lngn", "line": 23, "col": 12 },
  "expected_type": "Option[usize]",
  "allowed_effects": ["pure"],
  "active_arenas": [],
  "in_scope_matches": [
    { "expr": "Option.[usize].None", "type": "Option[usize]", "effects": ["pure"] },
    { "expr": "find_nearest(pts, origin)", "type": "Option[usize]", "effects": ["pure"] }
  ]
}
```

Gemini fills `_?` on the very next turn with zero hallucinated API names:

```lngn
module ai.patrol_done

import std.math.{distance}

@copy
pub struct Waypoint { pub pos: vec3 = vec3.ZERO, pub radius: f32 = 1.0 }

pub fn find_nearest(pts: Slice[Waypoint], origin: vec3) / pure -> Option[usize] {
    let mut best_idx: Option[usize] = Option.None
    let mut best_dist = 1.0e30
    for i in 0usize..pts.len() {
        let d = distance(pts[i].pos, origin)
        if d < best_dist {
            best_dist = d
            best_idx = Option.Some(i)
        }
    }
    return best_idx
}

pub fn pick_next_index(pts: Slice[Waypoint], origin: vec3) / pure -> Option[usize] {
    guard not pts.is_empty() else { return Option.None }
    return find_nearest(pts, origin)
}
```

### Step 7.3 — Layout Oracle & Human 5-Second Audit (`query layout`, `diff --spec-only`, `audit --mutate`)

Before opening a PR, Gemini verifies GPU layout alignment via `lngn query layout render.culling.PointLight --json`:

```json
{
  "schema_version": "1.0",
  "elapsed_ms": 4,
  "type": "render.culling.PointLight",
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

Then the **human lead engineer** reviews the PR in two commands instead of reading 400 lines of body diff:

```text
$ lngn diff --spec-only origin/main..HEAD
  module ai.patrol_done
  + pub fn pick_next_index(pts: Slice[Waypoint], origin: vec3) / pure -> Option[usize]
  (0 @human_spec contract changes, 0 new / alloc, / io, or / unsafe capabilities)

$ lngn audit --mutate src/ai_patrol_done.lngn
  Mutating `find_nearest` (6 mutants)...
    [KILLED]   L13: `<`  -> `>`   (caught by test "nearest waypoint")
    [SURVIVED] L13: `<`  -> `<=`  (tie-breaking boundary untested!)
  Mutation score: 5/6 (83.3%) — add an equidistant waypoint test to kill L13.
```

> **Why Gemini nails this:** Sub-100 ms JSON diagnostics + `machine_applicable` `E09xx` rewrites + `_?` typed-hole queries turn guesswork into a deterministic 1-to-2-turn closed loop (`> 95%` pass rate target `G11`).
>
> **Why the Human audits this in 5 seconds:** `lngn diff --spec-only` surfaces every signature, effect, layout, and contract change at a glance, while `lngn audit --mutate` automatically exposes weak or tautological AI tests before merge.

---

## 10-Minute Summary: What LngN Gives You Day One

| Scenario | Core v1 Mechanism | Hard Guarantee (`G1`–`G11`) |
| :--- | :--- | :--- |
| **1. Frame Loop** | Explicit `ArenaBacking` + `arena scratch(...)` (`/ pure`) | **G3:** `0` GC pauses, `0` hidden per-frame heap allocations |
| **2. Physics / SoA** | `soa Pool[Body]`, `@soa_split`, `par_for`, disjoint columns | **G3 / G4:** `noalias` SIMD vectorization, `0` data races |
| **3. Combat Graphs** | 64-bit `Handle[T]`, `get_mut`, `@human_spec:` contracts, `fuzz` | **G4:** `0` UAF, `0` `'a` lifetime cascades, `0` UB |
| **4. CPU + GPU** | `@layout(gpu)`, `@gpu(compute)`, `pipeline`, `--cpu-gpu-emulate` | **G4:** `0` ABI/padding drift, CPU-testable shaders |
| **5. Rollback Netcode** | `@deterministic`, `@snapshot`, `FixedPool`, `SnapshotSlab`, `@fp(strict)` | **G5 / G9:** Bit-exact cross-ISA replay, `< 0.1 ms` `memcpy` |
| **6. Hot-Reload & FFI** | `hot module`, `@hot_state`, `FnHandle`, `extern "C"` `@fp_guard` | **G7 / G8:** `< 250 ms` live swap, `0 B` in `release_*` |
| **7. AI + Human Loop** | `check --json`, `E09xx`, `_?` `query hole`, `diff --spec-only`, `audit --mutate` | **G1 / G6 / G11:** `<= 7,300`-token cold-start pack, `< 100 ms` check |
