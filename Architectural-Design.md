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

### Taking Inspiration from Coding Environments

Another observation by @Kae is that there are parallels within the game development pipeline to equivalents in the broader software development world:

> I like to draw parallels to coding environments. You have a text editor that edits text. A compiler that turns the text into something that can run. An execution environment that runs the code (the OS or a VM). A debugger that introspects and modifies the execution environment.

> So in terms of solutions and architecture, those are all very important places to look for inspiration
> For a game engine you need
> - content editor(s) that edits specific types of assets. 
> - import/build pipeline to get it into a form that the execution environment can use
> - execution environment (Amethyst :))
> - introspection/debugging interface in the engine