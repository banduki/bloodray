# Metal renderer on Apple silicon

Run `blood run mac.main` for the sunset and `blood run mac.main -- --city` for the tower scene. Both require Metal. The headless examples and tests remain independent of the macOS package.

## Recording and replay

[Frame](../src/frame.blood) holds object coordinates, colors and batches. A batch snapshots its matrix, topology and depth mode. Only adjacent matching batches merge. Clearing discards earlier geometry. An optional indexed grid is the last operation in a frame. The initial render pass clears one BGRA8 color attachment and one Depth32Float attachment. Depth is discarded after rendering.

Use explicit methods and scoped drawing on the same recorder. A caller can also use `Frame.interpret` for portable shader execution or `Frame.interpret_grid` with the same mesh and grid dimensions as the GPU.

```blood
let recorder = bloodray.Recorder.new(640,400)
defer bloodray.Recorder.close(move recorder)
let base = bloodray.Frame.new(640,400)
base.clear(bloodray.BLACK)
base.rectangle(8,8,40,40,bloodray.GOLD)
recorder.submit(move base)
provide { bloodray.Record(recorder) } {
    bloodray.DrawCircle(48,48,18.0,bloodray.WHITE)
}
let frame = recorder.take()
let reference = frame.replay()
```

[Native](../platforms/macos/src/main.blood) takes the recorder and a borrowed renderer. EndDrawing consumes the recording. Call `recorder.repeat()` to reuse resident geometry, for example when a static scene only needs a new drawable. Logical coordinates stay fixed across resizes. The layer and depth texture use physical pixels. Three in-flight slots limit CPU lead. The host waits on a busy slot before reuse and drains outstanding work on close.

The [Metal implementation](../platforms/macos/src/metal.blood) uses Blood declarations for Apple frameworks. MSL is generated at runtime from [typed Blood definitions](../src/shader.blood). A 40-byte vertex packs a four-component position, RGBA8 color, UV coordinates and a normal. The isolated raylib benchmark still receives the original 20-byte position and color records. Column-major matrices cross the boundary as 16 floats. The vertex stage maps clip depth to Metal once. A compute encoder writes instance data and a subsequent render encoder consumes the same tracked buffer in one command buffer. Rendering the 121 towers uses one mesh with 12 vertices and 18 indices. The background is a separate draw.

```blood
let program = bloodray.Program {
    vertex:bloodray.VertexShader { ops:[.Add { value:3.0 }] },
    fragment:bloodray.FragmentShader { ops:[.SwapRedBlue] },
    compute:bloodray.ComputeShader { ops:[.Multiply { value:0.5 }] }
}
```

The vertex chain changes object-space Y, the compute chain changes grid height, and the fragment chain changes color. An optional image pattern repeats with nearest sampling in pixel coordinates. Alpha blending uses source alpha for RGB over an opaque destination. Fully general translucent render targets remain unqualified.

## Ownership and validation

`Renderer.open` creates a linear owner for the queue, pipeline states, mesh, optional texture and three instance buffers. `Renderer.supports` queries unified memory and hardware sample counts. The current pass is single-sample. [Offscreen submission](../platforms/macos/src/submission.blood) separates the following operations.

1. Prepare a frame once. Its retained queue identity rejects use with a different renderer. Reuse the borrowed prepared frame or close it.
2. Encode into an offscreen recording. Append more passes with `Recording.append`. Metal retains the referenced resources, so closing the prepared frame and renderer before commit is safe.
3. Cancel or submit the recording exactly once. The submission supports completion polling and a consuming wait or readback.
4. Close remaining owners. Blood rejects duplicate consumption or dropping an unfinished submission.

Each [additional pass](../src/pass.blood) has a physical-pixel viewport and scissor, both measured from the top left. With `load` enabled the pass preserves the previous color outside the drawn area. With `load` disabled the whole attachment clears to the new frame background before drawing. Every pass starts with fresh depth. An invalid append cancels the partial recording. `Frame.paint` provides a software check for ordinary geometry with the default shader.

The verification command tests scaled viewports and scissor boundaries with both load actions, canceled work, cross-renderer rejection and submission after draining the original autorelease pool. It checks an asymmetric triangle, both draw orders of intersecting screen coverage, clipping, the sunset, the city, halved heights and a textured sprite. Diagnostic images are written on unexpected differences. Both colors must appear in each other's one-pixel neighborhoods for a city edge difference to qualify. The independent depth check uses exact pixels.

