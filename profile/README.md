<div align="center">

<img src="https://avatars.githubusercontent.com/u/295487840?s=200&v=4" width="96" alt="Axle" />

# Axle

### Low-level control, high-level code.

Classes, generics and traits the way you would write them in Kotlin or Swift,<br/>
compiled ahead of time through LLVM into one native binary.<br/>
**No garbage collector. No lifetime annotations. No runtime.**

<br/>

[![Get started](https://img.shields.io/badge/get%20started-5B4BE1?style=for-the-badge&labelColor=1b1b2b)](https://doc.axle-lang.dev/guide)
[![Language tour](https://img.shields.io/badge/language%20tour-1D6FB8?style=for-the-badge&labelColor=1b1b2b)](https://doc.axle-lang.dev/language/tour)
[![Benchmarks](https://img.shields.io/badge/benchmarks-FF7A45?style=for-the-badge&labelColor=1b1b2b)](https://axle-lang.dev/benchmarks)
[![Compiler on GitLab](https://img.shields.io/badge/compiler-GitLab-9C27B0?style=for-the-badge&labelColor=1b1b2b&logo=gitlab&logoColor=white)](https://gitlab.com/axle-lang/axle)

```sh
curl -fsSL https://axle-lang.dev/install.sh | sh
```

<sub>Pre-1.0 · moving fast · MIT</sub>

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
│  zaffre                │  ludax                 │  voxel-axle · netaudit     │
│  native UI components  │  game engine           │  games and apps            │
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

Axle doesn't claim to make every program fast. It removes the overhead it can **prove** is unnecessary, and keeps the check the moment it can't. Every number we publish comes from `axle bench`, at a stated optimisation level, side by side with C++ and Rust.

→ [See every benchmark](https://axle-lang.dev/benchmarks) · [What the compiler optimises, and where it stops](https://doc.axle-lang.dev/optimisations/README)

## What's next

Planned after 1.0: **GPU compute** with compiler-checked kernels, a **macro system**, a **WebAssembly** target, **inline LLVM IR** and a **built-in test framework**.

---

<div align="center">

[Website](https://axle-lang.dev) · [Documentation](https://doc.axle-lang.dev/guide) · [Stdlib reference](https://doc.axle-lang.dev/reference) · [Compiler (GitLab)](https://gitlab.com/axle-lang/axle) · [Issues](https://gitlab.com/axle-lang/axle/-/issues)

<sub>Write it high-level. Ship it native.</sub>

</div>
