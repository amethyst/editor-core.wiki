This document attempts to gather notes, ideas, and learnings from the Amethyst
editor development effort. It is a shared, centralized repository for
knowledge, and anyone interested in contributing to the development effort
is welcome to edit this document as they see fit.

## Current Projects

The following projects are the most active, ongoing efforts to build out and
test the technologies needed for the editor.

### amethyst-editor-sync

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

### Electron Editor

Repository: https://github.com/randomPoison/amethyst-editor

An editor built on [Electron] in order to leverage web technologies for the
editor front end. This editor is being built in conjunction with
amethyst-editor-sync, and acts as an initial proving ground for most of the
editor's functionality. Once new features have been built here, it will
generally be easier for other editors to build out their own version of the
same feature.

[Electron]: https://electronjs.org/

## Architectural Design

The design being experimented with in Electron, and therefor being proposed
for all editors, breaks the editor into three parts:

* **amethyst-editor-sync** - Integration with the game and allows the game to
  run in a separate process from the editor.
* **Editor Core** - Core application logic for the editor. Written in Rust and
  runs as a native process. Performs the heavy lifting in terms of data
  processing and implements common functionality like undo/redo and log
  filtering. Receives state data directly from the game and forwards small
  state changes to the front end to minimize data processing in the GUI
  process.
* **Editor Front End** - The GUI part of the editor. Final details TBD,
  currently multiple technologies being tested. Communicates with the Core
  process in order to receive state updates and send commands back to the
  game.
  
Currently the Core layer hasn't been implemented for any editor, so this is
only a sketch of the final architecture and will need to be tested in
practice.

### "Debugger" vs "Editor"

@Kae made the observation that there are two different core use cases:

* Editing and authoring of source assets like prefabs.
* Visualization and debugging of games at runtime.

There are overlaps in these use cases, however they are largely orthogonal
and can be provided independently of each other if desired. In practice we'll
want to support both of these use cases within the official editor, but this
insight should help guide our development effort.

### Taking Inspiration from 

## Front End Technologies

One of the big questions in building the editor is which GUI technology should
we use? There are many options out there, but few have tight integration with
Rust at this point. As such, we need to experiment with a variety of options
in order to get practical experience determining which route will yield the
best results in the long term.

> TODO: List out different GUI technologies.

## Play-in-Editor Support

One of the defining features of a game editor is the ability to preview and
play your game in the editor. While it may be possible to build a solid editor
that doesn't offer this feature, it will greatly hamper developer excitement
for the editor and will limit Amethyst's adoption if we don't support it.

Embedding the engine into the editor is a somewhat difficult matter as most UI
toolkits don't currently support Vulkan out of the box meaning that some kind
of conversion has to happen in order display the Vulkan image outputted by the
engine. The naive way of doing this is by 

> TODO: Detail the different options for supporting PIE while still having
> the editor run in a separate process.