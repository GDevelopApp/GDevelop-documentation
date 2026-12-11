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

With the object's properties window open, you can add an image to the object by clicking in to the "Select an image" text field. From the drop down menu that appears you can choose where the image will come from. Choose the source of the image, and select the image you want to add. The selected image will be displayed in the preview window on the left.

![](AddImageToTiledSprite.png)

####  Change default size

We can change the default size of the tiled sprite object by changing the Default width and Default height value in the object's properties window. This size will determine the size, in pixels, that the object will appear in game when placed.

This will not scale or alter the original image in any way, just the default size of the object when it's placed in to the scene. Each instance can then be resized in the scene editor to cover a different area.

![](ChangeDefaultSizeTiledSprite.png)

####  Scale the object

The size of the tiled sprite affects how much of your image is going to be visible in your game. If the image used in the tiled sprite object is larger than the size it's scaled to in scene, only a portion of the image will be visible.

![](tiled-sprite-3232.png)

If the object is scaled to be larger in pixels than the image used, then the object will repeat the image to fill in the excess space.

![](tiled-sprite-100100.png)

You can use events to change the size and position of a tiled sprite object. Changing the **width** or **height** with an action resizes the area covered by the object: the image is repeated more or fewer times, but is never stretched.

!!! note

    Actions changing the **scale** of a tiled sprite also don't stretch the image: they set the size of the object relative to the size of its image. For example, a scale of 3 makes the object 3 times as large as the image, so the image is displayed 3 times in each direction.

## Scrolling the image with offsets

Tiled sprites have actions to change the **image X offset** and **image Y offset**. Offsets scroll the image inside the object without moving the object itself. This is often used for scrolling backgrounds (like the ground or the clouds of an endless runner), conveyor belts, flowing water and similar effects.

For example, to make a background scroll continuously, add an action that increases the image X offset by `100 * TimeDelta()` at every frame. Increasing the X offset moves the image to the left, and increasing the Y offset moves it up. Because the image repeats, there is no need to reset the offset: the image wraps around seamlessly.

!!! tip

    For a parallax effect, use several tiled sprites (for example, mountains, hills and grass) and scroll each one at a different speed: the farther the layer looks, the slower it should scroll.

## Changing the appearance during the game

Tiled sprites also have actions to:

- change the **image** displayed, for example to switch a floor texture or to show a different pattern when a level changes,
- change the **opacity**, to fade the object in or out,
- change the **tint color**, to colorize the image (white keeps the original colors).

## Examples

!!! tip

        **See it in action!** 🎮
    Open this example online.

[![](Examples1PlatformerTiledSprite.png)](https://editor.gdevelop.io/?create-from-example=old-platformer)

[Open example in GDevelop](https://editor.gdevelop.io/?create-from-example=old-platformer){ .md-button .md-button--primary }

## Reference

All actions, conditions and expressions are listed in [tiled sprite object reference page](/gdevelop5/all-features/tiled-sprite-object/reference/).