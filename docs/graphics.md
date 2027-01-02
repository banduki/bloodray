# Phase 6 graphics checks on Apple silicon

The macOS ARM64 milestone accounts for all 163 names from the pinned raylib 6.2 rlgl header. The production app uses Blood and native Metal. The isolated reference executable links raylib. Headless tests use the software renderer.

The [inventory](../compat/api.tsv) records signatures. The [coverage report](../compat/coverage.tsv) maps names to implementations. Running `blood run coverage.main` fails if any rlgl name loses its implementation. Named functions and individually sampled fixtures are counted separately. The scene tests exercise multiple functions together.

## Inventory and evidence

| Area | Names | Implementation and checks |
| --- | ---: | --- |
| Matrices, clip planes, stereo and dimensions | 29 | [Matrix state](../src/rlgl.blood), [frustum and transform tests](../src/material_tests.blood), [stereo scene](../examples/scenes/src/raster.blood) |
| Immediate primitives and vertex colors | 8 | [Primitives](../src/primitives.blood) and [raster reference](../examples/scenes/src/raster_reference_tests.blood) |
| Viewport, depth, culling and scissor | 11 | [Raster state](../src/raster.blood) and [nested scopes](../src/raster_tests.blood) |
| Blending and write masks | 6 | [Blend equations](../src/blend.blood) and [16 reference strips](../examples/scenes/src/blend_reference_tests.blood) |
| Wireframe, points and lines | 10 | [Polygon state](../src/polygon.blood) and [profile switching](../examples/scenes/src/polygon.blood) |
| Vertex arrays, buffers, attributes and instances | 24 | [Vertex input](../src/vertex_arrays.blood), [array scene](../examples/scenes/src/vertices.blood), [stale handles](../src/vertex_array_tests.blood) |
| Lifecycle, extensions and batch selection | 9 | [Batches](../src/batches.blood) and [limit and reset tests](../src/batch_tests.blood) |
| Framebuffers, clears, active batch submission, readback and diagnostics | 17 | [Targets](../src/framebuffers.blood), [Metal transfer](../platforms/macos/src/targets.blood), [target scenes](../examples/scenes/src/targets.blood) |
| Texture formats and resource management | 18 | [Formats](../src/formats.blood), [storage](../src/textures.blood), [native texture tests](../platforms/macos/src/textures.blood) |
| Texture coordinates, normals, texture selection, unit quad and cube | 5 | [Materials](../src/material.blood) and [sampled geometry](../examples/scenes/src/material.blood) |
| Program lifecycle and dispatch | 10 | [Programs](../src/programs.blood) and [invalid stages and dispatch](../src/storage_tests.blood) |
| Shader locations, binding and uniforms | 8 | [Uniforms](../src/uniforms.blood), [default locations](../src/binding_reference_tests.blood) and [matrix arrays](../src/material_tests.blood) |
| Profile version and storage buffers | 8 | [Storage](../src/storage.blood), [reference results](../src/profile_reference_tests.blood) and [Metal storage](../platforms/macos/src/storage.blood) |
| **Total** | **163** | **Shared Blood declarations** |

## Recording shaders and textures

The [material scene](../examples/scenes/src/material.blood) shows the scoped API. Use `Matrices` and `Record` with `TextureLibrary` and `ShaderLibrary`. Load typed vertex and fragment stages, select the linked program with `rlSetShader`, then update uniforms by location. Use `rlSetTexture` for immediate geometry or `rlSetUniformSampler` for the program sampler. Explicit APIs include `Frame.bind`, `Frame.geometry_state`, `TexturePool` and `VertexPool`.

Batches capture shader operations, transforms and texels. The [native comparison](../tools/reference/src/material.blood) draws a texture, destroys it, creates and patches a replacement, then changes the shader, sampler, tint and transform. A failed shader load precedes the final cube. Raylib rejects an invalid GLSL stage. Blood rejects a nonfinite typed stage. The previously selected program remains usable. All 512 pixels agree across reference, replay and Metal. Metal compiles generated MSL and caches pipeline variants per renderer.

## Exit results

