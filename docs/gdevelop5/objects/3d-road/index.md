---
title: 3D Road, river and guardrail
---
# 3D Road, river and guardrail

Draw roads, paths, race tracks and rivers directly in the scene editor, by placing points on the ground. The surface is created between the points, with smooth bends, and follows the hills of a [3D terrain](/gdevelop5/objects/3d-terrain).

![A road crossing a river on a bridge, with guardrails on its sides](road-river-bridge.jpg)

There are three objects:

- **3D road**: racing tracks, city streets, dirt roads, forest paths, railways... It's explained on this page.
- **3D river**: water flowing along the points. See [Rivers](rivers.md).
- **Guardrail**: a barrier following the sides of a road. See [Guardrails](guardrails.md).

They work with or without a 3D terrain: a road can also be drawn on 3D boxes or on a flat ground.

## Add a road to a scene

In the objects list, add a new object and choose **3D road** in the "New object from scratch" tab. Then choose one of the ready-to-use roads, or "Skip and create from scratch" to use your own images.

![Ready-to-use roads: forest path, highway, race track, railway, snowy road...](new-road-assets.jpg)

The road is an experimental object made by the community: if it's not listed, click the menu at the right of the search bar and choose to show experimental objects.

Put an instance of the road in the scene, then click on it to change its path.

!!! note

    The path belongs to the object, not to the instance: two instances of the same object have the same path. To make another road, duplicate the object.

## Draw the road

Select the road in the scene editor, in the 2D or in the 3D view, to show its points and its tools:

![A road selected in the 3D view, with its points and its tools](editor-road-selected.jpg)

![The tools of a road: points, width, wetness, paving, loop, follow the terrain, shape the terrain, undo](road-toolbar.png)

The first four tools change the points:

- **Move points**: drag a point to move it, or click on the line to add a point in the middle of the road.
- **Continue the road**: click on the ground to add a point after the last one. To continue from the start of the road instead, select the first point before.
- **Raise or lower points**: drag a point up or down, for slopes and bridges.
- **Remove points**: click on the points to remove.

When a point is selected (it's shown in orange), two sliders change the **width** and the **wetness** of the road at this point. Use them to make a road narrower in a village, or to put puddles in a dark part of a forest.

Click again on a tool, or press Escape, to stop using it and select other objects. **Undo** cancels the last changes made with these tools.

!!! tip

    Use as few points as possible: one before, in, and after each bend is often enough. The road is smoother, and faster to change.

### Make a race track

Enable **Loop** to link the last point to the first one. The 2D view is the easiest way to draw a whole track, seen from above:

![A race track drawn in the 2D view](editor-race-track.jpg)

## Roads on a 3D terrain

With **Follow the 3D terrain** enabled, the road goes up and down with the ground, including when you sculpt the terrain later. The height of a point is then its height above the ground.

On an uneven ground, click on **Flatten the 3D terrain under the road**: it shapes the ground on each side to make a clean road bed, like real roads on the side of a hill. If you move the road afterwards, use it again.

To keep plants away from the road, write the name of the road in the **Objects to keep clear** property of the [grass](/gdevelop5/objects/3d-terrain/grass) and of the [scattered models](/gdevelop5/objects/3d-terrain/scattered-models). They grow again if the road is moved.

### Make a bridge

Raise the points of the road where it must cross a river or another road. The road stays flat when it's high above the ground, instead of following what is below. Add a point on the ground just before and just after the bridge, so that only the bridge is raised.

The road is only a surface: put [3D boxes](/gdevelop5/objects/3d-box) or a [3D model](/gdevelop5/objects/3d-model) under it for the structure of the bridge, and add [guardrails](guardrails.md) on its sides.

## Change the look of the road

Without any image, the object looks like a dirt road. To make your own road, set a **texture** and, optionally, a **normal map** to show its bumps under the lights. There are two ways to use images, set by the **Layout of the images**:

- **Repeated on the whole surface**: for a material, like dirt, stones or plain asphalt.
- **Once from a side to the other**: for an image of the whole width of a road, with its lines, its kerbs or its rails.

The **soft edges** blend the road with the ground. Use a large value for a dirt path, and a very small one for a street or a race track. Set the **visibility of the wheel tracks** to 0 for footpaths and streets.

### Paved sections, wetness and puddles

A road can have a second surface, the **paved texture**, on some of its sections: asphalt in a village, then dirt in the countryside. Choose the **Pave the road** tool and drag along the road to paint these sections, and the tool next to it to remove them.

![A road paved in a village, and a wet road with puddles in a forest](road-paved-wet.jpg)

Where the road is wet, it's darker, and puddles in the wheel tracks reflect the [skybox](/gdevelop5/all-features/scene3d/reference/#effect-skybox) of the layer.

## Cars and characters on the road

Add the [3D physics behavior](/gdevelop5/behaviors/physics3d) to the road, with the "Static" type, so that cars and characters move on its surface. This is needed for bridges, or for roads without a terrain under them.

## Use the road in events

Many games need to know where a car or a character is on the road. The road has a condition and expressions for this:

- **Slow down cars on the grass**: check if the car is on the road with the **Position on the road** condition.
- **Count laps, or show the progress in a race**: the **distance along the road** at the position of the car goes from 0 at the start of the road to its **length** at the end. Compare the distances of the cars to know who is first.
- **Put a car back on the road** after a fall: save its distance along the road when it's on it, then use the X, Y and Z positions and the angle of the road at this distance.
- **Make a character or a car follow the road**: move it toward the position of the road a bit further than its own distance.
- **Change sounds, dust or grip**: check if the road is paved or wet under the car.

Search for "road" in the events editor to find all the conditions and expressions.
