# Notes

## PlayStation related

### Memory usage

From **AJenbo** (Discord),

> The PlayStation has about as much memory as the Saturn, the port was done by cutting the resolution in half, dropping all tile variations, splitting floors and walls tor repeat the floor part, down sampling and compressing all the audio, splitting the executable in to 4 programs that could load and unload when you switched between the inventory screen and the game, FMV, and dialogs.

### Graphics optimizations

From **AJenbo** (Discord),

> You can disable `ShadowPatterns` tiles, and `TileDecorations` pretty easily which lets you strip out a lot from the dungeon tiles:
[`drlg_l1.cpp`](https://github.com/diasurgical/DevilutionX/blob/master/Source/levels/drlg_l1.cpp#L176). That's one of the things the PlayStation port did.
>
> You can use [`d1-graphics-tool`](https://github.com/diasurgical/d1-graphics-tool) to do some of the editing. It fully supports creating new tiles sets with all the meta data.