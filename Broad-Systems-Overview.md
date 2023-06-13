# stages, rooms, layers
A stage is a continuous place, that can be explored without going through a loadingzone. They vary drastically in size, for example all of Sandsea where you ride the boat is one stage, and batreaux house is also a stage. When going from one stage to another, all actors are destroyed (this includes link, the player actor is in fact and actor), so all information that needs to be saved needs to either be saved in flags or some other global state.

Stages follow a naming scheme:
- The first letter is either F (overworld), D (dungeon), B (boss) or S (silent realm)
- Then follows the major area: 0 (Sky & Skyloft), 1 (Faron), 2 (Eldin), 3 (Lanayru), 4 (Sealed Grounds)
- Then it's usually just 2 increasing numbers, like `F100` for main faron woods and `F101` for deep woods
- Sky & Skyloft indoors have an `r` postfix
- Some stages also end with `_` and a single digit number
- `Demo` is the stage for the credits, which doesn't fit the scheme at all

Rooms are a way to divide stages, most stages however only have one room, multiple rooms are usually used by dungeons. More than one room can be loaded at the same time. Generally, you have to open some kind of door to get from one room to another. Examples of this are all the dungeons and also Knight Academy. However, room changes can also happen without visible doors, an example for this is Eldin.

Rooms are responsible for the ground collision and for drawing the scenery.

Layers are a way to (more or less drastically) change the actors for a given stage, they also help shrinking the stage arc files, by dividing actor resources between different layers, so less has to be loaded in RAM at once. An example for this is the goddess statue on skyloft, which has a different model on the layer with Sky Keep open.

Layers are sometimes called "actor setups". For example, it allows to position Npcs differently during day and night, without having to touch the Npcs code.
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

## arc
General purpose archive, just a bunch of files with a directory structure. Is usually loaded fully into memory (and usually as part of an even larger arc)(an example for this are stages), but they can also be used to only load specific files out of them from disk (an example for that are rels)

Arcs can be compressed, they then have the `.LZ` extension. When an arc is requested from disc, both `X.arc` and `X.arc.LZ` are searched for, with the former having priority. The file is decompressed while being loaded from the disc, so users of the arc don't realize the compression.

# Non-Important File Types
## Map Files
### MapGradation.dat
This is a basic file that contains information on the terrain is displayed on the map. The layout is below:  
```
File Header:
0x00 - char[4]  - Signature ("CSVD")
0x04 - int      - number of entries
0x08 - Entry(s) - The list of entries

File Entry: (0x2C)
0x00 - char[32] - stage name
0x20 - float    - gradient High
0x24 - float    - gradient Low
0x28 - Color    - zoomed-in border outline
```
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

When loading a stage, the game first loads the layer 0 arc of that stage from disk, and figures out with the bzs in there which other layer to load from disk. This has the advantage of only needing to load 2 files from disk which include all the models, in previous games the resources for actors were loaded individually from disk. The disadvantage however is that actors that appear in multiple places have their resources duplicated in all the necessary stage arcs.

These arc files contain the resource files for the actors, which mainly includes the models but also actor bg collision and zev.

Actors request their resource(s) when they initialize, it doesn't matter to them if the resource is found in the ObjectPack, the layer 0 stage arc file or the stage arc file of the current layer.

The resource files are arc files themselves (arc just means "archive", so basically just a bunch of files together with a directory structure).

The game *does* have functions for loading individual resource files from disk, but that doesn't seem to be used
# Heaps
The game divides the RAM of the Wii (MEM1 with 24MiB and MEM2 with 64MiB) into a bunch of smaller heaps, for example:
- dylink heap, used for rels
- actor heap, used for actor instances
- work1 heap, has something to do with actors and model instances?
- work2 heap, used for the stage arcs

The list is not complete
# Flags
flags are the main system to (more or less) permanently store that something has happened, it is also frequently used as a way of "communicating" between actors (for example hitting a switch opens a door)
## Storyflags/"Storycounters"
Global, original name seems to be "event flag". These are more or less organized, grouped together, and are generally information that needs to be accessed/modified from more than one scene. They are referenced by a number of 0 to 1200 (inclusive).

The system SS uses allows "flags" to have different sizes, most just use a binary on or off, but for example minigame highscores and boss rush times are saved with this system as well. The mapping table, which defines how large each flag/counter is, is in the games code in main.dol. 
## Itemflags/Counters
Global, original name seems to be "item flag". The ItemflagManager and the StoryflagManager share the same base class, just the mapping table for the flags/counters is different
## Stage local flags
Scoped to "scenes". Multiple stages can share the same sceneflagindex, which is what determines what set of flags to use (it's in `STIF` of the stage.bzs). These are usually grouped together in a sane way, for examples Skyloft and all it's houses share the same sceneflagindex, dungeons each have their own separate index.

Scenflags, Tempflags and Zoneflags share the same manager and are set/unset/checked with the same functions, because they use different ranges:
```
-   0( 0x0) - 127(0x7F) Sceneflags, permanent
- 128(0x80) - 192(0xC0) Tempflags, get reset when the sceneflagindex changes
- 192(0xC0) - 254(0xFE) Zoneflags, get reset on room change/death
- 255(0xFF)             Means "no flag"

These flags only use 8 bits, which is an advantage over storyflags, which use 11.
```        
### Sceneflags
Original name seems to be "stage bit". These are used for storing permanent information that is local to a stage (like pushing down a log, hitting a switch, etc.).
### Tempflags
These are used for storing information temporarily, for example to prevent renewable drops that aren't too frequent. For example bonking the trees on skyloft spawns rupees, but these are temp flags so it's necessary to leave Skyloft to make the trees spawn rupees again.
### Zoneflags
Used for very temporary and volatile scenarios, for example it's sometimes used to activate a specific `CamTag` actor to trigger a special camera angle.
### Tbox flags
Scoped to "scenes" like stage local flags, but uses a different manager. These are used by chests (internally called Tbox, not to be confused with the "chest" actor, which is used for the closets on Skyloft) to check if they have been opened.

# Map
## icons
When opening the map, code runs that loops over all actors and decides to add icons depending on the actors it finds

# Attention System/Targeting/Link interacting with actors
Actors have to call a function each frame to tell the player actor that they can interact with it. For example an actor can signal that it can be interacted with using "A", when that is then pressed a virtual function in the actor is called, with the action that triggered the interaction and the actor can now respond to it.

# Collision
## BgCheck
This is for collision you can stand on, solid collision like the room you're standing in, actors you can walk on (like levias or the islands in the sky) This is usually done with the PLC and DZB/KCL Files (Actor and Room respectively). These files provide geometry that contain properties that tell the game how to treat such surfaces. For example, Climbable Vines are done by the wall having a certain collision flag.

## ColCheck
System for pushing actors away from each other, handling damage interactions between actors. Basically just look at OoT, the system is pretty much the same (probably)
