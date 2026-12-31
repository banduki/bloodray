# Progress against the twelve-phase plan

Phase 3 now has native 2D and 3D Metal presentation. The [Metal report](metal.md) covers the renderer, validation and timing runs. Production coverage counts 856 shared names and 313 names with reference samples. Moving 68 OpenGL declarations to development tooling removed them from production coverage. Work on other production GPU backends remains deferred.

| Phase | Evidence so far | Work still open |
| --- | --- | --- |
| 1. Baseline | Renamed package and workspace. Captured 940 unique signatures and four header hashes. Original sunset bytes preserved. | Map types, aliases, ownership and callbacks across all modules. |
| 2. Reference harness | Isolated Blood generator. Two captures matched. A deliberately incorrect fixture failed in a temporary copy. | Extend beyond representative inputs, with error and lifecycle cases. |
| 3. macOS architecture | AppKit frame loop, scoped and explicit drawing, Metal texture readback, GLSL triangle readback, silent audio callback and controller enumeration. | Broader device input checks and failure recovery. Both Blood canvas paths agree. The 640 × 400 image variant matches the reference pixel for pixel. |
| 4. Math and core | **Exit checks passed on macOS ARM64.** All 146 raymath and 12 rcamera names have native fixtures. Both raylib.h camera controllers have separate comparisons. The [core checks](../CONTRIBUTING.md#phase-4-exit-checks) cover transforms, degenerate inputs, clock pacing, seeded draws, files, paths, invalid data, checksums, allocation and callback order. | Cross-platform qualification and exhaustive parity remain open. |
| 5. Input and windows | **Exit checks passed on available macOS ARM64 hardware.** [Window and input report](input.md) covers AppKit and Metal lifecycle checks, Retina sizing, clipboard, drops, controller polling, gestures and frame-by-frame replay. | One display and no physical gamepad were present. Multi-display transitions, physical controller hot-plug and live touch gestures remain untested. See the report for compatibility limits. |
| 6. Graphics | **Exit checks passed on macOS ARM64.** The [Phase 6 report](graphics.md) accounts for all 163 rlgl names and the comparisons for graphics state, shader failure, resource reuse, unsupported capabilities and enhancement switching. | See [qualification limits](graphics.md#qualification-limits) for sampler, shader, framebuffer and hardware coverage. |
| 7. 2D | **Exit checks passed on macOS ARM64.** [2D report](graphics.md#phase-7-exit-checks) covers 75 shape, 125 texture and 59 text functions, rendering checks, codecs, glyph metrics and the format inventory. | Default glyph designs, filtering, subpixel coverage and codec variants have [known limits](graphics.md#phase-7-qualification-limits). |
| 8. 3D | 3D circle, sphere, cylinder, capsule and billboard drawing, mesh bounds, tangent generation, picking, procedural meshes, model drawing, initial OBJ/MTL, glTF/GLB, VOX, IQM and binary M3D loading, CPU skeletal pose blending, initial glTF and M3D skin and animation import, and explicit Metal mesh and GPU skin resources. Resident and skinned meshes can be mixed with ordinary desktop draws. Model scenes match software rendering under Metal validation. | Raylib-style mesh upload and update integration, remaining generators, complete material and format support, broader animation formats, performance qualification and compatibility comparisons. |
| 9. Audio | Silent AudioToolbox output callback verified. | Public audio API, codecs, mixing and streaming. |
| 10. macOS qualification | Pending. | All 940 functions need evidence against the target profile. |
| 11. Other targets | Portable WebAssembly entry returned zero. iOS device and simulator static library probes built. Compiler IR generated for Linux, Windows and Android. | Native execution and host backends. Cross-linking needs Linux target libraries, Windows SDK libraries and the Android NDK. |
| 12. Release | Local examples, developer notes and coverage report. | License selection, asset review, clean installation and qualification. |

## Interpreting coverage

Run `blood run coverage.main` from the root to regenerate [coverage.tsv](../compat/coverage.tsv). It joins public declarations to [api.tsv](../compat/api.tsv) by name. The file path distinguishes shared declarations from macOS-specific functions. A shared declaration may require a platform service.

A fixture records at least one macOS ARM64 comparison against raylib 6.2. Run the tests to see whether it passes. Untested means the report has no reference evidence for that target. Neither a name nor a sample is a full parity verdict. Keep verified unsupported behavior distinct from blocked or missing implementations when qualifying targets.
