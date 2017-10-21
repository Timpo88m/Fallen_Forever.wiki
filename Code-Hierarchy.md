# Code Hierarchy

The Entry point of the application is void main, which will instantiate our "Game" class and then wait for the game to report closed.

Our game class, acting as a state machine, will instantiate our resource holders and states (or "Worlds").

Our worlds will be responsible for adding and removing resources from the resource holders on creation and destruction of their instance. They're also responsible for handling all top level logic, and passing events to the appropriate location.

Each world has a scene graph of all game objects in that scene and their actual parents, as well as a 2D array of pointers, with one dimension representing zdepth, and one holding pointers to objects correlating with those zdepths.

The root node of the scene graph is space (background), all other objects are children or nested children of the root node.

Planets and stations will always be children of space; however all other objects will be capable of transitioning between parents.

Parent/child changes will be checked and handled by controllers.

Controllers are the logic level per object, and are only applicable to ships, missiles, and characters.

The space object/node will have controllers for economy and factions, both of which will have pointers to all of the required game objects in the scene graph.

