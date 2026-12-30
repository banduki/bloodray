# bloodray

An independent implementation of [raylib](https://www.raylib.com/) 6.2 in Blood. The portable package uses no C or raylib. The macOS window uses Metal through native Apple frameworks. Only the isolated reference workspace loads raylib.

**Work in progress.** See the [phase report](docs/progress.md), [940-function baseline](compat/api.tsv) and [per-platform inventory](compat/coverage.tsv). A named function may be partial. The project does not yet provide full compatibility.

![Sunset drawn by the portable renderer](docs/sunset.png)

## Try it

Tested on Apple silicon with Blood 0.0.26. From the workspace root run

```sh
blood check
blood test
blood run portable.main
blood run sunset.main
```

The portable example returns zero on success. The [sunset example](examples/scenes/src/sunset.blood) writes or replaces `sunset.tga` through a small [file exporter](examples/sunset/src/main.blood). Only the exporter needs filesystem access.

On macOS, run `blood run mac.main`. Click in the window or press Space to toggle the moon. Press Escape to close it. Run `blood run mac.main -- --city` for 121 towers drawn from one indexed mesh. Both windows require Metal. The software renderer remains available for headless tests and image export.

The [macOS graphics report](docs/graphics.md) maps all 163 rlgl functions to their implementations and describes the compatibility limits. See the [Metal guide and benchmark results](docs/metal.md) for shader examples, validation and remaining limitations.

## Use the library

Add the root directory to your Blood workspace and include `Dep { name: "bloodray", caps: [] }` in the consumer manifest. See the [portable example](examples/portable/src/main.blood).

```blood
let image = bloodray.GenImageColor(320, 200, bloodray.BLACK)
bloodray.ImageDrawCircle(mut image, 160, 100, 48, bloodray.GOLD)
image.draw_line(0, 100, 319, 100, bloodray.WHITE)
let bytes = image.to_tga()
```

For scoped drawing, the caller owns a context. Close it once after all drawing operations finish.

```blood
let ctx = bloodray.Context.new(bloodray.GenImageColor(320, 200, bloodray.BLANK))
provide { bloodray.Target(ctx) } {
    bloodray.ClearBackground(bloodray.BLACK)
    bloodray.DrawCircle(160, 100, 48.0, bloodray.GOLD)
}
let frame = ctx.snapshot()
bloodray.Context.close(move ctx)
```

Explicit `ctx.draw` callbacks borrow the image under a lock. Do not reenter the same context inside the callback. Image drawing functions replace RGBA bytes. Canvas operations composite over the destination. Dimensions must be positive and fit available memory. The TGA encoder supports up to 65535 pixels per axis.

## API guide

| Area | Implementation |
| --- | --- |
| Core services | [Data and checksums](src/data.blood), [random streams](src/random.blood), [DEFLATE](src/compression.blood), [paths](src/paths.blood), [file access](src/files.blood), [directory operations](src/directories.blood) |
| Vectors, matrices and rotations | [Vectors](src/vectors.blood), [matrices](src/matrix.blood), [quaternions](src/rotation.blood) |
| Cameras and picking | [2D](src/geometry.blood), [3D](src/camera.blood), [controllers](src/controllers.blood), [rays](src/ray.blood) |
| CPU drawing | [Shapes](src/draw.blood), [triangles](src/triangles.blood), [splines](src/splines.blood) |
| Image processing | [Pixels](src/image.blood), [transforms](src/transform.blood), [colors](src/color.blood) |
| Window and input | [Window host](src/window.blood), [frame timing](src/timing.blood), [event state](src/input.blood), [desktop](src/desktop.blood), [devices](src/devices.blood), [automation](src/automation.blood), [macOS](platforms/macos/src/main.blood) |
| Graphics state | [Portable matrix stack](src/rlgl.blood), [shared frames](src/frame.blood), [Blood shaders](src/shader.blood), [Metal](platforms/macos/src/metal.blood) |

The compatibility API follows raylib names where supported. Blood slices carry their own lengths, output parameters use `mut`, and quaternions use `Vector4`. C ABI compatibility is outside this package's current scope.

## File and data conventions

Use `FileContext {}` directly or provide `FileAccess(files)` for raylib-style calls. Both use the selected Blood filesystem. The following example runs in memory.

```blood
provide { std.sys.MemFs() } {
    let files = bloodray.FileContext {}
    provide { bloodray.FileAccess(files) } {
        assert bloodray.SaveFileText("note","hello")
        assert (files.load_text("note") ?? "") == "hello"
    }
}
```

The four file callback setters take a mutable file context first. Configure it before entering the scope. Pass `.None` to restore filesystem access. A callback failure is returned directly. Leaving a nested scope restores the previous table. File loads return owned optional values, saves return booleans, and explicit unload functions consume their argument. Blood file replacement uses atomic writes. Text must be UTF-8. In the macOS fixtures `IsPathDirectory` returns true for a missing path. Use `DirectoryExists` to check existence.

Directory scans skip recursion through symbolic links. Compare paths independently of filesystem order. On the pinned macOS build an empty filter lists files but counts zero. `FileCopy` returns zero even for a missing source. Use `copy_checked` to receive filesystem errors.

Base64 strings omit the C terminator. The decoder returns `.None` for malformed or noncanonical input. This strict behavior has separate Blood tests. Digest results are owned arrays of raylib numeric words. Missing file extensions return an empty string.

### Core service contracts

[Allocation](src/runtime.blood) owns a zero-filled block. Read through `bytes()` and mutate through `write` or `resize`. Pass ownership to `MemRealloc` and consume the returned block with `MemFree`. Growth clears new bytes. Zero-size blocks are valid.

Configure a `Logger` directly or provide `LogScope(logger)` for `TraceLog` and `SetTraceLogLevel`. Use Blood string interpolation. Configure `SetTraceLogCallback` before entering the scope. A callback gets the level and formatted message and can supply exact output with `.Some(text)` or consume it with `.None`. An unhandled fatal log writes to stdout and raises `FatalLog` so the application can clean up before exiting.

[ProcessPaths](src/process.blood) isolates process-wide directory changes from ordinary file access. The [macOS provider](platforms/macos/src/paths.blood) uses Foundation. On the pinned build `ChangeDirectory` returns false on success. The Blood helper `change_directory` returns true on success. The application directory includes its trailing slash.

`ExportDataAsCode` writes a header as a data export using the file callback table. It uses bloodray's own banner, sanitizes the symbol name and rejects empty inputs. The library and build remain Blood-only.

## Development

Read [CONTRIBUTING.md](CONTRIBUTING.md) for fixture reproduction, test commands and distribution constraints. Licensing remains undecided. Resolve it before public distribution.

## Software 3D example

Run `blood run city.main` to render [a field of 121 towers](examples/scenes/src/city.blood) to `city.tga`. The example uses an orthographic camera, triangle strips, clipping and depth testing.

![Software-rendered city](docs/city.png)

### macOS input

Use `GetKeyPressed` for physical keys and `GetCharPressed` for Unicode scalar values. Drain each queue until it returns zero. Each accepts up to 16 entries per frame. AppKit key events supply text, including repeats. Command shortcuts and function keys do not emit text. AppKit holds marked text until the user commits it.

`Input.position` holds the raw pointer position. `mouse_position()` and `GetMousePosition()` apply the offset before scaling. Movement and camera controls use the scaled delta without the offset.

Use `SetConfigFlags(FLAG_WINDOW_RESIZABLE | FLAG_WINDOW_HIGHDPI)` before opening a window to enable resizing and Retina rendering. Use `GetScreenWidth` for logical width and `GetRenderWidth` for the drawable width in pixels.

The [window and input report](docs/input.md) describes recording, replay, the macOS smoke tests and device limits.
