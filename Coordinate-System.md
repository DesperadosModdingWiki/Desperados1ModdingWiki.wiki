# 2D and 3D coordinates

Some data structures in the game use 2D coordinates (`x`, `y`), while others use 3D coordinates (`x`, `y`, `z`). 3D coordinates seem to only matter in cases where the object is somehow related to sightlines.

# Elevation level

The levels seem to be divided in multiple levels of elevation. This is not the same as z coordinate - parts of a level that are seemingly at roughly the same height can be at different elevation levels. Think of these as different floors within the level.

It's not yet clear what exactly is affected by the elevation level. Maybe enemies can't see you if you are on a different level?

There also seem to be special invisible doors that take you from one elevation level to another, sometimes possibly as a hack around the engine's limitations.