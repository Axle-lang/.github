<div align="center">

<img src="https://raw.githubusercontent.com/Axle-lang/Axle/main/assets/brand/logo/axle-logo-katana.svg" width="96" alt="Axle logo" />

# Axle

### Low-level control, high-level code.

Classes, generics and traits, compiled ahead of time into one native binary.<br/>
A rich typed HIR and our own optimization passes prove what is safe before LLVM sees the code.<br/>
**No garbage collector. No lifetime annotations. No runtime.**

<br/>

[![Get started](https://img.shields.io/badge/get%20started-5B4BE1?style=for-the-badge&labelColor=1b1b2b)](https://doc.axle-lang.dev/guide)
[![Language tour](https://img.shields.io/badge/language%20tour-1D6FB8?style=for-the-badge&labelColor=1b1b2b)](https://doc.axle-lang.dev/language/tour)
[![Benchmarks](https://img.shields.io/badge/benchmarks-FF7A45?style=for-the-badge&labelColor=1b1b2b)](https://axle-lang.dev/benchmarks)
[![Compiler on GitHub](https://img.shields.io/badge/compiler-GitHub-9C27B0?style=for-the-badge&labelColor=1b1b2b&logo=github&logoColor=white)](https://github.com/Axle-lang/Axle)

```sh
curl -fsSL https://axle-lang.dev/install.sh | sh
```

<sub>Pre-1.0 · moving fast · open source · compiler AGPL-3.0, libraries MIT</sub>

</div>

---

```rust
class Point {
    x : f64,
    y : f64,
    constructor(x : f64, y : f64) { self.x = x; self.y = y; }

    pub fn dist(self, other : Point) : f64 {
        let dx = self.x - other.x;
        let dy = self.y - other.y;
        return (dx * dx + dy * dy).sqrt();
    }
}

fn main() : i32 {
    let a = new Point(0.0, 0.0);   // proven non-escaping → a stack slot
    let b = new Point(3.0, 4.0);   // no malloc, no free, no GC
    println(a.dist(b));            // 5.0
    return 0;
}
```

<p align="center"><i>You wrote <code>new</code>. It cost nothing.</i></p>

## Why Axle

<table>
<tr>
<td width="50%" valign="top">

**🧠 Memory the compiler places**<br/>
Every `new T()` lands on the **stack**, in an **arena**, on the **heap** or behind a **refcount**: the cheapest tier the compiler can prove safe. You never annotate it; `Shared<T>` is the one explicit opt-in.

</td>
<td width="50%" valign="top">

**🛡️ Safe by construction**<br/>
Double-free and use-after-free are ruled out at compile time. A `Closeable` resource must be closed on every path, or the program does not compile.

</td>
</tr>
<tr>
<td valign="top">

**⚠️ Failure is part of the type**<br/>
`fn read() : string ! IOException` reads as *a string, or an IOException*. Every call site handles it or passes it on. Nothing throws behind your back.

</td>
<td valign="top">

**⚡ First-class SIMD**<br/>
Real vector types (`f64x4`, `f32x8`), fused multiply-add and `@vectorize`. One binary probes the CPU at startup and runs the widest instructions it has.

</td>
</tr>
<tr>
<td valign="top">

**🔍 Checks it can prove away**<br/>
Bounds checks, null unwraps and divide guards vanish when the surrounding code already proves them, and stay when it doesn't. *When in doubt, the check stays.*

</td>
<td valign="top">

**🔋 Batteries included**<br/>
Lists, maps, sets, JSON, regex, sockets, an HTTP client, tasks and async I/O, and a C FFI in both directions.

</td>
</tr>
</table>

## Built with Axle

Everything below is written in Axle itself, with **no C, no bindings and no vendored native library**.

```
┌──────────────────────────────── your program ────────────────────────────────┐
├────────────────────────┬────────────────────────┬────────────────────────────┤
│  zaffre                │  ludax                 │  calx                      │
│  native UI components  │  game engine           │  vectors · matrices · SIMD │
├────────────────────────┴────────────────────────┴────────────────────────────┤
│  smalt   window · input · audio · timing · maths · software 3D renderer      │
├──────────────────────────────────────────────────────────────────────────────┤
│  Axle compiler + std            gesso   processes · sockets · volumes · CPU  │
└──────────────────────────────────────────────────────────────────────────────┘
```

### 🪟 [smalt](https://github.com/Axle-lang/smalt): a window, and everything SDL leaves to you

<table>
<tr>
<td width="55%"><img src="https://github.com/Axle-lang/smalt/raw/main/doc/spinning_cube.png" alt="Textured, lit, depth-tested cube rendered on the CPU by smalt" /></td>
<td valign="top">

- Speaks **Win32, X11 and Wayland** directly. There is no SDL and no DLL to ship.
- A complete **software 3D pipeline**: clipping, depth buffer, perspective-correct texturing and Blinn-Phong lighting, all on the CPU.
- A **32-voice mixer** with positional audio, and `Vec3`, `Mat4`, `Quat` and `Frustum` included.
- Every handle is `Closeable`, so a leak is a compile error.

</td>
</tr>
</table>

### 🔷 [zaffre](https://github.com/Axle-lang/zaffre): a native UI library

<table>
<tr>
<td width="50%"><img src="https://github.com/Axle-lang/zaffre/raw/dev/doc/img/gallery-data-dark.png" alt="zaffre gallery, data page, dark theme" /></td>
<td width="50%"><img src="https://github.com/Axle-lang/zaffre/raw/dev/doc/img/gallery-forms-light.png" alt="zaffre gallery, forms page, light theme" /></td>
</tr>
</table>

**60+ components**, light and dark themes, a token for every colour, radius, shadow and duration, and a **virtualized data grid**. It draws the polish of a good web app (rounded surfaces, soft shadows, real typography, motion) through smalt's CPU frame. Its only dependency is smalt.

```rust
let save = new Button(
    ButtonProps { label: "Save", kind: ButtonKind::Primary },
    () => notes.toast("Saved", Tone::Ok)
);
let card = new Panel(PanelProps { elevation: Elevation::Raised }, column);
return App::run(AppDesc { title: "demo", width: 640, height: 400 }, view);
```

### 📐 [calx](https://github.com/Axle-lang/calx): the math, with the contract in the name

Vectors, matrices, quaternions, geometry, interpolation, dense linear algebra and SIMD kernels, with **no dependency**. Every function says **what it computes, over which domain, with which error**: `Fast`, `Approx`, `Checked`, `OrZero` and `Exact` are in the name, a miss is `null` instead of an exception, and every behaviour is tied to a property sheet and a test.

```rust
let turn = Quatf::fromAxisAngle(Vec3f::unitY(), 1.5707964);
let m = Mat4f::fromTrs(Vec3f::make(1.0, 2.0, 3.0), turn, Vec3f::splat(2.0));
let p = m.transformPoint(Vec3f::unitX());      // (1, 2, 1): a quarter turn about Y, scaled by 2

let box = Aabb3f::make(Vec3f::make(-1.0, -1.0, -1.0), Vec3f::make(1.0, 1.0, 1.0));
let hit = Intersect3f::rayAabb(Ray3f::make(Vec3f::make(0.0, 0.0, 5.0), Vec3f::make(0.0, 0.0, -1.0)), box);
                                               // a distance, or null for a miss

let side = Predicate64::orientation2d(Vec2d::make(0.0, 0.0), Vec2d::make(1.0, 1.0), Vec2d::make(2.0, 2.0));
                                               // the sign a naive determinant gets wrong
```

### 🎮 [ludax](https://github.com/Axle-lang/ludax): a game engine

![status: early](https://img.shields.io/badge/status-early-FF7A45?style=flat-square&labelColor=1b1b2b)

ECS and world management, physics, animation, audio, an asset pipeline (glTF first) and a renderer whose lighting is **designed to be verifiably correct**. The foundations are in place, and the core layer is being built now.

### And more

| Project | What it is |
|---|---|
| [**gesso**](https://github.com/Axle-lang/gesso) | Cross-platform system library: process tree, sockets with their owner, interfaces, routes, volumes, folder watcher, CPU load, battery. |
| [**netaudit**](https://github.com/Axle-lang/netaudit) | Shows what every program on the machine is talking to, grouped by process and resolved to owner and AS. |
| [**voxel-axle**](https://github.com/Axle-lang/voxel-axle) | A voxel game written in Axle on top of smalt. |

## Performance, honestly

Axle doesn't claim to make every program fast. It removes the overhead it can **prove** is unnecessary, and keeps the check the moment it can't. Every number we publish comes from `axle bench`, at a stated optimisation level, next to a reference implementation of the same program.

→ [See every benchmark](https://axle-lang.dev/benchmarks) · [What the compiler optimises, and where it stops](https://doc.axle-lang.dev/optimisations/README)

## Open source

The compiler, its tools and the editor support are free software under the **AGPL-3.0**. The runtime and the standard library carry a **runtime exception**, so **what you build with Axle is yours**: release it under any license, commercial ones included. The libraries around it ([smalt](https://github.com/Axle-lang/smalt), [zaffre](https://github.com/Axle-lang/zaffre), [calx](https://github.com/Axle-lang/calx), [gesso](https://github.com/Axle-lang/gesso) and the rest) are MIT.

→ [Read the compiler](https://github.com/Axle-lang/Axle) · [Contribute](https://github.com/Axle-lang/Axle/blob/main/CONTRIBUTING.md) · [Changelog](https://github.com/Axle-lang/Axle/blob/main/CHANGELOG.md)

## What's next

Planned after 1.0: **GPU compute** with compiler-checked kernels, a **macro system**, a **WebAssembly** target, **inline LLVM IR** and a **built-in test framework**.

---

<div align="center">

[Website](https://axle-lang.dev) · [Documentation](https://doc.axle-lang.dev/guide) · [Stdlib reference](https://doc.axle-lang.dev/reference) · [Compiler](https://github.com/Axle-lang/Axle) · [Issues](https://github.com/Axle-lang/Axle/issues)

<sub>Write it high-level. Ship it native.</sub>

</div>
