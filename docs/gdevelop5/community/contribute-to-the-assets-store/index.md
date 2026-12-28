---
title: Submit an Asset Pack
---

# Submit an Asset Pack

Publish on GDevelop's asset store, you can publish royalty-free, public domain assets, or even [sell your own game art](/gdevelop5/community/sell-asset-pack-store).

GDevelop streamlines the integration of assets into game projects, eliminating the need for manually editing the assets. To ensure seamless compatibility with the asset store, submitted art must adhere to specific technical requirements. These constraints are easily managed within the engine: simply create objects with your art, configure the objects appropriately, and GDevelop will handle the necessary processing to export your assets in a [`.gdo` file format](#package-your-art) ready for the asset store.

Before integrating your art into a pack, you'll need to consider its fundamental elements, such as a thumbnail, title, description, and other key details. Let's explore each of these components that define an asset pack.

## Get your pack ready

### Make a thumbnail & previews files

A pack with an attractive thumbnail makes it more visible. Additional images can help them decide if a pack suits their needs. Use contrasting colors to make your thumbnail stand out. The thumbnail should accurately represent the contents of the pack. Thumbnails that show assets in context are preferred over simple grids of assets.

All preview images and the thumbnail must be submitted inside a folder named `previewImages`.

**Thumbnail requirements:**

- Size: 16:9 ratio. Example: `1280x720` or `1920x1080`
- File: `.png`
- Name: `thumbnail.png`

**Previews of your assets:** Extra images that display your pack to convince the user to purchase it. If you contribute a Free Asset Pack, preview assets are not mandatory.

- They can be from 1 to 9
- Must be named `preview1.png`, `preview2.png`, ..., `preview9.png`
- Must be 16:9, `1280x720` or `1920x1080`
- File format in `.png` or `.gif`

### Name your pack

Having a good title is important, buyers search using keywords. Choose a unique and short title that represents your pack.
A good asset pack title is concise, descriptive, and engaging, clearly indicating the pack's primary content and making it easily discoverable and memorable for users.

### Get a description

A good asset pack description clearly and concisely communicates the contents and value of the pack to potential users by highlighting included items, intended use cases, and any relevant details.

### Define a price

(This step can be skipped for free packs.)

A paid pack can have two different prices, to fit the needs of the buyer.

- **Single Commercial**: The price for one commercial game only.
- **Unlimited Commercial**: The price for unlimited commercial games, an unlimited number of projects and platforms.

Usually the Unlimited Commercial price is 20% to 30% more expensive.
You can mention the prices in Euro (€) or USD ($).

### Choose a category

Your pack must comply with at least one of these main categories:

- Full Game Asset Packs
- Prefabs (Ready-to-use Objects)
- UI/Interface
- Visual Effects
- Backgrounds
- Characters
- Props
- Sounds and musics
- Ready-made games

### File organization for submission

A pack is organized into folders. Each folders name will be used by the asset store as tags to let users search for assets.
The folders name should not be too specific, because that is the purpose of object names. For example, objects `BlueCar` and `RedCar` should be in a folder named `Vehicle` and not `Car` because it allows users to browse every vehicle in the asset store. Users can still find cars easily, since the search bar also looks at object names.

Some examples of folder names

- Character
- Animal
- Plant
- Vehicle
- Building
- Collectable
- Rock
- Ground
- Wall
- Furniture
- Prop
- Weapon
- Food

!!! note

    When a pack contains a lot of objects, more specific folders and sub-folders can be used.

### Follow naming best practices

The object names must be descriptive. They are used by the search engine of the asset store.

Examples of good names:

- Tall Palm Tree
- Desert Background
- Yellow Sport Car

Generic names to avoid:

- Building 5
- Player
- Item 37
- Robert (a proper noun)

### Include a license

Put a `license.txt` file in the folder of your pack, with your name (or the name of the original author).

!!! danger

    Free asset packs with unclear licenses won't be accepted. In this case, you should get in touch with the author for clarifications and ask if they allow redistribution of their assets. The license must:

    - Allow to use the assets for free and for any purpose
    - Allow modifications or derived work
    - State if attribution is required or not

## Package your art

Asset packs are created directly in the GDevelop editor: set up your objects with your art, then export them. The exported `.gdo` file contains the complete configuration of the objects and the folders you organized them in.

!!! warning

    Always use the editor to create the `.gdo` file. Don't write or modify it by hand, with a script or with an AI tool: the objects could be broken or impossible to import.

<div class="video-container">
  <iframe src="https://www.youtube.com/embed/gP-BLpGyRbk" frameborder="0" allowfullscreen></iframe>
</div>

### Export your pack

- Create an empty scene.
- Create objects that use your art, and organize them in folders.
- Right-click on **Scene Objects** and choose **Export all objects as assets**.
- In the dialog, choose **Export as a pack**.

![](export-gdo.png)

### Check your pack by importing it

Before submitting your pack, make sure that it works as expected for the creators who will use it:

- Open a new, empty project.
- Right-click on **Scene Objects** and choose **Import assets**, then select your `.gdo` file.
- Add the objects to the scene and check their animations, sizes and collision masks.

If something is wrong, fix the objects in your original project and export the pack again.

### Fit art with an object

Your files must all match an object type, please [follow the object page](/gdevelop5/objects/) which details each type and will help you to integrate your files correctly.

### Fonts

Put the fonts into a `Font` folder.
Formats supported are:

- .ttf
- .otf

### Package audio

Put your audio files `.aac`, `.wav`, `.mp3` (prefer `.aac`) directly into an `Audio` folder, with the name to be displayed: `Laser effect.aac`, `Background music.aac`.

!!! warning

        🚨 Careful about the size! Players are sensitive to the size of a game download (especially on mobile and on the web). **Try to keep music file sizes around 1 to 2 MB.  In rare cases, these can be 4 or 5 MB, but not larger.** Consider downgrading the quality a bit to keep the music files around these sizes.
    Sound effects are usually even smaller. If a sound file is larger than 200 or 300 KB, consider downgrading the quality.

A great tool to convert audio files to AAC format is [fre:ac](https://www.freac.org/). It's free, open-source, cross-platform and can process batches of files.

- Choose the encoder called "Fraunhofer FDK AAC Encoder".
- Select "File format > AAC"
- Select "Quality > Set Quality > 3"

![](freac-aac.jpg)

![](freac-quality.jpg)

### Other objects

If you are in doubt, ask to the GDevelop team or the community if your files can be supported by an objects, or fit a [custom objects (prefab)](/gdevelop5/objects/custom-objects-prefab-template/).

### Limitations

GDevelop have several limitation for now, as they are:

!!! note

    - Sprite sheets **are not supported yet**! Each animation frame must **be a separate image**.
    - Each animation image must have the same pixel size as the other animation states.
    - GDevelop does not support image the origin point for different animations yet.
    - Audio files are not yet supported within the `.gdo` format. Please place your audio files in an `Audio` folder located in the same directory as your `.gdo` file. Subsequently, compress both the `.gdo` file and the Audio folder into a `.zip` or `.rar` archive for submission via the application form.

## Something unclear?

Ask a question on [this Trello board](https://trello.com/c/s8RctC9M/2-asset-rules-and-regulations) card.

## Submitting the asset pack

When you're ready to submit your asset pack (free or paid), compress the folder containing the `.gdo` file exported from GDevelop, along with your `previewImages` folder, your license and, if any, your `Audio` and `Font` folders. Then send it to GDevelop by filling the application form with the button below:

[Send my asset pack on the GDevelop's store](https://forms.gle/F1qU2V3MwZ91zqRn9){ .md-button .md-button--primary }
