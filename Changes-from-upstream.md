# Changes from upstream

Compared against upstream branch `master` at [`828e5ed`](https://github.com/Figura-Solstice/SillyPlugin/commit/828e5edfc9cc5a9b84368bb9d2b84f01e1e70f2d).

The code paths are relative to `src/main/java/dev/celestial/silly/`.
Build files and `versions/` are relative to the repository root.
"(new)" marks files that upstream does not have.

## The changes

1. A Minecraft 1.21.8 (Fabric) target, described below.
2. New Lua functions in `silly`.
   See [Lua API](Lua-API).
3. `/figura` subcommands for upload targets and reload scopes.
   See [Commands and keys](Commands-and-keys).
4. A key binding that reloads all avatars.
   See [Commands and keys](Commands-and-keys).
5. The version number.
   See [History](History).

The cheat gate is also relaxed.
See [Cheats setting](Cheats-setting).

The new mixins are registered in `src/main/resources/sillyplugin.mixins.json`.
The setting and doc strings are in `src/main/resources/assets/sillyplugin/lang/en_us.json`.

## Minecraft 1.21.8 (Fabric) target

The add-on is adapted to the large rendering changes in 1.21.6.

- `GuiGraphics.pose()` is now a 2D matrix stack (`Matrix3x2fStack`).
  Only the 2D affine part of a 4x4 matrix is applied.
  There is no 3D skew in `setGuiMatrix` and `pushPoseMatrix`.
- Image drawing uses `RenderPipelines.GUI_TEXTURED`.
- The inventory entity rendering API changed, so `blitEntity` is an approximation.
- The experience bar and jump meter moved to `ContextualBarRenderer`.
  HUD hiding wraps the call sites inside `renderHotbarAndDecorations` and handles each kind.
- It is adapted to API changes in NBT, entity constructors, texture atlas GPU readback and more.
- On 1.21.8 the add-on uses the build jar of MCmod_Figura_quadaFork from `.libs/` instead of the official Maven.
  See [Building](Building).

Code: `settings.gradle.kts`, `stonecutter.gradle.kts`, `build.gradle.kts`, `versions/1.21.8-fabric/` (new), `lua/LuaGraphicsAPI.java`, `mixin/hud/GuiMixin.java`, `SillyUtil.java`, `lua/BackportsAPI.java`, `mixin/LocalPlayerMixin.java`

## Targets

| Target | State |
|---|---|
| Minecraft 1.21.8, Fabric | Added by this fork, built and tested |
| 1.21.4 and 1.21.1 (Fabric, NeoForge), 1.20.1 (Fabric) | Upstream targets. The version folders are still there, but they do not build right now. |

The build setup is Stonecutter (multi-version) and modstitch (loader abstraction), as in upstream.
