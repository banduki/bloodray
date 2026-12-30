# Progress against the twelve-phase plan

Phase 3 now has native 2D and 3D Metal presentation. The [Metal report](metal.md) covers the renderer, validation and timing runs. Production coverage counts 443 shared names and 241 names with reference samples. Moving 68 OpenGL declarations to development tooling removed them from production coverage. Work on other production GPU backends remains deferred.

| Phase | Evidence so far | Work still open |
| --- | --- | --- |
| 1. Baseline | Renamed package and workspace. Captured 940 unique signatures and four header hashes. Original sunset bytes preserved. | Map types, aliases, ownership and callbacks across all modules. |
| 2. Reference harness | Isolated Blood generator. Two captures matched. A deliberately incorrect fixture failed in a temporary copy. | Extend beyond representative inputs, with error and lifecycle cases. |
| 3. macOS architecture | AppKit frame loop, scoped and explicit drawing, Metal texture readback, GLSL triangle readback, silent audio callback and controller enumeration. | Broader device input checks and failure recovery. Both Blood canvas paths agree. The 640 × 400 image variant matches the reference pixel for pixel. |
| 4. Math and core | At least one recorded case for each of 146 raymath and 12 rcamera names. Base64, four checksums, eight path operations and 22 file and directory operations have reference samples. Callback overrides and owned results have Blood tests. Both raylib.h camera controllers have reference captures. Frame pacing has deterministic clock tests and native smoke coverage. Seeded sequences and bidirectional raw DEFLATE have reference captures. | Wider numeric and degenerate cases, native timing comparisons, logging, allocation contracts and controller input from gamepads. |
| 5. Input and windows | Physical keys, modifier transitions, Unicode key events, focus changes and native polling. Replayed mouse position, scale, offset and delta match reference samples. | Input method composition, physical device checks, monitors, gamepads, automation and gestures. |
| 6. Graphics | Portable matrix stacks, ordered batches, Metal compute and indexed instancing. | Complete immediate mode, arbitrary passes, texture formats and shader bindings. Basic immediate lines, triangles and quads now render in software. |
| 7. 2D | CPU shapes, color transforms, image manipulation and TGA output. | Reference raster coverage, texture sampling, fonts and codecs. |
| 8. 3D | Projection, picking, collision, clipping, software depth testing and basic 3D primitives. | Mesh rendering, materials, model import and animation. |
| 9. Audio | Silent AudioToolbox output callback verified. | Public audio API, codecs, mixing and streaming. |
| 10. macOS qualification | Pending. | All 940 functions need evidence against the target profile. |
| 11. Other targets | Portable WebAssembly entry returned zero. iOS device and simulator static library probes built. Compiler IR generated for Linux, Windows and Android. | Native execution and host backends. Cross-linking needs Linux target libraries, Windows SDK libraries and the Android NDK. |
| 12. Release | Local examples, developer notes and coverage report. | License selection, asset review, clean installation and qualification. |

## Interpreting coverage

Run `blood run coverage.main` from the root to regenerate [coverage.tsv](../compat/coverage.tsv). It joins public declarations to [api.tsv](../compat/api.tsv) by name. The file path distinguishes shared declarations from macOS-specific functions. A shared declaration may require a platform service.

A fixture records at least one macOS ARM64 comparison against raylib 6.2. Run the tests to see whether it passes. Untested means the report has no reference evidence for that target. Neither a name nor a sample is a full parity verdict. Keep verified unsupported behavior distinct from blocked or missing implementations when qualifying targets.
