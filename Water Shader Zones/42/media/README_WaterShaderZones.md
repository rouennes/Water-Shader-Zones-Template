PROJECT ZOMBOID B42
WATER SHADER ZONES
==================

What is this?
--------------
This template shows how to recolor specific lakes, ponds or water areas
inside Project Zomboid using the vanilla water shader.

This method:
- works without Java modding
- works without replacing all water globally
- uses Project Zomboid world coordinates
- keeps vanilla animated water behavior


Important limitation
--------------------
Project Zomboid only loads ONE water shader override at a time.

That means:
- only one mod can override water.frag
- only one mod can override water_hq.frag

If several maps use custom water shaders,
their zones must be merged into the same shader files.


Files to install
----------------
Put these files inside your mod:

media/shaders/water.frag
media/shaders/water_hq.frag
media/shaders/water.vert
media/shaders/water_hq.vert

You must use compatible .vert files
that provide PZ World coordinates.


How does it work?
-----------------
The shader converts internal isometric shader coordinates
back into approximate Project Zomboid world coordinates:

    vec2 pzCoord;

    pzCoord.x =
        (testWorldPos.y / 32.0 + testWorldPos.x / 64.0) * 0.5;

    pzCoord.y =
        (testWorldPos.y / 32.0 - testWorldPos.x / 64.0) * 0.5;

Then the shader checks if the current water pixel
is inside a coordinate rectangle.

Example:

    if (pzCoord.x >= 995.0 && pzCoord.x <= 1060.0 &&
        pzCoord.y >= 7495.0 && pzCoord.y <= 7565.0)
    {
        redLakeMask = 1.0;
    }

If the mask becomes 1.0,
the shader applies a custom color.


Changing the lake coordinates
-----------------------------
Find this block:

    if (pzCoord.x >= 995.0 && pzCoord.x <= 1060.0 &&
        pzCoord.y >= 7495.0 && pzCoord.y <= 7565.0)

Replace the numbers with your own map coordinates.

Example:

    if (pzCoord.x >= 2000.0 && pzCoord.x <= 2200.0 &&
        pzCoord.y >= 7000.0 && pzCoord.y <= 7150.0)

IMPORTANT:
Always keep ".0" after the numbers.


Changing the water color
------------------------
Find:

    vec4 redLakeColor =
        vec4(190., 18., 12., 0.0) / 255.0;

Format:

    vec4(Red, Green, Blue, Alpha) / 255.0

The /255.0 part converts normal RGB colors
into GLSL color values.


Adding another lake
-------------------
A fully commented example zone already exists inside the shader.

To activate it:
1. Uncomment the block
2. Change the coordinates
3. Change the color if needed


Reflections
------------
This template also modifies reflections locally.

Without this:
the water surface may still look mostly vanilla blue.

The shader therefore:
- slightly tints reflections
- reduces vanilla blue reflections
- only inside custom zones

Outside custom zones,
vanilla water remains unchanged.


Credits
-------
Most of the investigation and reverse-engineering work
behind this template was done with the help of AI.
The AI also wrote most of the shader code and logic
contained in these files. So everything
included here is completely free to use, modify,
redistribute or reupload in your own projects.
No credit is required.
Project Zomboid is a game, and we voluntarily spend our
free time creating things for fun, enjoying time with
friends and new friends. I am personnally modding because
we enjoy new projects, new stories, not for money, recognition, or glory.
