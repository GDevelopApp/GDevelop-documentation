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

This will not scale or alter the original image in any way, just the default size of the object when it's placed in to the scene. Each instance can then be resized in the scene editor to show more or fewer repetitions of the image.

![](ChangeDefaultSizeTiledSprite.png)

####  Scale the object

The size of the tiled sprite affects how much of your image is going to be visible in your game. If the image used in the tiled sprite object is larger than the size it's scaled to in scene, only a portion of the image will be visible.

![](tiled-sprite-3232.png)

If the object is scaled to be larger in pixels than the image used, then the object will repeat the image to fill in the excess space.

![](tiled-sprite-100100.png)

You can use events to change the size and position of a tiled sprite object.

!!! note

    Changing the **scale** of a tiled sprite does not make its image bigger or smaller: it changes the size of the object, which then shows more (or fewer) repetitions of the image. For example, a scale of 2 makes the object twice as large as its image, so the image is repeated twice in each direction. If you need a bigger image, resize the image itself or use a [sprite](/gdevelop5/objects/sprite) instead.

## Scrolling the image with offsets

Tiled sprites have **Image X offset** and **Image Y offset** actions: they scroll the image inside the object without moving the object. This is often used for scrolling backgrounds (like the ground or the clouds of an endless runner), conveyor belts, flowing water and similar effects.

Increasing the X offset moves the image to the left, and increasing the Y offset moves it up. To make a background scroll continuously, add to the offset a value multiplied by `TimeDelta()` at every frame, so that the speed is the same whatever the frame rate of the device. The image wraps around seamlessly, so there is no need to reset the offset.

For a parallax effect, use several tiled sprites (for example mountains, hills and clouds) and scroll the ones in the distance more slowly than the ones in the foreground.

## Changing the appearance

Tiled sprites can be changed during the game with events:

- The **Image** action replaces the repeated image by another one from the project resources. This is useful to change a floor texture, or to show a different background according to the level.
- The **Tint color** action multiplies the colors of the image by a color (white keeps the original colors). It's an easy way to make a background darker at night, or to make a platform flash red.
- The **opacity** can be changed to make the object partially or fully transparent.

## Examples

!!! tip

        **See it in action!** 🎮
    Open this example online.

[![](Examples1PlatformerTiledSprite.png)](https://editor.gdevelop.io/?create-from-example=old-platformer)

[Open example in GDevelop](https://editor.gdevelop.io/?create-from-example=old-platformer){ .md-button .md-button--primary }

## Reference

All actions, conditions and expressions are listed in [tiled sprite object reference page](/gdevelop5/all-features/tiled-sprite-object/reference/).