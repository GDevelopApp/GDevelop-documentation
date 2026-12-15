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

With the object's properties window open, you can add an image to the object by clicking into the "Select an image" text field. From the drop down menu that appears you can choose where the image will come from. Choose the source of the image, and select the image you want to add. The selected image will be displayed in the preview window on the left.

![](AddImageToTiledSprite.png)

####  Change default size

We can change the default size of the tiled sprite object by changing the Default width and Default height value in the object's properties window. This size will determine the size, in pixels, that the object will appear in game when placed.

This will not scale or alter the original image in any way, just the default size of the object when it's placed into the scene. Using the width and height of the image (in pixels) is usually a good choice. Each instance can then be resized individually in the scene editor.

![](ChangeDefaultSizeTiledSprite.png)

####  Scale the object

The size of the tiled sprite affects how much of your image is going to be visible in your game. If the image used in the tiled sprite object is larger than the size it's scaled to in scene, only a portion of the image will be visible.

![](tiled-sprite-3232.png)

If the object is scaled to be larger in pixels than the image used, then the object will repeat the image to fill in the excess space.

![](tiled-sprite-100100.png)

!!! note

    Changing the scale of a tiled sprite with events does not stretch the image: it changes the size of the object, so the image is repeated more (or less). A scale of 2 makes the object twice as large as the image, showing it repeated twice on each axis.

## Scroll the image with offsets

You can use events to change the size and position of a tiled sprite object, and tiled sprites also have actions of their own: the **image offsets** (X and Y, in pixels) scroll the image inside the object without moving the object. Increasing the X offset moves the image to the left and increasing the Y offset moves it up. Because the image is repeated, the scrolling never shows a gap, so you can keep increasing the offset forever.

This is often used for scrolling backgrounds (like the ground or the clouds of an endless runner) and parallax effects. For example, to make clouds scroll continuously, add an action changing the X offset of the object by adding `50 * TimeDelta()` every frame: the clouds will move by 50 pixels per second, whatever the frame rate of the game.

## Change the appearance

- The **image** of a tiled sprite can be changed during the game with an action, for example to switch a floor texture when a level changes.
- The **tint** color can be changed to colorize the image (white keeps the original colors), and the **opacity** can be changed to make it partially transparent.
- Like most objects, [effects](/gdevelop5/objects/effects) can be added to a tiled sprite.

!!! tip

    For a large background that does not need to repeat, a [Sprite](/gdevelop5/objects/sprite) is usually simpler. Read [how to display a big background](/gdevelop5/tutorials/how-to-display-big-background) for more tips.

## Examples

!!! tip

        **See it in action!** 🎮
    Open this example online.

[![](Examples1PlatformerTiledSprite.png)](https://editor.gdevelop.io/?create-from-example=old-platformer)

[Open example in GDevelop](https://editor.gdevelop.io/?create-from-example=old-platformer){ .md-button .md-button--primary }

## Reference

All actions, conditions and expressions are listed in [tiled sprite object reference page](/gdevelop5/all-features/tiled-sprite-object/reference/).