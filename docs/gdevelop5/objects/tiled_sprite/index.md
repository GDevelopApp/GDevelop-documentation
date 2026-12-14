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

This will not scale or alter the original image in any way, just the default size of the object when it's placed into the scene. Using the image size (or a multiple of it) is a good choice if you want the image to be repeated a whole number of times. Each instance can then be resized in the scene editor.

![](ChangeDefaultSizeTiledSprite.png)

####  Resize the object

The size of the tiled sprite affects how much of your image is going to be visible in your game. If the image used in the tiled sprite object is larger than the size it's scaled to in scene, only a portion of the image will be visible.

![](tiled-sprite-3232.png)

If the object is scaled to be larger in pixels than the image used, then the object will repeat the image to fill in the excess space.

![](tiled-sprite-100100.png)

The image itself is never stretched: it's always displayed at its original size and repeated starting from the top-left corner of the object. To display the image bigger or smaller, use an image with a different size.

## Changing a tiled sprite with events

You can use events to change the width, height, position, angle and opacity of a tiled sprite object. Tiled sprites also have actions of their own:

- The **image offsets** (X and Y) scroll the image inside the object without moving the object. This is often used for scrolling backgrounds (like the ground or the clouds of an endless runner), conveyor belts, flowing water and similar effects. For example, increasing the X offset by `100 * TimeDelta()` every frame scrolls the image by 100 pixels per second. The image wraps around seamlessly, so the offset can be increased indefinitely.
- The **tint color** colorizes the image (white keeps the original colors).
- The **image** can be replaced by another image resource, for example to switch the look of a background or a platform during the game.

!!! tip

    For a seamless result, use an image that is "tileable": its left edge should match its right edge, and its top edge should match its bottom edge.

## Examples

!!! tip

        **See it in action!** 🎮
    Open this example online.

[![](Examples1PlatformerTiledSprite.png)](https://editor.gdevelop.io/?create-from-example=old-platformer)

[Open example in GDevelop](https://editor.gdevelop.io/?create-from-example=old-platformer){ .md-button .md-button--primary }

## Reference

All actions, conditions and expressions are listed in [tiled sprite object reference page](/gdevelop5/all-features/tiled-sprite-object/reference/).