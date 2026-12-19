# Building

JDK 21 is required.
Only the 1.21.8-fabric target has been built and tested.

```
# 1) Build MCmod_Figura_quadaFork and put its jar in .libs/
mkdir .libs
cp ../MCmod_Figura_quadaFork/fabric/build/libs/figura-0.1.6.4+1.21.8-fabric-mc.jar .libs/

# 2) 1.21.8-fabric (the active target)
./gradlew :1.21.8-fabric:build
```

Output: `versions/1.21.8-fabric/build/libs/sillyplugin-1.2.0-alpha.7.jar`

## Other targets

The other targets keep only their upstream version folders.
They do not build as things stand.
Code added in this fork uses a 1.21.2+ API (`PlayerRenderState`) without version conditions.
It also uses an API that exists only in MCmod_Figura_quadaFork (`NetworkStuff.Destination`).
So `chiseledBuild` does not pass either.
