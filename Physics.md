## Timers

SDL GetTicks is called from routines in timer.* which is used by the game.

This is also used to update framelag variable (below).

## framelag

Number of seconds passed since last frame.

This variable is used in all step calculations.

See CalculateFramelag() in oct2.c

## framelag multiplier / real_framelag

The game physics seems to have been speeded up by multiplying seconds passed by 71.

We're not sure why this was done instead of tweaking other globals which define rate of movement such as GLOBAL_SCALE (see below).

There may be times when you want to know the real time passed in seconds in which case you should use real_framelag variable instead.

## GLOBAL_SCALE

This variable is used in many calculations.

It's most likely the unit of measurement used for the coordinate system (need to document this).

## BSP Trees and Level Groups

You can read more information on the [[Rendering]] page.