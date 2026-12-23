---
title: Bitmap Text
---
# Bitmap Text

A Bitmap Text displays a text using a "Bitmap Font" (an image representing characters). This is more performant than a traditional Text object and it allows for complete control of the characters aesthetic.

It's especially useful for scores, titles, button labels, and pixel-art games...

!!! note

        As all characters are designed in an external editor, and a texture is generated with these characters, a Bitmap Text is more performant to render but also way less flexible, in particular, if you want to display a text entered by a user in any language. If that's the case, take a look at the [Text object](/gdevelop5/objects/text) or at the [BBtext object](/gdevelop5/objects/bbtext).


![](pasted/20210510-003631.png)

## Creating "Bitmap Font" files

A font is represented by two files:

- **Bitmap Atlas image** : This file is the image that contains all characters that can be drawn. The file format must be PNG.
- **Bitmap Font** : This file contains the data related to characters that can be drawn, the engine uses this data for knowing which characters render on screen. The file format must be FNT or XML.

These two files can be created with an external editor to generate bitmap fonts, for example:

* **[snowb](https://snowb.org/)** (Web) Export with  **.fnt (BMFont TEXT)**

* **[bmFont](https://www.angelcode.com/products/bmfont/)** (Windows)
* **[bmGlyph](https://www.bmglyph.com/)** (macOS)

* **[Hiero](https://libgdx.com/wiki/tools/hiero)** (Windows/Linux/OS X)

## Text alignment

Bitmap text objects support both horizontal and vertical text alignment:

* **Horizontal alignment** can be set to Left, Center, or Right. This determines how text lines align relative to the object's position.
* **Vertical alignment** can be set to Top, Center, or Bottom. This controls the vertical positioning of the entire text block within the object.

These alignment options are particularly useful when positioning text elements in UI designs or when the text content changes dynamically during gameplay.

## Wrapping width

You can configure a wrapping width to make text automatically wrap to multiple lines when it reaches a specified width. This is useful for creating text boxes, dialogue windows, or any situation where text needs to fit within a specific area. When wrapping is enabled, the text will break into multiple lines at word boundaries.

## Font size and scale

Because the characters are pre-rendered, the font size can't be changed in GDevelop. But the object still has a scale property that can be used to make your text bigger or smaller. Note that the rendering quality can be affected, because the font generated is not designed to be rescaled. Bold and pixel art style fonts often work bests when scaled up or down by even number intervals.

## Font color and tint

As characters are pre-rendered, the font color can also not be changed. Though GDevelop does still allows you to change the tint applied to the rendered characters.

If you generate a Bitmap Font with white characters, and you use the tint action to tint the object blue, the text will be displayed with this blue color. If your Bitmap Font is grey, and the tint blue, the colours will be mixed with each other.

The current tint can be read with an expression, for example to apply the same color to another object.

## Reference

All actions, conditions and expressions are listed in [the bitmap text object reference page](/gdevelop5/all-features/bitmap-text/reference/).
