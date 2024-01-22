# Description
The Navi Table is in the game `System.arc` as `dat\navi_table.dat`.

This could mean Navi as in `Navigation` or a callback to `Navi` from OoT, either interpretation is accurate as Fi is the Navi-like spirit navigating you through the game.

This file provides information on how fi gives you hints/updates throughout the game.

There are 4 different types of entries in this file, which the various Fi interactions can trigger:
1. `Fi -> Advice -> Summary`: Short descriptions of mission progress.
2. `Fi -> Advice -> Hint`: Short description of where you are at and what you should do.
3. `Fi -> Objective`: A short description of the current objective.
4. `Fi -> Analysis`: Describes danger in the area, looks at your equipment to assess your suitability, and gives area survival hints.

# File Structure
## File Header
```C++
struct FileHeader {
    /* 0x00 */ char magic[4]; // Is `V001`
    /* 0x04 */ u16  summary_count;
    /* 0x06 */ u16  hint_count;
    /* 0x08 */ u16  objective_count;
    /* 0x0A */ u16  analysis_count;
    /* 0x0C */ u32  summary_offset;   // ptr to AdviceSummaryEntry[summary_count]
    /* 0x10 */ u32  hint_offset;      // ptr to AdviceHintEntry[hint_count]
    /* 0x14 */ u32  objective_offset; // ptr to ObjectiveEntry[objective_count]
    /* 0x18 */ u32  analysis_offset;  // ptr to AnalysisEntry[analysis_count]
};
```
## File Entries
The entries immediately follow the header, all of which are fixed in size.
### Summary Entry
```C++
struct AdviceSummaryEntry {
    /* 0x00 */ u16 storyflag;
    /* 0x02 */ u16 KEN0_entry_num;
};
```
When accessing the summary information, the game starts from the end of the list and works backward, looking for the first `storyflag` that is active. This will act as the most up-to-date progress and display the summary associated with such.

If the Boss Rush storyflag (530) is active, entry `KEN0_40` is instead selected to describe you are in the Lightning round.

### Hint Entry
```C++
struct AdviceHintEntry {
    /* 0x00 */ u32 stage_name_ptr;
    /* 0x04 */ u16 storyflag;
    /* 0x06 */ u16 KEN1_entry_num;
};
```
The game iterates through this list from the start performing a few checks. It first checks to see if the stage matches your current stage, then checks to see if the story flag is active to return the entry num for `KEN1_%03d`. 

This allows for multiple entries per stage but must be listed in order of precedence with the latest event listed first. If there is no storyflag needed for the area, a value of `0xFFFF` is used to skip the storyflag check and always return the entry number.

If the Boss Rush storyflag (530) is active, entry `KEN1_037` is instead selected saying the world is built by your memories.

If there is no entry for the stage you are in, entry `KEN1_031` is instead selected saying there is no information registered in her memory.
### Objective Entry
```C++
struct ObjectiveEntry {
    /* 0x00 */ u16 storyflag;
    /* 0x02 */ u16 KEN2_entry_num;
};
```

The game will iterate backward similarly to the Summary Entry, returning the first entry where the storyflag is active.
However, there are a few pre-checks implemented before this list is used. 

If the storyflag for the Imprisoned fights (136) is active, there is an additional check for Imprisoned 3 being started and not yet completed. The story flags for Imprisoned 1 (143), Imprisoned 2 (144), and Imprisoned 3 (145) must be set and the flag for defeating Imprisoned 3 (133) must be unset for `KEN2_070` to be displayed to talk about Demise breaking the seal once again. This is probably due to the SotH quest being non-linear and needing to access this objective message out of order.

For a similar reason, there is a check to see if you have completed the Thunder Dragon SotH quest (21). If you have not, it will look for if you have the life tree seedling (itemflag 197) and not the fruit (itemflag 198), to display `KEN2_090` telling you the lanayru soil is unsuitable for the tree. If you do have the life tree fruit (itemflag 198), `KEN2_091` is displayed telling you to take the fruit back to the Thunder Dragon.

Like the other Entries, If the Boss Rush storyflag is active (530), telling you to focus on the Thunder Dragon's Trial.

### Analysis Entry
```C++
struct AnalysisEntry {
    /* 0x00 */ u32 stage_name_ptr;
    /* 0x04 */ u16 storyflag;
    /* 0x06 */ u16 KEN3_danger_entry_num;
    /* 0x08 */ u8  sutability_percent[4];
    /* 0x0C */ u16 KEN3_sutability_entry_num[4];
    /* 0x14 */ u16 area_shield_danger; // -1-no danger, 0-wooden burns, 1- iron electrifies
    /* 0x16 */ u16 KEN3_shield_entry_num;
};
```
The analysis option provides a multi-part analysis, thus the need for a more complex system. The game will tell you where you are, and what type of threat awaits you in the area based on `KEN3_danger_entry_num`. Fi will then analyze your current equipment deeming it to be of 4 types:
```
0 - danger-focused
1 - survival-focused
2 - treasure-focused
3 - balanced
```
These types are used both as an index into the percent and suitability comment arrays listen in the struct, but also to tell you what your equipment is geared towards. (`KEN3_400`, `KEN3_401`, `KEN3_402`,and  `KEN3_403` respectively). If in Boss Rush (530), `KEN3_180` is then chosen to explain that her usual analysis is not offered due to the Thunder Dragon's trial.

The game iterates through this list from the start performing a few checks. It first checks to see if the stage matches your current stage, then checks to see if the story flag is active to return the danger entry num for `KEN3_%03d`. 

This allows for multiple entries per stage but must be listed in order of precedence with the latest event listed first. If there is no storyflag needed for the area, a value of `0xFFFF` is used to skip the storyflag check and always return the danger entry number.

If the `area_shield_danger` field is not `0xFFFF`, the game will then check to see if your current shield matches the danger to prompt you to equip a different shield. If this value is 0 and you have a wooden shield, `KEN3_200` is usually displayed to tell you your shield can burn, and if this value is 1 and you have an iron shield, `KEN3_201` is usually displayed to tell you it can be electrocuted.

## String Table
After all entries are placed, all strings are packed as a null-terminated list. You would think this would remove duplicate strings, but it does not, and will gladly write the same string many times.