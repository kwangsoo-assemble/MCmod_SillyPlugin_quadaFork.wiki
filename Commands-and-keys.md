# Commands and keys

## `/figura` subcommands

These add subcommands to the `/figura` command of MCmod_Figura_quadaFork.
They use only the public API of that fork.

- `/figura upload <main|server|both>` uploads the avatar you are wearing.
  `main` is the official cloud.
  `server` is the server you are connected to (FSB).
  `both` is both.
- `/figura reload self|nonhost|all` adds a scope to `/figura reload`.
  `self` is your own avatar, the same as `/figura reload` with no argument.
  `nonhost` is every avatar except yours.
  `all` is everything.

Code: `SillyCommands.java` (new), `mixin/FiguraCommandsMixin.java` (new)

## Key binding: reload all avatars

The Figura reload key only reloads your own avatar.
This fork makes the "Reload all" button from the wardrobe permissions tab available as a key.
It is unbound by default.

Code: `mixin/SillyKeybindMixin.java` (new), `SillySettings.java`

Paths are relative to `src/main/java/dev/celestial/silly/`.