```sh
blood build mac.main --release -o /tmp/bloodray-metal
MTL_DEBUG_LAYER=1 /tmp/bloodray-metal --verify
MTL_DEBUG_LAYER=1 /tmp/bloodray-metal --smoke
MTL_DEBUG_LAYER=1 /tmp/bloodray-metal --city --smoke
otool -L /tmp/bloodray-metal
```

The release binary links Apple frameworks and system libraries. The OpenGL experiment lives in [tools/glprobe](../tools/glprobe). The isolated [reference workspace](../tools/reference) alone uses raylib. The missing-device simulation exits 10 with `--test-no-device`. Invalid grid setup exits 11 with `--test-invalid-grid`.

## Release measurements

These historical runs predate the 40-byte vertex layout. See the [Phase 6 measurements](graphics.md#performance-check) for the current format.

Local Apple M4 Pro, macOS 27.4 build 26D5036l, Blood 0.0.26, Homebrew raylib 6.2.0. Timings are for this machine. The benchmark uses a 1920 × 1080 offscreen target, three outstanding frames, 120 warmup frames and 300 measured frames per run. Shader creation, geometry uploads and verification readback are outside timed submission. The executable checks the two Metal paths for byte equality before timing. These figures measure rendering throughput. Display refresh limits window pacing.

### Direct Metal comparison

The recorded measurements cover the single-pass implementation before adding optional offscreen pass chaining. The [direct control](../platforms/macos/src/benchmark.blood) binds the same immutable GPU allocations and shader pipelines with direct Metal calls. Its encoding function does not traverse shared commands. Setup and the timing driver are shared. Each row summarizes five alternating pairs. CPU measures encoding through commit. GPU measures command-buffer start to end. Wall time divides elapsed time through the last completion by frame count. CPU and GPU work overlap. Overhead is 100 × (bloodray time / direct time − 1). Negative differences are within run variation.

| Scene | CPU delta | GPU delta | Wall delta per frame | Direct FPS | bloodray FPS |
| --- | ---: | ---: | ---: | ---: | ---: |
| Sunset | +84 ns (+1.15%) | +84 ns (+0.19%) | +81 ns (+0.15%) | 18,998 | 18,969 |
| 121 towers | +375 ns (+3.61%) | +208 ns (+0.37%) | +104 ns (+0.16%) | 15,487 | 15,462 |
| 10,000 towers | −208 ns (−1.92%) | −333 ns (−0.31%) | −339 ns (−0.44%) | 12,959 | 13,016 |

[Raw timings](benchmarks/compute.csv) include per-run CPU and GPU medians and p95 values. Both tower workloads run compute. Peak process resident memory was 42,401,792 bytes. The sunset uses one draw and the city and grid use two each. Repeated geometry uploads are zero in this test.

Recording is separate. Rebuilding the sunset took 41.792 µs median and 47.667 µs p95 for 127,800 vertex bytes. The city background and instance command took 0.625 µs median and 0.667 µs p95 for 120 vertex bytes. These figures exclude initial mesh preparation. The window loop measured 8.348 ms median and 8.569 ms p95 for the sunset and 8.407 ms median and 8.652 ms p95 for the city. These measure loop intervals rather than display scanout.

### Native raylib comparison

The reference uses raylib's rlgl with an offscreen framebuffer, persistent geometry, a matching shader and OpenGL completion fences. Both paths use the same precomputed instance values. The reference vertex stage inverts Y to align framebuffer rows before rasterization. All three 1080p captures matched byte for byte in each block. At original resolution the independent software sunset matched exactly. The city differed from software at five boundary pixels, or seven with the custom height shader.

| Scene | bloodray median FPS | Direct Metal median FPS | raylib median FPS | raylib FPS range |
| --- | ---: | ---: | ---: | ---: |
| Sunset | 18,178 | 18,465 | 4,716 | 4,371–13,264 |
| 121 towers | 17,656 | 17,800 | 4,816 | 3,141–11,744 |
| 10,000 towers | 14,816 | 14,730 | 4,746 | 3,113–7,232 |

The [Metal results](benchmarks/static.csv) and [raylib results](benchmarks/raylib.csv) cover five alternating blocks of five runs per path. The medians cleared the native throughput target for these workloads. Large variability in the OpenGL results limits conclusions about the size of the advantage. The comparison includes the graphics driver and synchronization strategy.

### After adding offscreen pass chaining

The [repeat measurements](benchmarks/compute-after-passes.csv) cover 25 pairs per scene on the updated executable. The first five city pairs showed +4.56% wall time. Repeating the experiment brought the overall median difference to −0.91%. The changes in sign across runs reinforce the need to treat small differences cautiously.

| Scene | CPU delta | GPU delta | Wall delta per frame | Direct FPS | bloodray FPS |
| --- | ---: | ---: | ---: | ---: | ---: |
| Sunset | −208 ns (−2.53%) | −125 ns (−0.28%) | −915 ns (−1.64%) | 17,941 | 18,240 |
| 121 towers | 0 ns (0%) | −125 ns (−0.22%) | −617 ns (−0.91%) | 14,764 | 14,900 |
| 10,000 towers | −42 ns (−0.41%) | +167 ns (+0.16%) | −1,343 ns (−1.68%) | 12,517 | 12,731 |

The final [static Metal check](benchmarks/static-after-passes.csv) and [raylib check](benchmarks/raylib-after-passes.csv) each ran five times per scene. All three image pairs matched exactly. The new two-pass viewport and scissor checks also matched software with both load actions. The timing workloads still use one render pass.

### Reproduce

Use a graphical login. Disable Metal validation for timing. Run from the root. The static run writes fixture data into tools/reference. The reference executable consumes these files and writes BGRA captures. The Homebrew build may emit a deployment-target warning.

```sh
(cd tools/reference && blood build reference.main --release -o /tmp/bloodray-native)
/tmp/bloodray-metal --recording
/tmp/bloodray-metal --pace
/tmp/bloodray-metal --city --pace
/usr/bin/time -l /tmp/bloodray-metal --bench
for n in 1 2 3 4 5; do
    if (( n % 2 == 0 )); then (cd tools/reference && /tmp/bloodray-native --bench); fi
    /tmp/bloodray-metal --bench --precomputed
    if (( n % 2 == 1 )); then (cd tools/reference && /tmp/bloodray-native --bench); fi
    /tmp/bloodray-metal --compare-native
done
```

## Open qualification work

The window uses one pass per drawable. Offscreen recordings support multiple passes on one color target. A pass can end with one indexed grid. The synchronous framebuffer API supports target switches. Asynchronous target chaining, arbitrary mesh instances, additional texture samplers, general shader resource layouts and full diagnostics remain open. The renderer groups resources under one linear owner. A retained queue identity protects prepared frames. A multi-resource slot registry, pipeline cache across owners, live resource telemetry and independent mesh unload operations remain open. The direct control isolates submission overhead within the same executable. A standalone control and broader device and failure testing remain to be done. Keep other production GPU backends deferred.

## Storage and compute profiles

The pinned macOS ARM64 build reports rlgl version 3. Its compute program and storage allocations returned handle zero. A sequence of writes, binds, copies, dispatch, readback and release left the destination unchanged and produced no GL error. An invalid GLSL vertex stage produced program zero. Blood tests check the corresponding failure with an invalid typed vertex stage. The two shader languages have different inputs.

Use `Profile(false)` for the reference behavior. An inner `Profile(true)` enables the storage operations for that scope. The profile gates the raylib-style calls. Returning to compatibility mode hides enhanced handles and suppresses mutations. Switching back preserves their contents. `ShaderLibrary` owns the typed stages and linked programs. Use `rlSetShader` to bind a linked graphics program to subsequent draws. See the [material comparison](graphics.md#recording-shaders-and-textures).

`MemoryStorage` executes scalar instructions in the headless interpreter. The macOS `MetalStorage(renderer)` layer owns shared Metal buffers, translates scalar operations into MSL and caches the most recent pipeline. A `BufferKernel` applies its sequence of operations to one float per invocation, using a flattened three-dimensional grid. Dispatch waits for completion before CPU reads. This path favors deterministic synchronization. The existing scene renderer still uses its separate in-flight command buffers.

Regenerate the capability checks with the following command.

```sh
(cd tools/reference && blood run -- --capabilities) | diff -u src/profile_reference_tests.blood -
```

The release `--verify` run also compares twelve allocation and dispatch cycles with the interpreter. It tests invalid ranges, stale handles, profile switching and cleanup when the scope ends.

## Raster state comparison

Each geometry batch retains a [raster state](../src/raster.blood) snapshot. Adjacent geometry merges only when the transform, primitive type and state agree. The software and Metal backends resolve lower-left framebuffer coordinates inside the destination pass. The high-level scissor API takes top-left coordinates. Stereo submission emits a separate transform and viewport for each eye.

The [state scene](../examples/scenes/src/raster.blood) changes viewport, depth testing, depth writes, scissor and face culling. It switches from mono to stereo and back before a final clipped quad. The isolated raylib generator explicitly flushes between state changes. Blood records the scene in eight batches. The scene test checks all 512 pixels against the reference rows. Metal validation compares all four channels against software without edge tolerance for this scene.

```sh
(cd tools/reference && blood run -- --raster-state) | diff -u examples/scenes/src/raster_reference_tests.blood -
blood test --release
MTL_DEBUG_LAYER=1 blood run mac.main --release -- --verify
```

## Blending and color writes

The [blend scene](../examples/scenes/src/raster.blood) draws 16 strips over a translucent background. It checks all eight modes, separate RGB and alpha equations, disabling blending, write masks, custom factor changes and a return to alpha blending. The reference test checks every RGBA channel across all 512 pixels. Metal runs the scene twice to exercise pipeline reuse.

Use `BeginBlendMode` and `EndBlendMode` for scoped shape draws. For explicit geometry, use `RasterState.blend`. The rlgl alpha mode weights source alpha by itself. Direct image drawing keeps the existing straight-alpha compositing rule. Each Metal renderer caches up to 128 pipeline variants keyed by the effective factors, operations and write mask. The cache resets on overflow and is released with the renderer.

```sh
(cd tools/reference && blood run -- --blend-state) | diff -u examples/scenes/src/blend_reference_tests.blood -
```

## Texture storage

[TexturePool](../src/textures.blood) owns the bytes of each level and face. The scoped API uses `provide { TextureLibrary }`. A zero-length input requests cleared storage. Supplied data must cover the entire chain, ordered by mip level and then by cubemap face. IDs are local to a pool. Unloading clears all bindings and retires the ID. Data returned by readback is an independent copy.

The macOS profile reports mappings for 13 uncompressed formats and four DXT formats. Unsupported compressed formats have names and compatibility sizes but cannot be allocated. Actual DXT allocations round up to whole blocks. Automatic mip generation currently handles uncompressed 2D color textures. Compressed textures and cubemaps take supplied levels.

[Renderer.upload](../platforms/macos/src/textures.blood) creates an independently owned Metal snapshot. Re-upload after editing the source pool. Depth attachments use private storage. Color readback supports individual mip levels and faces. Metal BC uploads require device support and block-aligned base dimensions. The verification run checks the uploaded bytes after the original texture has been released.

```sh
(cd tools/reference && blood run -- --textures) | diff -u src/texture_reference_tests.blood -
blood test --release
MTL_DEBUG_LAYER=1 blood run mac.main --release -- --verify
```

The native fixture covers format metadata, allocation sizes, the default ID and a partial update followed by mip generation and base-level readback. Metal mip payloads are compared with Blood storage. Immediate draws can sample the bound 2D texture. Enhanced image binding records access and format. The current compute kernels operate on storage buffers.

## Vertex arrays

[VertexPool](../src/vertex_arrays.blood) stores byte buffers, attribute layouts and per-array element bindings. Use `VertexLibrary` for the scoped API. Updates use byte offsets. Indexed draws use 16-bit element offsets. An empty index slice selects the bound element buffer. Invalid ranges reject the whole draw. The compatibility profile ignores legacy client pointers, as observed in the reference scene. The enhanced profile copies legacy client data into array-owned buffers.

The [vertex comparison](../examples/scenes/src/vertices.blood) uses interleaved positions and normalized colors, an updated index buffer, a constant attribute and two instanced draws. All four draws survive resource teardown before playback. Metal uses hardware instancing for a shared position stream with per-instance colors. Each group of up to 256 colors fits in 4 KiB of inline vertex data. Other array draws currently expand to ordered triangles during recording. The default array path consumes position and color. Additional attributes can be queried from the layout.

```sh
(cd tools/reference && blood run -- --vertex-state) | diff -u examples/scenes/src/vertex_reference_tests.blood -
```

## Framebuffer targets

Use `Record(r)` and `Targets(r,width,height)` with the same recorder, a texture library and matrix state. Provide `MetalPass(renderer)` on macOS or `SoftwarePass` for headless tests. A target change, clear or readback flushes pending geometry. Call `rlDrawRenderBatchActive()` to flush before directly inspecting an attached texture. Screen readback returns opaque RGBA in top-down order. Texture storage retains alpha and starts at the bottom. Unloading a framebuffer releases its depth attachment and leaves color textures with the caller.

The [target comparison](../examples/scenes/src/targets.blood) uses scissored and masked clears, draws geometry, changes just the draw binding and mirrors the source into a second texture. The native run also verifies that the macOS reference leaves the copy destination and framebuffer width unchanged for the software-only copy and resize calls. Enhanced mode implements both operations. Another test switches away and back before drawing farther geometry and checks the retained depth.

```sh
(cd tools/reference && blood run -- --framebuffer) | diff -u examples/scenes/src/target_reference.blood -
```

The compatibility pass synchronizes color and depth through host memory at flush boundaries. Geometry renders on Metal. Clears and blits use shared Blood operations. Use prepared Metal passes for asynchronous submissions. The compatibility path currently composites through RGBA8 and uses the first color output for geometry. Multiple draw buffers receive clears and blits. Stencil attachments and depth-only targets remain unsupported.

## Polygon modes

The [polygon scene](../examples/scenes/src/polygon.blood) compares wire, point, line and restored fill coverage against 1,024 reference pixels. On the tested Mac the point size stays at one after requesting five, and a line width of three produces GL error 1281 while the width stays at one. The compatibility profile records this rejection and preserves the width. Metal uses native triangle fill mode and point primitives. Immediate horizontal edges at exact sample centers receive a subpixel correction for GL edge ownership.

With enhancements enabled, larger point sizes and extruded strokes are available. The smooth stroke path interpolates alpha across a one-pixel feather. Metal verification compares those strokes and larger points with the headless renderer separately. Exact coverage for arbitrary sloped or clipped lines remains unqualified.

```sh
(cd tools/reference && blood run -- --polygon) | diff -u examples/scenes/src/polygon_reference_tests.blood -
```

## Render batches and extension lookup

Use the [batch API](../src/batches.blood) with the same recorder and target services as framebuffer draws. Initialization resets the matrix stacks, screen and batch registry. Closing flushes and retires the registry. Independently scoped texture and shader libraries retain their own lifetimes. A batch ID of zero selects the default batch. Switching batches flushes the prior one. Limit checks count input vertices, so a quad uses four even though the backend emits six triangle vertices. Explicit batches share the recorder and track logical buffer rotation. The Metal queue manages its own in-flight allocations.

`rlLoadExtensions` accepts a Blood resolver and an explicit list of names to resolve. Missing procedures return zero. A Metal application does not have an implicit GL loader. The isolated fixture probes successful and missing lookups under raylib. The Blood test exercises a supplied resolver for those same names. It also checks the default batch boundary, custom slot advancement and the 32 default shader location entries.

```sh
(cd tools/reference && blood run -- --bindings) | diff -u src/binding_reference_tests.blood -
```


## Resident mesh submission

Run a release build with `--bench-resident-mesh` on macOS. It renders 64 instances of an indexed cube into a 640 × 480 offscreen target. Both paths share the same GPU buffers, render target and shader pipeline. The direct Metal control uses prepacked model matrices. The bloodray path uses the indexed encoder and packs the matrices as part of submission. Mesh upload, frame recording, window presentation and animation are outside this measurement.

Both paths warm up for 180 frames and their readback matches byte for byte. Nine alternating pairs measure 180 frames per path with one command buffer in flight. On an Apple M4 Pro with macOS 27.4 (26D5036l) and Blood 0.0.26, the median of pair medians was 8.33 µs for direct CPU submission and 10.04 µs for bloodray. The measured gap was about 1.71 µs for this workload. The corresponding GPU medians were 49.63 µs and 45.50 µs. GPU timings varied between runs, so this sample does not establish a GPU speed advantage. See the [recorded samples](benchmarks/resident-mesh.csv).

`--bench-resident-skin` uses the same frame size, timing protocol and hardware. It adds a compute pass for 36 vertices influenced by two bones, then draws 64 instances of the skinned output. Both paths use the same uploaded source, palette and preallocated output buffers. The warmup readbacks match byte for byte. Median CPU submission was 10.67 µs for direct Metal and 13.42 µs for bloodray. GPU medians were 73.67 µs and 73.25 µs. The test measures submission overhead with a prepared pose. It does not include bind-buffer uploads, animation blending or the creation of pose revisions. See the [recorded skinned samples](benchmarks/resident-skin.csv).
