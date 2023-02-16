# Important file types
## bzs
These files contain basically all information about a stage, there is one `stage.bzs` per stage and one `room.bzs` per room, these files are structurally identical, see the [json dump](https://github.com/lepelog/skywardsword-tools/tree/output/stage)
## msbt/msbf
Text/Flow files, used for talking conversations. These contain all the text, at startup the right set of files for the chosen language is loaded, which then remains in memory forever. For an attempt at interpreting those files see [here](https://github.com/lepelog/skywardsword-tools/tree/output/en_US/event2)

String and numeric arguments can be supplied to the textmanager, which will then fill them in the blanks (there are certain text commands in the msbt that do this)

Flows can branch for flags, handle dialog options, give items, trigger exits and a bunch of other stuff.

Npcs have flows that can call some of their virtual functions. This is usually done to fill in the right string and numeric args for the next textbox.

Flows are origanized by entrypoint, those point to the first flow that is executed, when the entrypoint is triggered. Each flow defines the next flow to execute (or multiple, in case of switches).

These flows run inside a zev, usually "DefaultTalk"
## zev
Zelda Event (Probably), [zev Viewer](lepelog.github.io/zev-view/)

Used for cutscene scripting, basically there is a zev running every time you're not in control of link. Unlike msbf, these can't jump around and event commands are executed one after another.

- Each zev file contains multiple *Events*
- Each Event defines several *Actors* that participate in this event
- Each Actor defines several *Steps* it will execute, these define the commands

Basically, when the event starts, the game adds the actors that are named in the zev to the current event. It is then the responsibility of those actors to check for their current event command from the zev event system and act on it, which can be everything really.

Actors are also responsible themselves to advance zev events by calling the `advanceNext` method. However, steps can wait on other steps, in which case they won't actually advance unless the waited on step completes.

There are several sources for zev:
- in Common.arc in ObjectPack
- in each stage
- in the arc for the actor

There is also a default dummy zev in main.dol, if an event is triggered that can't be found. Used for example in the imprisoned fights, cause the programmer that did them preferred to just do everything manually, like moving the camera.

# Actor System
The main unit that *does* stuff are actors, which have a pretty simple lifecycle:
- init (also allocate models if necessary, only happens once)
- update (called each frame, responsible for having the actor move, interact etc)
- draw (called each frame, responsible for the graphics)
- destroy (called when the actor is "killed" (when it despawns, it could be a literal kill by the player or something like an item despawning once it has been collected

In extension to the main update function, actors can possibly have a state system that can signify various actions that are reliant on, well, different states. These states usually contain an enter, during, and exit state functions. These states can set corresponding flags, change what happens when being interacted with, set enemy attack pattern related things, etc. These states can either set the next state, or the next state can actually be determined based on other update logic in interacting functions. 

# Code
The code of the game is organized broadly in the main.dol and several rels. The main.dol is a statically linked binary that's always loaded before the game boots to the same place in memory, there is no operating system, it runs on bare metal. Which means, yes, the HOME pause menu is compiled into every wii game.

Rels on the other side aren't loaded by default. In SS, each rel only contains one actor (some actually contain none and are just basecode for other actors, like the imprisoneds). When a rel is requested, it's loaded directly from disk and then relocated. Rels can reference each other, and the loader will fill in those references at runtime, and rels can access stuff in main.dol.

# Resources
Certain models (like link) and other resources, that need to be loaded at all times are in ObjectPack, which is loaded at startup and then remains in memory forever.

When loading a stage, the game first loads the layer 0 arc of that stage from disk, and figures out with the bzs in there which other layer to load from disk.

These arc files contain the resource files for the actors, which mainly includes the models but also actor bg collision and zev.

# Heaps

# Flags
## Storyflags/"Storycounters"
## Itemflags/Counters
## Sceneflags
### Temp flags
### Zone flags
## Tbox flags

# Map
## icons are weird

# Attention System/Targeting/Link interacting with actors

# Collision
## BgCheck
## ColCheck
