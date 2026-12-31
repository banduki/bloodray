# Development guide

Implement behavior independently in Blood. Keep C and third-party native middleware out of bloodray. Put native OS calls in platform packages. Use the Blood browser host on the web. Document missing toolchain features instead of introducing handwritten adapters.

## Test a change

Run these commands from the root with Blood 0.0.26.

```sh
blood check
blood lint
blood test
blood test --release
blood run coverage.main
blood run portable.main
blood run sunset.main
```

The original 640 × 400 sunset TGA has SHA-256 `b7102e61334b1a821ca63d15ca277a8b40b53b15603bcf9b4578f651b6c9f45f`. Check intentional visual differences before updating it.

On macOS with a graphical login, GPU and audio device, also run

```sh
blood run mac.main -- --smoke
blood run mac.main -- --city --smoke
MTL_DEBUG_LAYER=1 blood run mac.main -- --verify
blood run glprobe.main
blood run mac.main -- --audio-probe
```

The two smoke runs exercise window presentation and reopening. The validation run checks Metal output and resource lifetime. The standalone OpenGL probe checks two framebuffer pixels. The audio probe plays a silent PCM buffer and waits up to two seconds for its callback. Each exits zero on success. See the [Metal qualification guide](docs/metal.md) for release benchmarks and comparison captures.

## Reproduce fixtures

Only [tools/reference](tools/reference) links raylib. It has a separate workspace. The checked-in fixtures came from Homebrew raylib 6.2.0 on macOS ARM64. The local installation targets macOS 27 and may produce a deployment target warning. Check the header hashes before regenerating.

```sh
root="$PWD"
(cd /opt/homebrew/include && shasum -a 256 -c "$root/compat/headers.sha256")
capture=$(mktemp)
(cd tools/reference && blood run) > "$capture" && diff -u src/reference_tests.blood "$capture"
```

Review changes before accepting a capture. Keep generated output outside both workspaces until then. Integer and pixel comparisons are exact. For floats the allowed error is one millionth times the larger of one and the absolute reference value. Record a rationale for any new tolerance. Add edge cases in separate test files so regeneration does not erase them.

## Portability probes

```sh
blood build portable.main --target wasm32-unknown -o /tmp/bloodray.wasm
blood build mobile --emit staticlib --target ios-arm64 -o /tmp/libbloodray.a
blood build mobile --emit staticlib --target ios-sim-arm64 -o /tmp/libbloodray-sim.a
```

The Wasm build requires wasm-ld on PATH. The mobile libraries export a sample pixel function for a host to call. These probes do not establish window or device support.

Licensing is pending. Resolve it before soliciting external contributions or publishing a release.

The scene comparison uses a separate run-length encoded fixture. From the repository root run

```sh
scene=$(mktemp)
(cd tools/reference && blood run -- --sunset) > "$scene" && diff -u examples/scenes/src/reference_tests.blood "$scene"
```

The image fixture checks every pixel. The canvas comparison checks scoped rendering against explicit drawing independently. The reference uses the integer circle rules of ImageDrawCircle, while the original canvas uses continuous circle geometry.

## Core service fixtures

After checking the four header hashes, run the following from the workspace root. The file capture creates its own temporary directory under tools/reference. The generated tests run against Blood's in-memory filesystem.

```sh
(cd tools/reference && blood run -- --data) | diff -u src/data_reference_tests.blood -
(cd tools/reference && blood run -- --paths) | diff -u src/path_reference_tests.blood -
(cd tools/reference && blood run -- --files) | diff -u src/file_reference_tests.blood -
```

The digest fixtures compare every numeric word exactly, including inputs around a 64-byte block boundary. Path strings, binary file contents and byte offsets use exact comparisons. The macOS profile is the only native reference tested here.

The camera generator uses a synthetic mouse wheel and zero frame duration for all five automatic modes. It also captures three successive manual updates, including pitch clamping. Nonzero frame durations use controlled inputs in Blood tests. The floating-point tolerance remains one part per million with a scale floor of one.

