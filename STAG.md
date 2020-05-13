STAG are objects found in stage and room files and are always tied to a layer. Their structure is similar to other objects and they include size information:

```C
struct STAG {
  unk1 unk2 posx posy posz sizex sizey sizez event_flag transition_type angle talk_behaviour unk3 name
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
  int unk4;
  char[8] name;
}
```