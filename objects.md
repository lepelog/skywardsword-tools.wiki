# OBJ 

```
struct OBJ {
  int unk1;
  int unk2;
  float posx;
  float posy;
  float posz;
  short unk3;
  short angle;
  short unk4;
  short id; // only last 10 bits are counting up, has to be unique for objects loaded at once
  char[8] name;
}
```

## Item
Represents an item laying around in the overworld: rupees, stamina fruits, gratitude crystals  
Structure if unk1:

```
0000 0000 0000 0011 1111 1100 0000 0000   sceneflag, set when item collected and makes the item not spawn again
0000 0000 0000 0000 0000 0000 1111 1111   item id
```

## Npc
There exist a lot of different Npc actors, this pattern has been observed for a lot of actors starting with Npc  
Structure of unk1:

```
1111 1111 1110 0000 0000 0000 0000 0000   storyflag that makes this actor despawn, all bits set means the actor doesn't despawn
0000 0000 0001 1111 1111 1100 0000 0000   storyflag that makes this actor spawn, all bits set means the actor is always spawned
```

note: the actors don't (de)spawn until the area is reloaded
unk4 specifies the talk action in the event system

## NpcTke
Not a visible Npc but interaction forcing and also triggered by asking fi in specific areas, inherits the (de)spawn behaviour from Npc except it doesn't need a reload.

first byte of unk3 is the sceneflag that untriggers this event, also set after the talk action in some cases  
second byte of unk3 is the sceneflag that triggers this event  
second byte of angle is the area index where this interaction triggers, 0xFF means it triggers everywhere