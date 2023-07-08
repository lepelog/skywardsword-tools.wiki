some misc notes that hopefully make it easier to get started with reverse engineering the executable.

an existing ghidra database can be found in the #hacking channel of the [Skyward Sword Speedrun Discord](https://discord.gg/gBVZvCx)

For lack of a better place atm spreadsheets with resources may be listed below:  
[Skyward Sword General Docs](https://docs.google.com/spreadsheets/d/10AGQBWarMXEJ5_Re9Tyj_3ChEy2vMIjp6CRr55QPpSo/edit?usp=sharing). This file includes some allocation function and object sizes, some file split info, and a mapping to `PlayerActions` enum in ghidra. Feel free to add more documentation, even if a little to the spreadsheet as you go.

# Actor Base Base vtable
0. null
1. null
2. init, some actors 
3. preInit
4. postInit
5. destroy
6. preDestroy
7. postDestroy
8. baseUpdate
9. preUpdate
10. postUpdate
11. draw
12. preDraw
13. postDraw
14. ?
15. ?
16. ?
17. model init
18. destructor

### Actor Base (extends on Base Base)
19\. also init  
20\. also init (seems like either both 19 and 20 OR 2 is used as init)  
21\. update  
22\. update during events (seem to be able to receive event commands)  
23\. ?  
24\. ?  
25\. copies position and rotation  
26\. ?  
27\. ?  
28\. Related to performing interactions

### Actor Object Base (extends on base)
29\. get actor list element (part of the manager system)  
30\. can be linked (so far seen with wood tags for dropping items from a bonk)  
31\. does the drop (from a bonk)  

### Npc Actors (extends from object base)
38\. Event flow action  
48\. Event flow check 2 (named "context_related2" in the event files)  
49\. Event flow check 3 (named "context_related3" in the event files)  
50\. Event flow check 4 (named "context_related4" in the event files)  

In ghidra at the moment we have 2 vtables for npcs. The first one contains a lot of event related checks. The second one extends the functionality and has functions to deal with the models and npc movement.

## Starting with an undocumented actor
[Actor List](https://github.com/lepelog/skywardsword-tools/blob/master/actor_list.md), `0x80575bc0` contains a pointer to the list of actor profiles, in ghidra at `0x80678368`

Then follow the function pointer to the constructor, which calls the alloc function and also constructors for actor superclasses, which makes it easier to start with an initial struct. The vtable is located at 0x60, only the last assignment to it belong to that specific actor, all others reveal class hierarchy with more (potentially abstract) subclasses. Usually, the classname can be found in one of the init functions of the vtable, it has the structure like `dClass_c::m_allocator`, with `dClass_c` being the actual name.

Usually there also belong "Actor States" to that actor, which are constructed in the static init function and also include helpful strings, like `dClass_c::StateID_Wait`. If these states exist, it will also clue in to the existence of a state manager. The state manager is a templated mess. Thankfully it has already been figured out. In the constructor of the actor, often times the line directly under the `StateMethod::ctor` is the main state manager which the type is called `ActorStateManager`. It will appear to be a data pointer, which is due to pointing to its corresponding vtable.

Actors are often placed using parameters (see the output/object map for examples). These parameters are packed into a few words to allow for customization on what they do, unfortunately we need to figure out how they are packed. To do this, usually the `init` functions contain some parsing of the params into specific types which can be tracked down to its use by where it is passed. Often times this can be a scene flag, story flag, event id to call, area index, a path index, subtype\*, etc. The subtypes can also be found the `initModels` function as that is all it may be used for.

### Colliderflag Stuff
```
         0x10 (grab with sword/bug net)
         0x40 (don't interact with whip)
   0x80 00 00 (do interact with whip)
   0x20 00 00 (do not stop beetle)
```