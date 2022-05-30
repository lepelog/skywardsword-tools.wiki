some misc notes that hopefully make it easier to get started with reverse engineering the executable.

an existing ghidra database can be found in the #hacking channel of the [Skyward Sword Speedrun Discord](https://discord.gg/gBVZvCx)

# Actor vtable
0. null
1. null
2. init, some actors 
3. ?
4. ?
5. ?
6. ?
7. ?
8. ?
9. ?
10. ?
11. draw
12. ?
13. ?
14. ?
15. ?
16. ?
17. model init
18. destructor

### Object Actors
19\. also init  
20\. also init (seems like either both 19 and 20 OR 2 is used as init)  
21\. update  
22\. update during events (seem to be able to receive event commands)  
...

### Npc Actors
38\. Event flow action  
48\. Event flow check 2 (named "context_related2" in the event files)  
49\. Event flow check 3 (named "context_related3" in the event files)  
50\. Event flow check 4 (named "context_related4" in the event files)  

## Starting with an undocumented actor
[Actor List](https://github.com/lepelog/skywardsword-tools/blob/master/actor_list.md), `0x80575bc0` contains a pointer to the list of actor profiles, in ghidra at `0x80678368`

Then follow the function pointer to the constructor, which calls the alloc function and also constructors for actor superclasses, which makes it easier to start with an initial struct. The vtable is located at 0x60, only the last assignment to it belong to that specific actor, all others reveal class hierarchy with more (potentially abstract) subclasses. Usually, the classname can be found in one of the init functions of the vtable, it has the structure like `dClass_c::m_allocator`, with `dClass_c` being the actual name.

Usually there also belong "Actor States" to that actor, which are constructed in the static init function and also include helpful strings, like `dClass_c::StateID_Wait`

### Colliderflag Stuff
```
         0x10 (grab with sword/bug net)
         0x40 (don't interact with whip)
   0x80 00 00 (do interact with whip)
   0x20 00 00 (do not stop beetle)
```