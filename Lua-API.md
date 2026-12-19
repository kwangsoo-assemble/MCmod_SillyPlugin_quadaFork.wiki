# Lua API

New functions in the `silly` Lua API.

## Camera

- `silly:getCameraType()` returns `"FIRST_PERSON"`, `"THIRD_PERSON_BACK"` or `"THIRD_PERSON_FRONT"`.
  It is the camera mode of the viewing client.
  Figura's `renderer:isFirstPerson()` is only true for the avatar's owner.
  This function also tells the scripts of other players' avatars whether the screen is in first person.
- `silly:isFirstPerson()` is the boolean version of the above.

## Third-person pose

`silly:getThirdPersonRot(part)` and `silly:getThirdPersonPos(part)` return the third-person rotation (degrees) and position of a vanilla part, even in first person.

- The signs and units match `getOriginRot()` and `getOriginPos()` of `vanilla_model`, so they can be dropped in place.
- Avatars that copy your pose into the world (mirror reflections, clones and so on) keep moving naturally in first person.
  Arms and crouching are included.
- `part` is one of `"HEAD"`, `"BODY"`, `"RIGHT_ARM"`, `"LEFT_ARM"`, `"RIGHT_LEG"`, `"LEFT_LEG"`.
- They return values only when the avatar's owner is the local player.
  Otherwise they return `nil`.
  Other players' avatars are rendered in third person, so `vanilla_model` is already correct for them.

## Skins

- `silly:getSkinModel(player or name[, callback])` returns `"SLIM"` or `"WIDE"`.
  It works for players who are not online, through the profile cache and the session server.
  When given a name, it is asynchronous and answers through the callback.
- `silly:getSkin` and `silly:getSkinModel` called with a name never stop the avatar when the lookup fails.
  - Players in the server's player list (tab list) use the skin data already there.
    The session server is not asked.
  - Anyone else is looked up on the session server.
    Lookups for the same player are shared across avatars.
    A failed lookup is retried twice, after 3 and 10 seconds.
  - If the player still cannot be found, the callback is not called.
    Only a warning goes to the game log, and the current skin stays.
- The texture that `silly:getSkin` returns is separate per player.
  It is named `silly.getSkin(<lowercase name>)`.
  - An avatar can fetch the skins of several players without closing the earlier ones.
  - Before, every fetch used one name.
    Fetching another player's skin turned an already painted skin into the missing texture.
  - Fetching the same player again returns the texture already registered.

## Hitbox

`silly:setBoundingBoxScale(...)` scales the hitbox width and height of the player or mob wearing the avatar.

- It takes a vec2, two values or one value, from 0.05 to 16.
  Call it with no arguments to reset.
- Called from a mob (CEM) avatar, it changes the hitbox of that mob.
  The sleeping pose is left alone.
- Eye height stays vanilla, so the camera and look direction do not drift from the server.
- It changes only what the client shows.
  The real hitbox on the server does not change.
- It resets automatically when the avatar is cleaned up.

![setBoundingBoxScale example](https://raw.githubusercontent.com/kwangsoo-assemble/MCmod_SillyPlugin_quadaFork/main/docs/images/bounding_box_scale.webp)

*`silly:setBoundingBoxScale`: the hitbox (white box) grows, while the eye height (red line) stays vanilla.*

## Sprint particles

`silly:setSprintParticles(enabled)` turns the sprint particles (the block dust under the feet) of the entity wearing the avatar on or off.

- `false` turns them off.
  Call it with no arguments to turn them back on.
- It works on every client that sees the avatar.
- It does not depend on the cheats setting.
- Landing particles are sent by the server and cannot be turned off.

## Swimming

`silly:setSwimAllowed(allowed)` blocks or allows swimming for the host.

- `false` blocks it.
  Call it with no arguments to allow it again.
- While it is blocked, sprinting underwater stops.
  A current swim ends at once, and sprinting underwater never starts one.
- No sprint reaches the server, so other clients see the same.
- You can still sprint on the surface.
- Crawling in a one-block gap is not blocked.
- It follows the cheats setting and resets when the avatar unloads.

## Hand bob and sway

`silly:setHandBobScale(scale, [ticks])` and `silly:setHandSwayScale(scale, [ticks])` scale the first-person hand bob.

- The first is the walking bob.
  The second is the view-lag sway, where the arms trail behind when you turn.
- `0` is none and `1` is vanilla.
  Values are clamped to 0 to 10.
  Call with no arguments to go back to 1.
- They change the spots where vanilla multiplies the bob into the hand pass.
  These are the amplitude in `GameRenderer.bobView` and the two rotations in `renderHandsWithItems`.
- So the vanilla arms, held items, Figura first-person arms and the core's `FirstPerson` parent parts all follow.
- The camera bob is untouched.
- With `ticks`, the value eases in and out from what is shown now to the new value over that many ticks.
  One tick is 50 ms of real time.
  Calling again in the middle of a transition does not jump.
- Read the shown value with `silly:getHandBobScale()` and `getHandSwayScale()`.
- They work for the host avatar only and do not depend on the cheats setting.
- They go back to 1 when the avatar unloads.
- With the View Bobbing option off, vanilla has no walking bob to scale.

## Code

Paths are relative to `src/main/java/dev/celestial/silly/`.

`lua/SillyAPI.java`, `mixin/GameRendererMixin.java`, and seven new files: `helper/ThirdPersonPose.java`, `helper/HandBob.java`, `mixin/PlayerRendererInvoker.java`, `mixin/PlayerDimensionsMixin.java`, `mixin/MobDimensionsMixin.java`, `mixin/SprintParticleMixin.java`, `mixin/ItemInHandRendererMixin.java`