```sh
(cd tools/reference && blood run -- --controllers) | diff -u src/controller_reference_tests.blood -
(cd tools/reference && blood run -- --mouse) | diff -u src/mouse_reference_tests.blood -
```

Use `RandomStream.new(seed)` or `provide { RandomScope(seed) }` for reproducible simulation. The sequence API follows the reference's first-endpoint convention even for reversed ranges. Invalid counts return `.None` without advancing the stream. The scalar API normalizes reversed bounds.

```sh
(cd tools/reference && blood run -- --random) | diff -u src/random_reference_tests.blood -
(cd tools/reference && blood run -- --compression) | diff -u src/compression_reference_tests.blood -
(cd tools/reference && blood run -- --directories) | diff -u src/directories_reference_tests.blood -
```

Compression compares decoded content. The generator checks Blood's exact raw DEFLATE stream with native raylib, then saves the accepted stream and a raylib-generated stream. A Blood encoder change requires rechecking the new stream with raylib. The default decode limit is 64 MiB. Use `decompress_bounded` to select a smaller cap.

## Phase 4 exit checks

Run the main fixture and core service comparisons above, then check the additional captures. The reference executable runs in its own process and restores its working directory before removing its scratch tree.

```sh
(cd tools/reference && blood run -- --edges) | diff -u src/core_edge_tests.blood -
(cd tools/reference && blood run -- --runtime) | diff -u src/runtime_reference_tests.blood -
(cd tools/reference && blood run -- --process) | diff -u src/process_reference_tests.blood -
BLOOD_NO_VERDICT_CACHE=1 blood test
BLOOD_NO_VERDICT_CACHE=1 blood test --release
d=$(mktemp -d)
blood build mac.main --release -o "$d/bloodray"
"$d/bloodray" --paths
"$d/bloodray" --timing
(cd tools/reference && blood run --release -- --timing)
```

The edge capture checks transform order, a singular inverse, zero-length normalization and gamepad camera rotation through automation. A separate test checks stick thresholds and disconnect. The macOS host reads the first extended gamepad while focused. Physical hardware remains to be qualified.

The runtime capture checks zero initialization, resize prefix preservation and callback order across threshold changes. The process capture compares the exported data declaration by CRC32 after excluding the banner. The macOS probe checks the working directory by file identity to allow path aliases. A reserved DEFLATE block yields no native payload and maps to `.None`.

For timing, run on an idle machine. Each probe waits 5 ms, warms up for 45 frames and measures 30 frames at a target of 60 Hz. Both require 490–540 ms elapsed, 55–62 reported FPS and less than 5 ms disagreement with summed frame times. The native harness uses a hidden window. The Blood probe isolates the frame clock. This checks pacing only. See [Metal benchmarks](docs/metal.md) for rendering performance.

## Phase 5 exit checks

Run the debug and release suites and both native smoke commands above. Compare the input and event-file captures in the isolated reference workspace.

```sh
(cd tools/reference && blood run -- --input) | diff -u src/input_reference_tests.blood -
(cd tools/reference && blood run -- --events) | diff -u src/automation_reference_tests.blood -
(cd tools/reference && blood run -- --input --displays)
```

The display command reports machine-dependent measurements for comparison with the smoke output. The input fixture assumes the reference US keyboard layout. The event-file capture uses a private scratch directory. The [window and input report](docs/input.md) lists the native checks and hardware still awaiting qualification.

## Phase 6 and 7 exit checks

Read the [macOS graphics report](docs/graphics.md) for the scope of each comparison. Run the following from the workspace root on an Apple silicon Mac with the pinned raylib headers and reference library installed. The production build uses only Blood and native system APIs. The media probe opens a hidden window and initializes the audio device without starting playback. The inventory checks the pinned Homebrew library, including private decoder symbols.

