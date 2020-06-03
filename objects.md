# OBJ 

```
struct OBJ {
  int32 params1;
  int32 params2;
  float posx;
  float posy;
  float posz;
  short unk1;
  short angle;
  short unk2;
  short unk3; // only last 10 bits are counting up id, has to be unique for objects loaded at once
  char[8] name;
}
```

### Notation
`00 03 FC 00` represents the bit mask in hex, it's shifted to the right to get rid of all trailing zeros. So `00 03 FC 00` means `(params1 & 0x0003FC00) >> 10` to get the actual value.

Note that not all bytes are documented yet.

## FrmLand
Digging spots for the life tree seedling

```
00 00 FF 00   flag if seedling is planted/removed (depend on other params)
```

## Log
Logs in faron woods, which you can push sometimes

```
00 FF 00 00   flag if log is pushed down, 0xFF means can't move log
```

## Item
Represents an item laying around in the overworld: rupees, stamina fruits, gratitude crystals  
Structure if params1:

```
00 03 FC 00   sceneflag, set when item collected and makes the item not spawn again
00 00 00 FF   item id
```

## Npc
There exist a lot of different Npc actors, this pattern has been observed for a lot of actors starting with Npc  
Structure of unk1:

```
FF E0 00 00   storyflag that makes this actor despawn, all bits set means the actor doesn't despawn
00 1F FC 00   storyflag that makes this actor spawn, all bits set means the actor is always spawned
```

note: the actors don't (de)spawn until the area is reloaded
unk4 specifies the talk action in the event system

## NpcTke
Not a visible Npc but interaction forcing and also triggered by asking fi in specific areas, inherits the (de)spawn behaviour from Npc except it doesn't need a stage reload.

first byte of unk3 is the sceneflag that untriggers this event, also set after the talk action in some cases  
second byte of unk3 is the sceneflag that triggers this event  
second byte of angle is the area index where this interaction triggers, 0xFF means it triggers everywhere

## trolley
Trolleys in Lanayru you can push down

```
00 FF 00 00   flag if trolley is pushed down
```