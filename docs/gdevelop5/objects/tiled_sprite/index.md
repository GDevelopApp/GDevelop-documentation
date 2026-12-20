---
title: Tiled Sprite
---
# Tiled Sprite

A tiled sprite [object](/gdevelop5/objects) allows us to use repeating images in our games. Increasing the width or height of the object will cause it to repeat its image, rather than stretching the image like a normal sprite object.

A tiled sprite object can be used to create platforms in a platform game, health bars, status bars, repeating wall tiles, repeating backgrounds, etc.

![](tiled-sprite-object.png)

####  Add a tiled sprite object

To create a new Tiled Sprite object, click the "Add a new object" button at the bottom of the Objects list, and select  "Tiled Sprite" from the window that opens. Alternatively, you can search through the asset store to add an already made tiled sprite object to the scene.

![](AddTiledSprite.png)

####  Open object properties

After creating the object or adding it to your game from the asset store, you can examine the object's properties. To open the newly created object's properties, right-click on the object and select "Edit object" from the popup list that appears, or double click on the object.

####  Add an image

With the object's properties window open, you can add an image to the object by clicking in to the "Select an image" text field. From the drop down menu that appears you can chose where the image will come from. Chose the source of the image, and select the image you want to add. The selected image will be displayed in the preview window on the left.

![](AddImageToTiledSprite.png)

####  Change default size

We can change the default size of the tiled sprite object by changing the Default width and Default height value in the object's properties window. This size will determine the size, in pixels, that the object will appear in game when placed.

This will not scale or alter the original image in any way, just the default size of the object when it's placed in to the scene. Using a multiple of the image size (for example 3 times the image width) ensures that the image repeats a whole number of times, without a cut tile at the right or bottom edge.

![](ChangeDefaultSizeTiledSprite.png)

####  Scale the object

The size of the tiled sprite affects how much of your image is going to be visible in your game. If the image used in the tiled sprite object is larger than the size it's scaled to in scene, only a portion of the image will be visible.

![](tiled-sprite-3232.png)

If the object is scaled to be larger in pixels than the image used, then the object will repeat the image to fill in the excess space.

![](tiled-sprite-100100.png)

The image is always displayed at its original size and repeated starting from the top-left corner of the object. Resizing the object (in the scene editor or with the width, height or size actions) only changes how many times the image is repeated. If you want bigger or smaller tiles, use a bigger or smaller image.

## Scroll the image with offsets

You can use events to change the size and position of a tiled sprite object, and tiled sprites also have actions of their own: the **image offsets** scroll the image inside the object without moving the object. This is often used for scrolling backgrounds (like the ground or the clouds of an endless runner), conveyor belts, flowing water and similar effects.

For example, to make a background scroll continuously to the left, add an action changing its **Image X offset** by adding `100 * TimeDelta()` every frame (100 being the speed in pixels per second). Increasing the X offset moves the image to the left, and increasing the Y offset moves it up. The offset can increase indefinitely: the image loops seamlessly, so there is no need to reset it.

!!! tip

    To create a parallax effect, use several tiled sprites (for example mountains, hills and clouds) placed on top of each other and scroll the farthest ones more slowly than the closest ones. You can also keep the tiled sprites fixed on screen by putting them on a separate layer that doesn't follow the camera, and compute the offset from the camera position (for example `CameraX() * 0.5`).

## Change the appearance

The image of a tiled sprite can be changed during the game with the **Image** action, which is useful to change a floor texture or a background depending on the level. Tiled sprites also support opacity and a **tint color**, which multiplies the colors of the image (for example to make a background darker at night or tint a wall in red when damaged).

## Examples

!!! tip

        **See it in action!** 🎮
    Open this example online.

[![](Examples1PlatformerTiledSprite.png)](https://editor.gdevelop.io/?create-from-example=old-platformer)

[Open example in GDevelop](https://editor.gdevelop.io/?create-from-example=old-platformer){ .md-button .md-button--primary }

## Reference

All actions, conditions and expressions are listed in [tiled sprite object reference page](/gdevelop5/all-features/tiled-sprite-object/reference/).