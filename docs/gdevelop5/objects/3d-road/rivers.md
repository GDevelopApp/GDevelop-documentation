---
title: 3D River
---
# 3D River

The **3D river** object is water flowing along a path, with ripples and foam on its banks: a mountain stream, a wide calm river, a canal, rapids going down a slope, or even a lava flow.

For the sea or a lake, use the **3D water** object instead.

## Add a river

In the objects list, add a new object and choose **3D river** in the "New object from scratch" tab. Choose one of the ready-to-use rivers, or "Skip and create from scratch".

![Ready-to-use rivers: calm river, forest stream, lava river, rapids...](new-river-assets.jpg)

Put an instance in the scene and select it: its points are moved, added, raised and removed with the same tools as [the ones of a road](index.md#draw-the-road). The **width** slider changes the width of the river at the selected point: start with a narrow stream, and make it wider as it goes down.

The water flows **from the first point to the last one**, so draw the river from its source.

## Dig the bed of the river

Contrary to a road, a river doesn't follow the bumps of the ground: the water goes straight from the height of a point to the next one. On a [3D terrain](/gdevelop5/objects/3d-terrain), click on **Dig the 3D terrain under the river** when the path is ready. The bed is dug under the water, and the river even makes its way through hills:

![A river stopped by a hill, then flowing through it once its bed is dug](river-dig-before-after.jpg)

The steep banks take the texture of the slopes of the terrain, usually rock. Use the [Smooth brush](/gdevelop5/objects/3d-terrain/sculpting-and-painting) of the terrain on the banks if you prefer a softer look.

!!! tip

    Lower the points a bit under the ground before digging, to have visible banks. If you move the river after digging, undo the digging first: the old bed is not filled automatically.

Like for roads, write the name of the river in the **Objects to keep clear** property of the [grass](/gdevelop5/objects/3d-terrain/grass) and of the [scattered models](/gdevelop5/objects/3d-terrain/scattered-models), so that nothing grows in the water.

## Change the look of the water

- For a quiet river, use a low **flow speed** and little **foam**.
- For rapids, make steep slopes by lowering the points, and increase the flow speed and the foam.
- For mud, lava or toxic waste, change the **color** and the **foam color**, and increase the **opacity** to hide what is under the surface.

## Use the river in events

The river is only visual: objects go through it. Use the **Position in the river** condition and the **height of the water** expression to react when the player is in the water: check that they are in the river **and** that their Z position is lower than the water, otherwise a character walking on a bridge would be seen as in the river. Then you can slow them down, play a splash sound or make a boat float.

Search for "river" in the events editor to find all the conditions and expressions.
