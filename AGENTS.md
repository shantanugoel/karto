# AGENTS.md

Guide for agents working in `/Users/shantanugoel/dev/mapto3d`.

## Toolchain & Commands

- Blood compiler: `/Users/shantanugoel/.blood/bin/blood` (`blood 0.0.25`).
- Run `blood` commands outside the sandbox when needed (`BypassSandbox: true`).

```sh
blood check                                   # Typecheck and ownership check all 4 packages
blood test                                    # Run all unit, property, offline I/O, render, and headless UI tests
blood lint                                    # Check style, soundness, and dead code
blood build app.main --release -o ./mapto3d   # Build optimized native Studio + CLI binary
```

Smoke tests:
```sh
./mapto3d --help
./mapto3d generate --demo --title "DEMO CITY" --out /tmp/demo_map.stl --preview /tmp/demo_preview.ppm
./mapto3d inspect /tmp/demo_map.stl
./mapto3d inspect /tmp/demo_map.stl --json
./mapto3d generate --place "Shibuya, Tokyo" --radius 300 --size 100 --title "SHIBUYA" --out /tmp/shibuya.stl --preview /tmp/shibuya.ppm
```

## Architecture Invariants

- Keep `pkg/core` and `pkg/render` strictly pure (`caps: []` in their `package.blood`). Never add filesystem, network, process, or FFI dependencies to them.
- Keep all outbound HTTP and cache access behind `mapdata.MapHttp` and `mapdata.MapCache`. Test logic changes offline with `MapHttp.Stub` and `MapCache.Mem`.
- Any change to `heightfield.blood`, `dfm.blood`, or `mesher.blood` must continue to pass `core.property: random sanitized heightfields always mesh into manifold watertight solids` and the independent `core.verify_mesh` audit (0 boundary edges, 0 non-manifold edges/vertices, 0 overhangs, 1 shell, positive volume).
- Keep `app.studio_draw` and `app.studio_on_pure` free of `needs` effects so `studio_tests.blood` continues running headlessly under `ui.FakeShell`.
- Note: `slugify_filename` output should stay clean lowercase ASCII with `_` separators.

## Blood Language Notes

- `let` is mutable by default (never write `let mut`). Repeat `mut`/`move` at call sites except for dot-method `mut` receivers.
- Function signatures place the return type before `needs` and `fails`: `fn f(x: T) -> U needs { S } fails { E }`.
- Reserved keywords include `region` and `recur`; do not use them as identifiers (use `area`, `bbox`, `zone`).
- No `::`, no `/* */` comments (use `//` or `///`), no `as` casts (use `.to_u64()`, `.to_f32()`, etc.), no bare `Some`/`Ok` (use `.Some`/`.Ok`).
- Wrap multi-statement `catch` arms in braces `{ ... }`. Multi-error `catch` blocks require explicit arms per error type to read or interpolate error values.
- Use `@overflow(wrap)` explicitly for wrapping hashes (such as FNV-1a); default integer arithmetic traps on overflow.
- Do not use emdashes in code comments, docs, UI strings, or replies.
