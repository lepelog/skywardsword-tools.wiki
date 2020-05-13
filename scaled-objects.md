# STAG

STAG are objects found in stage and room files and are always tied to a layer. Their structure is similar to other objects and they include size information:

```C
struct STAG {
  int unk1;
  int unk2;
  float posx;
  float posy;
  float posz;
  float sizex;
  float sizey;
  float sizez;
  short unk3;
  short angle;
  short unk4;
  short id; // only last 10 bits are counting up, has to be unique for objects loaded at once
  char[8] name;
}
```

unk1 and unk2 are parameters that vary from object to object

Common objects by name:

## EvntTag
Tag used to trigger events, the bytes of unk1 mean the following:

1. either 0xFF, 0xFC or 0xFB (purpose unknown)
2. sceneflag that makes this event trigger active
3. sceneflag set after the event and also the flag that deactivates the trigger
4. Index of the event that is triggered

unk2 is always 0xFFFFFFFF

## EvfTag
Tag used to trigger events but in contrast to EvntTag on the basis of storyflags and not sceneflags.  
Structure of unk1:

```
1100 0000 0000 0000 0000 0000 0000 0000   bits are always set, probably unused
0011 1111 1111 1000 0000 0000 0000 0000   storyflag that makes this event trigger active
0000 0000 0000 0111 1111 1111 0000 0000   storyflag that sets after the event and also deactivates the event
0000 0000 0000 0000 0000 0000 1111 1111   Index of the event that is triggered
```

## SwAreaT
Tag used to (un)set scene/story flags unconditionally in certain areas, the bytes of unk1 mean the following:

1. always 0xFF
2. unknown, either 0xFF or 0xFE
3. unset sceneflag
4. set sceneflag 

```
unk3: 0000 0111 1111 1111 set storyflag, other bits are always set and unused
unk4: 0000 0111 1111 1111 unset storyflag, otherbits are always set and unused
```

## DieTag
Tag used to set a sceneflag on enemy defeat  
Structure of unk1:

```
0000 0000 0000 0000 0000 1111 1111 0000 set sceneflag, all other bits are not documented yet
```

## ScChang
Loadingzone, usually triggers on the ground in the specified area, but can also trigger in the air, also used for the sand sea docks. For loadingzones, that change their destination over time the game uses multiple loadinzone on top of each other and storyflags to only enable the right one (examples boko base, groose CS in faron)  
Bytes structure of unk1:

1. sceneflag used to activate the loadingzone
2. unknown
3. unknown
4. exit index (SCEN), where to send link


```
unk3: 0000 0111 1111 1111 storyflag to enable the loadingzone
unk4: 0000 0111 1111 1111 storyflag to disable the loadingzone
```