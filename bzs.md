# BZS
BZS files contain the main logic for stages, using a tree-like layout (TODO). Stages and rooms are handled in seperate files, so the nodetypes differ slightly.  

Stage:
- 'LYSE'
- 'STIF'
- 'RMPL'
- 'PCAM'
- 'LYLT'
- 'LAY ', contains 29 layers, can also have subnodes:
  - 'OBJN'
  - 'ARCN'
  - 'OBJ '
  - 'OBJS'
  - 'SOBJ'
  - 'DOOR'
  - 'STAG'

Room:
- 'OBJN'
- 'ARCN'
- 'FILE'
- 'SCEN'
- 'CAM '
- 'PATH'
- 'PNT '
- 'BPNT'
- 'SPTH'
- 'SPNT'
- 'AREA'
- 'EVNT'
- 'PLY '
- 'SOBJ'
- 'STAG'
- 'LAY ', contains 29 layers, can have subnodes:
  - 'OBJN'
  - 'ARCN'
  - 'OBJS'
  - 'OBJ '
  - 'SOBJ'
  - 'STAS'
  - 'STAG'
  - 'SNDT'