- The four baseline header hashes matched. All nine Phase 6 reference captures regenerated without differences. The workspace passed 366 tests in each of the uncached debug and release runs.
- Exact pixel checks cover raster transitions, blend modes, vertex arrays, polygon modes, shader changes and a mirrored framebuffer blit. Framebuffer tests check both the original alpha bytes and opaque screen readback. Depth survives changing targets and returning.
- The reference returned zero for unsupported compute programs and storage allocations. Attempted mutations left sentinel bytes unchanged. The [Metal profile checks](metal.md#storage-and-compute-profiles) exercise twelve enhanced allocation and dispatch cycles. Compatibility mode hides enhanced storage operations. The polygon test enters `RenderProfile(false)` from a larger point and line configuration, reproduces the reference scene, then verifies restoration.
- Metal API validation, both window smoke runs, missing-device handling and invalid-grid rejection passed. The two existing 800 × 540 mesh comparisons classified five and seven edge pixels respectively under their boundary rule. No other differences remained. All three native 1920 × 1080 comparisons matched exactly.
- The production executable linked only Apple frameworks and system libraries. The reference build produced a deployment-target warning because the Homebrew raylib library targets a newer macOS version than the reference executable. It ran successfully on this host.

## Performance check

Apple M4 Pro, 1920 × 1080 offscreen. Each value is the median FPS of five runs. The [static Metal measurements](benchmarks/static-phase6.csv) use the same precomputed instance data as the [raylib measurements](benchmarks/raylib-phase6.csv). [Compute measurements](benchmarks/compute-phase6.csv) run the tower calculations on the GPU. The direct control encodes the same Metal draws without traversing shared batches.

| Scene | Direct Metal, static | bloodray, static | raylib 6.2 | Direct Metal, compute | bloodray, compute |
| --- | ---: | ---: | ---: | ---: | ---: |
| Sunset | 17,811 | 17,057 | 11,314 | 17,566 | 17,244 |
| 121 towers | 15,900 | 16,140 | 11,261 | 15,076 | 14,442 |
| 10,000 towers | 12,086 | 11,729 | 4,245 | 11,171 | 11,150 |

Median static wall time relative to direct Metal changed by +4.42%, −1.49% and +3.04% respectively. Throughput exceeded raylib on these workloads. Timings exclude geometry preparation, uploads and readback. Adding UVs and normals expanded vertices from 20 to 40 bytes. The sunset now records 255,600 bytes in 78.666 µs median, compared with the [earlier measurement](metal.md#direct-metal-comparison) of 127,800 bytes in 41.792 µs. Reusing a prepared frame avoids repeating that work.

## Qualification limits

- These checks cover the macOS profile. Other platforms, exhaustive input combinations and binary ABI compatibility remain outside these checks.
- Typed programs expose the default MVP, diffuse color and 2D sampler interface plus scale, lift and normal displacement. Matrix arrays can supply per-instance transforms. Arbitrary GLSL, general resource layouts and additional sampler bindings remain open.
- Immediate UV sampling uses base-level 2D snapshots, including DXT1, DXT3 and DXT5 expanded in Blood. Compressed and cubemap resources have storage and readback tests. Automatic LOD for arbitrary geometry, full filtering parity and image compute kernels remain open.
- Compatibility target switches synchronize through host memory. Geometry uses the first RGBA8 color output. Multiple color clears and blits work. Stencil and depth-only targets remain unsupported. See [framebuffer details](metal.md#framebuffer-targets).
- Batch handles track capacity and logical buffer rotation over a shared recorder. Metal manages in-flight resources separately. Host procedure lookup requires an explicit resolver and a list of names. No GL context is created by bloodray.
- Exact coverage for arbitrary clipped lines, subpixel edges and all driver-dependent cases remains unqualified. See [reproduction commands](../CONTRIBUTING.md#phase-6-and-7-exit-checks).

## Phase 7 exit checks

The Apple silicon run passed all 424 workspace tests in both uncached debug and release builds. The four pinned header hashes matched. All 18 reference commands in the [reproduction instructions](../CONTRIBUTING.md#phase-6-and-7-exit-checks) reproduced their committed outputs. The coverage tool requires 75 shapes, 125 textures and 59 text functions. The project now has 804 of 940 function names and 297 individually named reference fixtures. Scene and property tests cover additional behavior.

Metal API validation reported zero mismatches for the new text, rotated sprite and mipmap scenes. Both window smoke tests passed. Missing-device and invalid-grid checks returned 10 and 11 respectively. The release executable linked Apple system libraries and frameworks only.

### Format inventory

The [format inventory](../compat/formats.tsv) checks extension strings and corresponding decoder evidence in the pinned Homebrew 6.2 library. The [media results](../compat/media.tsv) record separate runtime probes. All test inputs originate in this repository. The isolated reference package generates the following fixtures.

| Category | Inputs | Checks |
| --- | --- | --- |
| Images | PNG, BMP, QOI, DDS, GIF, raw pixels | Native encoded swatches, Blood encode/decode round trips, dimensions, alpha, truncation, CRC, animation disposal and raw header offsets |
| Fonts | TrueType, OpenType CFF, BMFont, sprite sheets | Original geometric outlines, hand-authored descriptor and colored key image, glyph advances, offsets, bounds, atlas packing and rendering |
| Models | OBJ with MTL, glTF, GLB, IQM, M3D, VOX | Original triangle or voxel, loaded by raylib in a hidden window. Each returned one mesh. The M3D bytes follow the [binary format specification](https://gitlab.com/bztsrc/model3d/blob/master/docs/m3d_format.md). |
| Audio | WAV, QOA, MP3, Ogg Vorbis, MOD | Original silent test packets and an empty tracker pattern. The probe checks decoded frame counts without playing audio. |

The model and audio checks establish the reference behavior for phases 8 and 9. They do not count as bloodray implementations of those loaders. The JPEG probe builds a neutral 8×8 baseline image, independently identified by macOS. Both reference input suffixes returned empty images. JPEG is excluded from this pinned image profile.

### Phase 7 qualification limits

Passing the exit checks establishes the tested cases. It does not establish pixel equality for every function. The built-in bitmap artwork differs from raylib. Coverage of CFF is limited to ordinary Type 2 fonts without CID-keyed dictionaries or CFF2. Font hinting and complex script shaping are outside the tested cases. Bitmap font descriptors currently use one page. The image filter, noise and codec limits below apply.

Scaled sprites select levels from the ratio of source to destination size. For trilinear filtering the two neighboring levels are sampled separately and blended in Metal or software. Three scale ratios are checked on Metal. Arbitrary transformed geometry still lacks derivative-based LOD and hardware anisotropy. Advanced sampling parity remains unverified.

## Phase 7 sprite comparison

The input in `tools/reference/src/sprites.blood` is an original 3×2 swatch of six RGBA colors. It uses no external artwork. The isolated raylib capture draws three sprites into a 32×24 render texture with clipping, a 27° rotation around a nonzero origin, alpha blending and negative source extents. The generated test compares every channel of all 768 pixels. Metal verification compares the same recorded scene with software replay after the source texture has been unloaded.

Use the same recorder for `Record` and `Targets`. Pair each successful `BeginTextureMode` with `EndTextureMode` before unloading the target. Screen images use top-down rows. Render texture storage uses bottom-up rows, so use a negative source height to display the texture upright. The nested target test checks this convention across two sizes. Shape textures capture their pixels and sampler when bound. Rebind after editing a texture.

The `--gradients` fixture uses synthetic black-to-white ramps at two sizes, four angles and two densities. The comparison allows one byte of difference per grayscale value for floating-point rounding. Pixel packing and unpacking use exact comparisons across formats 1–13. In this build, the public pixel setter leaves floating-point storage unchanged. The internal conversion and texture upload paths support float storage independently.

The CPU image tests include clipped and rotated blits, channel and palette extraction, convolution, blur, transparent edge resizing, dithering and non-square mip uploads. The filter tests currently check properties of the output. Exact filter equivalence with the native library remains unverified. Regenerate image mipmaps after changing base pixels.

The `--noise` capture compares all 36 grayscale samples for each of white noise and cellular noise with seed 42, plus a text byte image. Perlin noise uses a Blood lattice function with six octaves. Its tests verify continuity between offset tiles. The exact pattern may differ from raylib.

The `--text` capture uses synthetic strings and byte sequences. The two forward decoders have different error consumption rules. Raw decoder inputs are byte slices. Reverse decoding takes a prefix ending at the cursor. Encoding maps invalid Unicode scalars to a question mark. String helpers return owned Blood values. `TextFormat` takes a slice of typed `TextArg` values and supports common string, decimal, character, hexadecimal and floating-point conversions, width and precision. Full printf syntax remains unverified.

## Phase 7 image codecs

The isolated `--codecs` probe uses an original 3×2 two-color image. On the pinned macOS build it observed PNG memory export and PNG, BMP, QOI and raw file export. Blood tests decode the native PNG, BMP and QOI bytes. Raw data needs explicit dimensions, format and header length. Blood additionally offers BMP, QOI, TGA and raw memory output. TGA is output-only.

The PNG reader verifies chunk CRCs and bounds decompression by the expected scanline sizes. It supports the five scanline filters and Adam7 pass layout. The BMP reader handles uncompressed indexed and 24/32-bit images and standard BGRA masks. The QOI tests include index reuse, long runs, small differences and luma differences. The synthetic round-trip tests compare RGBA pixels and reject every truncated prefix of the test images.

The GIF89a test bytes and DDS blocks are hand-authored in `src/codec_tests.blood`. No external artwork is required. Use `Image.frame(index)` and `Image.frame_delay_ms(index)` for animated GIFs. DDS loads a single 2D base level and expands DXT1, DXT3, DXT5 or 24/32-bit RGB layouts. Embedded mip chains and DDS cubemap import remain open. The pinned loader rejected the baseline JPEG probe for both .jpg and .jpeg. A missing export in the probe does not establish whether raylib can read that format.

## Font layout and drawing

The default bitmap face uses original five-column artwork and 224 advance widths measured with the isolated `--fonts` probe. This is a replacement design. Lowercase letters use smaller capitals and most extended characters currently use the question mark design. The probe compares widths, fallback indices and text measurements including tabs, empty lines, Unicode fallback and line spacing. The Metal validation scene compares upright and rotated text against recorded software replay.

`TextureLibrary` owns the default font cache and line spacing. Both CPU and GPU text use the same layout. Pass a sprite sheet and separator color to `LoadFontFromImage`, or use a single-page BMFont text descriptor with its atlas in the same directory. `ExportFontAsCode` writes Blood source with an embedded PNG and glyph metrics. The tests use generated colored rectangles and an original in-memory descriptor.

The `--outlines` generator builds a minimal original sfnt in Blood. One glyph is a rectangle and a second references the first with translation. The test compares metrics from native raylib and checks raster coverage, malformed table lengths, cyclic components, bitmap thresholding and signed distances. The loader reads Unicode cmap formats 4 and 12, horizontal metrics, simple and composite glyf records, and short or long loca entries. Quadratic outlines are flattened and filled by winding number. The antialiasing path samples a 4×4 grid. TrueType-flavored OpenType files use the same reader. The OpenType CFF reader interprets Type 2 paths and subroutines, then passes flattened cubic curves to the same winding rasterizer. A second original fixture uses CFF paths for the two rectangles and checks the same native metrics.

## Phase 8 model rendering and validation

The macOS Phase 8 exit checks pass on Apple silicon. The scope is the [project plan](https://chatgpt.com/space/page_5f570f757124819182166cd8fe39184a) and its 73 model functions.

| Exit check | Evidence |
| --- | --- |
| Cover all 73 model functions | The [coverage report](../compat/coverage.tsv) lists all 73 functions with raylib 6.2 fixtures. `blood run coverage.main` checks the count. |
| Compare mesh data, bounds, poses, hits and rendered views | The portable suite runs the captured fixtures, including ordered wire endpoints, 3D and billboard readbacks, skinned normals, transformed bounds, repeated animation loads and nonplanar picking. `mac.main --verify` compares Metal scenes with the software reference. Wireframe line edges use the documented pixel tolerance. |
| Repeatedly load and unload scenes and check shared resources | `mac.main --resident-desktop` includes 128 mesh upload and unload cycles and 24 cycles of two imported model instances sharing a texture. The mesh pool returns to baseline after each cycle. The checks also verify frame replay after resource release. On the tested release binary, Metal API Validation passed and `leaks --atExit -- <binary> --resident-desktop` reported zero leaked bytes. |

The fixtures exercise representative inputs. Exact Metal line coverage, broader model-format variants, and compatibility skinning performance with dynamic uploads remain tracked gaps for full raylib parity. The direct Metal timings cover prepared indexed and skinned draws.

An original cube OBJ exported and reloaded through each implementation matches native vertex and triangle counts and bounds. `ExportMeshAsCode` writes Blood source for mesh geometry, both UV sets, colors, tangents, bone influences and animated arrays. Floating-point values currently use six decimal places, and uploaded GPU resources are not exported.

Native raylib full-image fixtures cover a triangle strip, cube, sphere, cylinder and axis-aligned wire cube. The software reference matches those captured cases. Metal hardware lines can place horizontal wire edges one pixel above the software/raylib reference; the real-window check currently allows only adjacent edge differences. Exact Metal line rasterization remains open.

`IsModelValid` follows the reference’s shallow structural check; drawing and importing separately reject malformed mesh-to-material mappings and empty geometry. Out-of-range animation blend values leave the current pose unchanged, as in the reference.

`UnloadMaterial` releases non-default texture handles in the active texture scope, once per handle. Previously recorded frames retain their texture snapshots. Animation arrays use Blood ownership, so `UnloadModelAnimations` consumes the entire vector. Native fixtures check material texture lifetime, animation reloads, and mesh export array lengths.

A generated cube renders through the model API. The 64×64 Metal validation scene matched software replay without mismatched pixels. The reference capture checks model validity and bounding boxes. An original OBJ triangle also compares positions, UVs and normals with raylib. The OBJ importer supports positive and negative indices, independent UV and normal indices, polygon fans, material groups and basic MTL colors, shininess and diffuse images. Relative diffuse paths resolve from the material file. The image is retained in the render program, without a compatibility texture handle. Specular, bump and displacement files are also exposed as Blood image maps. MTL map options are still unsupported. As in the native fixture, MTL dissolve does not change the imported diffuse color alpha.

Mesh drawing currently expands indexed triangles into a recorded vertex stream and applies object transformations on the CPU. Instanced draws share one recorded vertex stream and submit per-instance matrices with Metal instanced draws in groups of up to 64. A custom vertex stage that depends on normals still uses separate draws. Persistent Metal mesh buffers remain open. OBJ texture maps, richer MTL parameters and non-OBJ model loading remain open. The native capture test files contain generated geometry only.

## Initial glTF and GLB loading

The Blood glTF loader reads external local buffer files, base64 data URIs and GLB 2.0 binary chunks. Relative buffer and image URIs can name nested files and use percent encoding. It does not fetch network assets or resolve parent-directory URIs. The loader also supports sparse accessor overrides over dense or zero-filled bases and validates the patches before use. It validates buffer and accessor ranges, integer indices, node recursion and unsupported required extensions. Triangle primitives support positions, normals, tangents, two UV sets, vertex colors, indices, base-color factors, PNG textures and sampler settings. `Material.image_map` exposes imported normal, occlusion, emissive, metalness and roughness image data. The metalness and roughness images use the original blue and green channels respectively, as verified against raylib. The default renderer uses the albedo map. Normalized RGBA color and transformed tangent fixtures are compared with native raylib 6.2; the compatibility tangent transform includes translation as observed in the reference. Node transforms are baked into owned meshes. The reference probe generates a triangle locally and compares its vertex and index data with the pinned raylib build. A separate recorded scene verifies imported geometry against the Metal renderer.

This is an initial loader. Sparse accessors, triangle strips and fans, morph targets, multiple UV sets, texture coordinate transforms, advanced materials, nonlocal or nested URI paths and other extensions are not yet implemented. JPEG textures cannot be decoded by the current image loader. glTF transform and material behavior requires broader comparison, including nonuniform scale and multiple scene roots. Unsupported required extensions cause loading to fail.

## Initial skeletal animation

Models hold owned skeleton, bind-pose, current-pose and bone-matrix arrays. Meshes can provide four bone indices and weights per vertex. The CPU path interpolates fractional keyframes, blends two sampled poses, transforms positions and normals, and keeps the original mesh data intact. The update is transactional for malformed weights, indices or singular bind transforms. An original two-keyframe reference probe compares sampled and blended translations against raylib 6.2. A visible skinned triangle is also compared between software and Metal rendering.

The glTF importer now accepts one skin with up to 256 joints, four weights per vertex and inverse-bind matrices. glTF animation channels support linear, step and cubic interpolation and are sampled at 60 Hz. The reference animation probe compares an original translation channel at five frames. A generated skinned model and its imported animation are tested together. Multiple skins, animation formats beyond glTF and broader native comparisons remain open. For an uploaded mesh, animation stores the CPU-skinned pose for numerical access and software replay. The macOS renderer can compute the pose again on the GPU when drawing the current revision. `IsModelAnimationValid` follows raylib 6.2 by comparing bone counts; pose application separately checks array bounds and bind-pose data before updating.

The initial 3D primitive gallery covers circles, spheres, cylinders and capsules, including wireframe entry points. The gallery passes software-to-Metal comparison and its tests check finite coordinates, expected planes, degenerate axes and visible output. The implementations use the shared immediate renderer. Tessellation, winding, normals and wireframe equivalence to raylib are not yet comprehensively compared.

Direct mesh draws now apply the diffuse material color. A native raylib capture checks center pixels for `DrawMesh` and a tinted `DrawModel`, and the software test checks the same diffuse color for instancing. Metal validation compares colored, 65-instance resident meshes and GPU-skinned meshes with software replay. These checks cover uniform opaque colors; they do not establish complete material or shader parity.

Billboard entry points use the camera's right vector, the requested up vector and source texture rectangle. A recorded draw owns a texture snapshot, so unloading the original texture does not invalidate it. The primitive gallery includes a textured billboard in the Metal comparison. Direct native reference comparison for billboards remains open.

The heightmap generator expands each grid cell into two triangles and derives a flat normal per triangle. An original 3×2 image is compared against raylib positions, normals, UVs and vertex order. The initial VOX reader validates bounded `SIZE`, `XYZI` and `RGBA` chunks and removes internal faces. Original one-voxel and two-voxel files match captured raylib positions, normals, colors and indices. A separate visible voxel scene passes the software-to-Metal comparison.

The VOX reader currently groups geometry by volume, limits a mesh to 65,535 vertices, and does not apply MagicaVoxel scene graph transforms or material properties. Its captured fixtures use an explicit palette. Multi-volume layout, default palettes and scene graph behavior need additional native comparisons.

## Initial IQM loading

The IQM v2 reader checks file size, table ranges, vertex attribute types, mesh-local triangle indices, joint parents, frame channels and allocation limits before using them. It loads positions, UVs, normals, tangents, colors and four bone influences per vertex. Animation channels reconstruct poses and parent transforms from frame data. Original generated triangle and two-frame motion fixtures compare native mesh positions, winding and sampled translations. An additional generated file tests an IQM mesh and animation together with CPU skinning.

IQM texture and material resolution, alternate vertex encodings and broader animation comparisons remain open. The compatibility fixtures cover a single mesh and bone. These are open format-parity cases beyond the Phase 8 fixture gate.

The initial binary M3D importer reads triangle geometry, vertex colors, UVs and supplied or generated normals, with optional zlib compression and preview chunks. It supports the four coordinate widths and bounded indices. Two original triangle fixtures compare positions, colors, UVs and normals with native raylib 6.2, including the reference's smoothed normal calculation. It also reads skeletal hierarchies, up to eight source influences per vertex, sparse action keyframes and the reference's 17 ms animation sampling. Three original fixtures compare bone weights, parent transforms, translation and quaternion samples with raylib. The first four influences are retained and normalized as in the reference. A separate test loads and skins the animated model through the public APIs.

M3D scalar materials split geometry into material groups and support embedded or external PNG diffuse maps. Native captures compare material colors and values, group assignments, vertex color handling and decoded texture pixels. The diffuse image is held in the Blood rendering program; it is not yet exposed as a persistent GPU texture through the compatibility material map. Other texture map types, voxel and procedural geometry, mixed supplied and missing normals, and other unsupported triangle records are rejected. ASCII M3D, broader animated assets and full format compatibility remain open.

The cubic map generator builds floor and ceiling faces for black cells and exposed wall faces for white cells. A generated two-color map matches raylib's captured positions, normals, UVs and triangle order. Adjacent white blocks and non-map colors have separate tests.

The procedural cylinder and cone use eight height subdivisions, welded smooth side normals and separate caps. Four native reference cases compare every generated position, normal and UV at different sizes and slice counts. Their generated geometry also appears in the Metal primitive scene. Very small dimensions and zero-scale normal behavior need further qualification.

The torus and trefoil knot generators use a periodic parameter grid with welded normals. Two sizes and tessellations for each are compared with the pinned raylib build. The knot comparison permits an absolute difference of 0.0001 in each component because a near-zero normal component varies under floating-point cancellation. The Metal primitive scene includes both meshes.

The 65-instance matrix scene crosses the 64-matrix inline upload boundary and compares its software replay with Metal under API validation. The positions and coverage match exactly in the uniform-color fixture. A gradient-color version differed by one channel value at 32 pixels due to interpolation rounding and remains a qualification case. Geometry is still uploaded for each recorded frame, and instance transforms are bounded by the inline Metal argument limit per draw.

## Resident Metal mesh checkpoint

The macOS renderer has an explicit `Renderer.upload_mesh` path that retains vertex buffers across `mesh_offscreen` recordings. Indexed meshes retain a Metal index buffer and use indexed hardware draws. Indices use 16 bits when possible and 32 bits when needed; an update can switch formats. `ResidentMesh` owns the buffers, queue and device references and is released with `ResidentMesh.close`. Vertex and index updates replace the affected buffer using copy-on-write. Encoded commands retain their earlier buffers, allowing a mesh to be updated or closed before those commands are submitted. The validation run compares 65 instances with the software reference, checks topology changes, the 16-to-32-bit transition and the old and updated colors after closing the mesh, rejects out-of-range writes and indices, and rejects use with another renderer's queue. The upload's dynamic flag is treated as a usage hint; both static and dynamic resources can be updated.

In a macOS `Native` window scope, `DrawResidentMesh` submits a resident mesh between `BeginDrawing` and `EndDrawing`, alongside ordinary recorded geometry. The desktop encoder binds the retained vertex and index buffers in draw order and uploads only the frame's nonresident vertices. It retains each version for frame replay and screenshots, including when the mesh is updated or closed before submission. Run a release build with `MTL_DEBUG_LAYER=1` and `--resident-desktop` to compare mixed and resident-only frames with software, check cross-renderer rejection, and repeat a frame after closing its mesh. Prepared offscreen frames fall back to their software vertex copies. The recorder currently expands and copies a software reference stream for each resident draw, so the indexed encoder benchmark measures a narrower workload without the cost of recording that reference stream. Normal-dependent custom vertex programs are not supported by this resident draw path.

`Renderer.upload_skinned_mesh` also creates an owned `ResidentSkin` with persistent source vertices and bone influences. `skinned_mesh_offscreen` and `DrawResidentSkinnedMesh` compute the current pose on the GPU and draw hardware instances using the resulting vertices. Desktop frames can mix skinned, resident and ordinary draws, including different poses of the same mesh. Each recorded pose owns its palette and output buffer until the frame is replaced. A two-bone validation fixture compares 65 instances with software replay, including mixed weights and weights that do not sum to one. A native reference fixture checks that CPU skinning retains the magnitude of normals transformed by a scaled bone, including partial weights; the software and Metal skinning paths use the same rule. A real-window fixture compares two poses, including rotation and nonuniform scale, with CPU animation and tests close-before-submit and frame replay. Direct GPU readback also checks transformed positions and normals. The current path accepts up to 256 bones, requires invertible bone transforms and does not support the normal-dependent vertex program.

Skinned meshes currently expand indexed triangles. The recorder keeps a lazy CPU skin snapshot for software replay and offscreen fallback; desktop GPU submission evaluates the pose on Metal. See the [indexed and skinned mesh Metal benchmarks](metal.md#resident-mesh-submission).

`UploadMesh` and `UpdateMeshBuffer` now use a scoped `MeshResources` service. The macOS `Native` layer provides Metal resources; `MeshLibrary` provides the software reference. `UnloadMesh` and `UnloadModel` require the same resource scope to release uploaded buffers. Upload captures the mesh's current arrays. Updates use byte ranges, preserve the caller's CPU arrays, and replace GPU buffers with copy-on-write. `DrawMesh`, `DrawMeshInstanced` and model draws bind the current Metal revision when available; an older recorded revision falls back to its captured CPU geometry. A native raylib fixture checks static upload and color and 16-bit index updates. Real-window tests cover mixed revisions, instancing, frame reuse and release before submission. They also repeat 128 uploads, updates and model unloads with aliased meshes and check that the native resource pool returns to its starting size each time.

The compatibility path accepts position, both UV sets, normal, color, tangent, 16-bit index, bone-index and bone-weight byte buffers. The current ordinary mesh shader does not consume secondary UV, tangent or bone buffers. Updates currently rebuild the resident buffers and record a CPU reference copy; their performance has not been qualified against direct Metal. Uploaded `Mesh` copies refer to the same scoped backend handle. Updating one advances its revision, while older copies and recordings use their captured geometry; unloading any copy releases the handle. `UpdateModelAnimation` and `UpdateModelAnimationEx` require the same `MeshResources` scope. They preserve CPU pose data and other uploaded attributes. macOS runs a Metal compute pass for each distinct referenced pose output before rendering it. An older revision or a failed GPU preparation uses the CPU result. This compatibility route uploads bind geometry for each revision. For animation that reuses persistent vertex and influence buffers, use the explicit `ResidentSkin` API.
