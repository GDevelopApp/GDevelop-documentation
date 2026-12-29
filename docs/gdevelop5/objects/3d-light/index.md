---
title: 3D Lights
---
# 3D Lights

3D Light objects can be moved around the scene and emit light from their center. They can also cast shadows for 3D objects.

- A [spot light](/gdevelop5/extensions/light3d/#3d-spot-light) lights up a cone-shaped area, similar to a flashlight.
- A [point light](/gdevelop5/extensions/light3d/#3d-point-light) lights up in all directions, similar to a fire or a light bulb.

![3D lights in the GDevelop editor](3d-light-in-editor.png)

## Light layer effects

Light effects are "global lights" configured through [layer effects](/gdevelop5/interface/scene-editor/layer-effects):

- A [directional light](/gdevelop5/all-features/scene3d/reference/#effect-directional-light) acts as a very distant light source, like the sun. It can cast shadows for 3D objects. When used on its own, the unlit side of an object appears completely black, which is why it's commonly paired with a hemisphere light.
- An [ambient light](/gdevelop5/all-features/scene3d/reference/#effect-ambient-light) illuminates objects evenly from every direction. Since it produces no shading, objects can look flat — this is why a hemisphere light is usually preferred.
- A [hemisphere light](/gdevelop5/all-features/scene3d/reference/#effect-hemisphere-light) illuminates objects from every direction using a gradient between two colors. It is often combined with a directional light for more realistic lighting.

Contrary to 3D light objects, light effects don't have a position in the scene, but their direction can be adjusted using two angles.

## Directional light shadows

By default, a directional light draws shadows only for what the camera sees, up to its **Shadow distance**. Reducing this distance concentrates the shadow map on a smaller area, making shadows sharper. The **Shadow intensity** controls how dark the shadows are, and the **Shadow softness** blurs their edges.

Choose the **Automatic** shadow quality to adapt shadows to the device: they are sharp on powerful computers and lighter on mobile phones, and their quality is lowered if the game is too slow. Distant shadows, explained below, are then only drawn in high quality. See [how to adapt the graphics quality](/gdevelop5/tutorials/how-to-debug-poor-performance/#adapt-the-graphics-quality-to-the-device).

### Shadows in large outdoor scenes

In an open world or a racing game, a short shadow distance leaves the trees and buildings far away without any shadow, while a long one makes the shadows near the player blurry. Set a **Distant shadows distance** to get both: shadows stay sharp up to the shadow distance, then less precise shadows are used up to this second distance.

![A village where the houses and trees far away have shadows only with distant shadows](distant-shadows.jpg)

The objects far away must then be drawn a second time to compute their shadows. This is usually worth it for landscapes, but it can be slow in scenes with a lot of objects casting shadows. Disable the shadows of small objects, like grass or pebbles, and consider doing without distant shadows on mobile phones.

## Light shafts

The **Light shafts** layer effect shows the rays of the sun in the air: between the trees of a forest, through a window, or around a building at sunset.

![The sun behind a tree, with and without light shafts](light-shafts.jpg)

The rays come from the shadows of the directional light, so they only appear if the layer has a directional light with **Shadow casting** enabled, and objects casting shadows. If you don't see them:

- Look in the direction of the sun, with objects partly hiding it. A low sun gives the most visible rays.
- Check that the **Distance** of the effect is not longer than the **Shadow distance** of the directional light.

!!! note

    Distant shadows and light shafts don't work with the legacy **Rendering mode** of the directional light, which may still be used by older projects. Choose "Fitted to camera view" instead.

## Setting the mood with color grading

The **Color grading** layer effect gives a style to the whole image, like the final touch made on a movie: warm highlights for a sunset, blue shadows for a cold night, darker corners and film grain for a horror game.

![A field of sunflowers, with and without color grading](color-grading.jpg)

Tints work best when they are subtle: start from a grey, which doesn't change the colors, and move slightly toward the color you want.

!!! tip

    Effects are applied one after the other, so their order matters. A good order for a realistic outdoor scene is: ambient occlusion, light shafts, bloom, tone mapping, then color grading.

    If ambient occlusion makes sunny areas look dirty, increase its **Preserve bright areas** property.

These effects make games look better but have a cost, especially on mobile phones. See [how to adapt the resolution to the device](/gdevelop5/tutorials/how-to-debug-poor-performance/#adapt-the-resolution-of-3d-games).

## Avoiding shadow artifacts

When [3D model objects](/gdevelop5/objects/3d-model/) both cast and receive shadows, you may notice darkened patterns appearing on their surfaces. The **Shadow bias** property of lights can be used to prevent this issue, known as "shadow acne". Choose a value small enough to avoid creating a visible gap between shadows and objects (such as `0.001`), but not so small that it causes shadow glitches at low or medium quality settings.

Directional lights also offer a **Shadow normal bias** to remove shadow acne without detaching shadows from the objects casting them. Expressed in texels of the shadow map, a value of `1` is usually enough.

## Displaying more light objects

Light objects can be demanding on the GPU, especially when they cast shadows. To allow game creators to add many lights to a scene, the engine automatically hides the lights farthest from the camera. By default, the limits are:

- 20 visible light objects
- 4 light objects casting shadows

These limits can be adjusted using the **Max lights count** and **Max lights with shadow count** actions. Be aware that setting values too high can cause games to crash, as WebGL has its own internal limits.