```sh
set -eo pipefail
root="$PWD"
(cd /opt/homebrew/include && shasum -a 256 -c "$root/compat/headers.sha256")
(cd tools/reference && blood run -- --capabilities) | diff -q src/profile_reference_tests.blood -
(cd tools/reference && blood run -- --raster-state) | diff -q examples/scenes/src/raster_reference_tests.blood -
(cd tools/reference && blood run -- --blend-state) | diff -q examples/scenes/src/blend_reference_tests.blood -
(cd tools/reference && blood run -- --textures) | diff -q src/texture_reference_tests.blood -
(cd tools/reference && blood run -- --vertex-state) | diff -q examples/scenes/src/vertex_reference_tests.blood -
(cd tools/reference && blood run -- --framebuffer) | diff -q examples/scenes/src/target_reference.blood -
(cd tools/reference && blood run -- --polygon) | diff -q examples/scenes/src/polygon_reference_tests.blood -
(cd tools/reference && blood run -- --bindings) | diff -q src/binding_reference_tests.blood -
(cd tools/reference && blood run -- --materials) | diff -q examples/scenes/src/material_reference_tests.blood -
(cd tools/reference && blood run -- --sprites) | diff -q examples/scenes/src/sprite_reference_tests.blood -
(cd tools/reference && blood run -- --gradients) | diff -q src/gradient_reference_tests.blood -
(cd tools/reference && blood run -- --noise) | diff -q src/noise_reference_tests.blood -
(cd tools/reference && blood run -- --codecs) | diff -q src/codec_reference_tests.blood -
(cd tools/reference && blood run -- --inventory) | diff -q compat/formats.tsv -
(cd tools/reference && blood run -- --media) | diff -q compat/media.tsv -
(cd tools/reference && blood run -- --fonts) | diff -q src/font_reference_tests.blood -
(cd tools/reference && blood run -- --outlines) | diff -q src/outline_reference_tests.blood -
(cd tools/reference && blood run -- --mesh) | diff -q src/mesh_reference_tests.blood -
(cd tools/reference && blood run -- --curved-mesh) | diff -q src/curved_reference_tests.blood -
(cd tools/reference && blood run -- --periodic-mesh) | diff -q src/periodic_reference_tests.blood -
(cd tools/reference && blood run -- --map-mesh) | diff -q src/map_reference_tests.blood -
(cd tools/reference && blood run -- --vox) | diff -q src/vox_reference_tests.blood -
(cd tools/reference && blood run -- --iqm) | diff -q src/iqm_reference_tests.blood -
(cd tools/reference && blood run -- --iqm-animation) | diff -q src/iqm_animation_reference_tests.blood -
(cd tools/reference && blood run -- --models) | diff -q src/model_reference_tests.blood -
(cd tools/reference && blood run -- --obj) | diff -q src/obj_reference_tests.blood -
(cd tools/reference && blood run -- --gltf) | diff -q src/gltf_reference_tests.blood -
(cd tools/reference && blood run -- --animation) | diff -q src/animation_reference_tests.blood -
(cd tools/reference && blood run -- --animation-file) | diff -q src/gltf_animation_reference_tests.blood -
(cd tools/reference && blood run -- --text) | diff -q src/text_reference_tests.blood -
blood check
BLOOD_NO_VERDICT_CACHE=1 blood test
BLOOD_NO_VERDICT_CACHE=1 blood test --release
blood run coverage.main
blood run portable.main
d=$(mktemp -d)
blood build mac.main --release -o "$d/bloodray"
export MTL_DEBUG_LAYER=1
"$d/bloodray" --verify
"$d/bloodray" --smoke
"$d/bloodray" --city --smoke
otool -L "$d/bloodray"
```

The two negative runs `--test-no-device` and `--test-invalid-grid` should exit with codes 10 and 11. Run the [benchmark comparison](docs/metal.md#release-measurements) separately with Metal validation disabled for timing. Fixture changes require inspection of both the native capture and Blood replay.
