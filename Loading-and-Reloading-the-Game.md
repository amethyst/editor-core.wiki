We need to be able to run the game within the editor somehow, and there are two main approaches to doing this.

* Compile the game as a dylib and have the editor host it and access the game's state directly
* Run the game in separate process from the editor and communicate the game's state over ICP.

# Requirements

* Editor must be able to access game state.
  * This includes things like entities, components, resources, `State` objects, information about systems, loaded game assets, and anything else the developer might want to see about their game when running.
  * Access must be performant even for large games. If the game has 100,000 entities, we need to be able to efficiently query and display state information for all of them.
* Hot-reloading of game code. Ideally, a developer should be able to modify some code, recompile, and then test their changes without needing to restart their game.

