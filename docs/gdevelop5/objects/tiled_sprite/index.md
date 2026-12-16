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

After creating the object or adding it to your game from the asset store, you can examine the object's properties. To open the newly created object's properties, right-click on the object and selecting "Edit object" from the popup list that appears, or double click on the object.

####  Add an image

With the object's properties window open, you can add an image to the object by clicking in to the "Select an image" text field. From the drop down menu that appears you can chose where the image will come from. Chose the source of the image, and select the image you want to add. The selected image will be displayed in the preview window on the left.

![](AddImageToTiledSprite.png)

####  Change default size

We can change the default size of the tiled sprite object by changing the Default width and Default height value in the object's properties window. This size will determine the size, in pixels, that the object will appear in game when placed.

This will not scale or alter the original image in any way, just the default size of the object when it's placed in to the scene. Using the size of the image (or a multiple of it) makes the image repeat a whole number of times, without being cut on the right or bottom edges.

![](ChangeDefaultSizeTiledSprite.png)

####  Scale the object

The size of the tiled sprite affects how much of your image is going to be visible in your game. If the image used in the tiled sprite object is larger than the size it's scaled to in scene, only a portion of the image will be visible.

![](tiled-sprite-3232.png)

If the object is scaled to be larger in pixels than the image used, then the object will repeat the image to fill in the excess space.

![](tiled-sprite-100100.png)

You can use events to change the scale and position of a tiled sprite object, and tiled sprites also have actions of their own: the **offsets** scroll the image inside the object without moving the object. This is often used for scrolling backgrounds (like the ground or the clouds of an endless runner) and similar effects.

####  Scroll the image with offsets

The **Image X Offset** and **Image Y Offset** actions shift the repeated image inside the object. Increasing the X offset makes the image move to the left, and increasing the Y offset makes it move up. Because the image repeats, it loops seamlessly whatever the offset value.

For example, to make an infinitely scrolling background, add an event without conditions with the action "Change the X offset of Background: add `100 * TimeDelta()`". The image will scroll at 100 pixels per second, while the object itself stays in place (you can make it cover the whole screen, or put it on a layer whose camera does not move). Use different speeds on several tiled sprites placed on top of each other to create a parallax effect.

!!! tip

    Changing the offset is better than moving the object itself: the object never leaves the screen, and you don't have to create, move or delete copies of it to make the background look infinite.

####  Change the image and color

The image displayed by a tiled sprite can be changed during the game with the **Image** action, by choosing another image resource of the project. The **Tint color** action multiplies the image by a color, which is useful to darken a background at night or to flash a health bar in red. Tiled sprites can also be rotated: rotation happens around the center of the object.

## Examples

!!! tip

        **See it in action!** 🎮
    Open this example online.

[![](Examples1PlatformerTiledSprite.png)](https://editor.gdevelop.io/?create-from-example=old-platformer)

[Open example in GDevelop](https://editor.gdevelop.io/?create-from-example=old-platformer){ .md-button .md-button--primary }

## Reference

All actions, conditions and expressions are listed in [tiled sprite object reference page](/gdevelop5/all-features/tiled-sprite-object/reference/).