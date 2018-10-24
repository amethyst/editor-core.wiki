The following projects are the most active, ongoing efforts to build out and
test the technologies needed for the editor.

## amethyst-editor-sync

Repository: https://github.com/randomPoison/amethyst-editor-sync

amethyst-editor-sync is currently the core library for synchronizing state
data between a running Amethyst game and an editor. The project seeks to
enable two key things:

* Independent development of editors without tying the engine or the game
  to a specific editor implementation.
* An editor architecture where the game/engine and the editor run in separate
  processes, effectively sandboxing the game process such that errors in the
  game logic cannot crash the editor.
  
Ideally, this library should be shared by all editor implementations, such
that any game setup using amethyst-editor-sync and easily swap between
different editors to aid with testing. If this proves not to be a viable
approach, we can discuss alternate implementations.

## Electron Editor

Repository: https://github.com/randomPoison/amethyst-editor

An editor built on [Electron] in order to leverage web technologies for the
editor front end. This editor is being built in conjunction with
amethyst-editor-sync, and acts as an initial proving ground for most of the
editor's functionality. Once new features have been built here, it will
generally be easier for other editors to build out their own version of the
same feature.

[Electron]: https://electronjs.org/