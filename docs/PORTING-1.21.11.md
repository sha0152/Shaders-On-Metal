# Porting Metal Shaders to Minecraft 1.21.11 — feasibility report

Status: **blocked — this is not a compatibility port.** The mod is built on a GPU stack that
Minecraft 1.21.11 does not have. This branch contains the build metadata for the attempt and this
report; it does not contain a working 1.21.11 build.

## Short version

Minecraft 26.3 is not a minor update of 1.21.11. It replaced the renderer:

| | 1.21.11 (2025-12-09) | 26.3 (2026-09-15) |
|---|---|---|
| Graphics abstraction | `com.mojang.blaze3d.*` (OpenGL) | `com.mojang.renderpearl.*` (249 classes) |
| Shader path | GLSL compiled by Blaze3D for OpenGL | SPIR-V → SPIRV-Cross → MSL/Vulkan |
| Shader toolchain | — | `lwjgl-shaderc`, `lwjgl-spvc`, `lwjgl-vma`, `lwjgl-sdl`, `lwjgl-vulkan` |
| Backend selection | none | `PreferredGraphicsApi`, `GpuBackend`, `FrontendGpuDevice` |
| Level extraction | `LevelRenderer` itself | `LevelExtractor` + `LevelRenderState`/`CameraRenderState` |
| Block models | `BakedModel` / `BlockModelPart` | `BlockStateModel` / `BlockStateModelPart` |

The mod is not a shader pack that happens to hook Minecraft. It is a **new graphics backend**:
`MetalBackend` registers a `GpuBackend` named `Metal`, `MetalDevice`/`MetalEncoder`/`MetalRenderPass`
implement the RenderPearl interfaces, and the native `libmcmetal.dylib` implements the Metal side of
those interfaces. 47 Java files import `com.mojang.renderpearl` (165 references), and 46 import
`com.mojang.blaze3d`. Every frame the game draws goes through this backend.

1.21.11 has zero `com.mojang.renderpearl` classes and none of the SPIR-V/SDL/Vulkan libraries. There
is no `PreferredGraphicsApi`, no backend registration, no render-state pipeline and no
`LevelExtractor`. The 20 mixin configs (122 mixin classes) target 26.3 classes and methods that do
not exist in 1.21.11.

## What happens when compiling against 1.21.11

The branch switches the build to 1.21.11 with official Mojang mappings and the legacy `fabric-loom`
plugin (1.21.11 is obfuscated; 26.3 ships deobfuscated, which is why the original used
`net.fabricmc.fabric-loom`). Loom resolves 1.21.11 and reaches `:metal:compileJava`, which reports
**5,844 errors** (with `-Xmaxerrs 100000`). Some of those are missing Mixin/ASM compile dependencies
(straightforward to add); the RenderPearl and 26.3-only Minecraft classes are the real blockers. The
largest groups:

```
3512  cannot find symbol
 464  method does not override or implement a method from a supertype
  84  package com.mojang.renderpearl.api.textures does not exist
  62  package com.mojang.renderpearl.api.buffers does not exist
  50  package com.mojang.renderpearl.api.pipeline does not exist
  42  package net.minecraft.client.renderer.state.level does not exist
  36  package net.minecraft.world.level.levelgen.densityfunction does not exist
  32  package com.mojang.renderpearl.api.device does not exist
  28  package com.mojang.renderpearl.api.commands does not exist
  26  package com.mojang.renderpearl.backend.api does not exist
```

48 distinct Minecraft classes used by the mod are absent from 1.21.11, including:

- `client.renderer.state.level.{CameraRenderState, LevelRenderState, SkyRenderState}`
- `client.renderer.state.{GameRenderState, OptionsRenderState}`
- `client.renderer.extract.LevelExtractor`
- `client.renderer.block.dispatch.{BlockStateModel, BlockStateModelPart}`
- `client.renderer.block.{BlockStateModelSet, FluidStateModelSet, FluidRenderer, BlockModelLighter}`
- `client.resources.model.geometry.BakedQuad`
- `util.LightCoordsUtil`, `world.level.CardinalLighting`
- `world.level.levelgen.densityfunction.*` (the whole `DensitySamplerSet`/`SamplerContext`/`DensityVolume` tree)
- `client.FramerateLimiter`, `client.PreferredGraphicsApi`, `client.RotatingSectionStorage`, `client.renderer.Lightmap`

The compiler errors are the symptom. The actual work is replacing the architecture those names
represent.

## What a real 1.21.11 version would require

1. **Backport the GPU stack** (RenderPearl, shaderc, SPIRV-Cross, VMA, SDL) into 1.21.11, or write an
   equivalent abstraction over Blaze3D/OpenGL. RenderPearl was introduced in 26.3; 26.1 and 26.2
   still use `com.mojang.blaze3d` and have no `renderpearl` classes.
2. **Make the game render through it.** 1.21.11's `LevelRenderer`, `GameRenderer`, chunk mesher,
   entity renderers, GUI and post-processing call Blaze3D directly. They would have to be redirected
   to the new abstraction. That is replacing the renderer, not patching a mod.
3. **Translate 1.21.11's GLSL shaders to MSL**, or replace them with the mod's own shaders. 1.21.11
   ships GLSL shaders compiled by Blaze3D; 26.3 ships SPIR-V and cross-compiles. The mod's MSL shaders
   (`metal/src/main/resources/mcopt/**/*.metal`) only run on the 26.3 path.
4. **Rewrite the 122 mixins** against 1.21.11's `LevelRenderer`, `SectionCompiler`,
   `SectionRenderDispatcher`, `GameRenderer`, `Gui`, worldgen and model classes.
5. **Rewrite the LOD/worldgen integration.** `LodNoise`, `LodNativeNoise`, `LodNoiseKernels`,
   `LodMaterialContextAccess` and `GenNoiseChunkMixin` use 26.3's `DensitySamplerSet` /
   `SamplerContext` / `MaterialSystem` internals; 1.21.11 exposes `NoiseChunk` / `NoiseRouter` /
   `DensityFunction` instead.
6. **Rebuild the native library.** `libmcmetal.dylib` is arm64 macOS Metal code built with
   `clang -framework Metal`; it is unchanged by a Java port, but it is only reachable through the
   RenderPearl backend that 1.21.11 does not have.

This is a multi-month renderer project, not a version bump.

## What this branch changes

- `gradle.properties`: `minecraft_version=1.21.11`, `loom_version=1.17.21`,
  `fabric_api_version=0.141.6+1.21.11`.
- `metal/build.gradle`, `fpshud/build.gradle`, `bench/mcbench/build.gradle`: legacy `fabric-loom`
  plugin + `loom.officialMojangMappings()` (1.21.11 is obfuscated), Fabric API module versions for
  1.21.11.
- No source, mixin, shader or native changes that would compile or run on 1.21.11.

## Options

1. **Keep 26.3 (recommended).** The mod's performance and look depend on the 26.3 RenderPearl/Metal
   stack; there is no honest 1.21.11 build without a new renderer.
2. **Target 26.3, not 1.21.11.** If the goal is "play on the server", the server/modpack needs to
   move to 26.3 (or a 26.3-compatible shader path).
3. **Build a separate 1.21.11 OpenGL mod.** Use Iris + a GLSL shader pack; this shares art direction
   but not code with this project.
4. **Load-only shim.** A 1.21.11 jar that shows "Metal Shaders requires Minecraft 26.3+" and does
   nothing else. It would install cleanly but would not render anything.
5. **Full backport.** Port RenderPearl + the Metal backend to 1.21.11 (option 1 in the work list
   above), as a funded multi-month project.
