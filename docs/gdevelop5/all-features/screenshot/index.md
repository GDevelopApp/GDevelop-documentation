---
title: Screenshot extension
---
# Screenshot extension

This extension lets you save a screenshot of the running game in a specified folder.

To use it, add an action and search for `screenshot`.

!!! warning

    Screenshots can only be saved when the game runs as a desktop app (Windows, macOS, Linux), including previews launched from the desktop version of GDevelop. On the web and in mobile apps, the action does nothing.

### Actions

#### Take screenshot

Use this action to save a screenshot of everything which is currently drawn on the game window into a *png* file.

##### Parameters:

**Save path**: The file path where the screenshot should be saved.

The save path needs to be an absolute path on the file system (Like "C:\MyFolder\MyScreenshot.png" on Windows).

Relative paths are not supported. If the path does not contain `.png`, the extension is added automatically. The folder must already exist: if it doesn't, the screenshot is not saved (you can create it first with the *Create a directory* action of the [file system extension](/gdevelop5/all-features/filesystem)).

An existing file at the same path is overwritten. The file is written in the background, so it may not be available immediately on the frame the action is run.

!!! note

    In order to create a game that runs on all supported platforms you should use the special folders from the file system extension in combination with the path separator. These determine the path to common folders like *Pictures*, *Documents* or *Desktop* automatically. You can read more about it in [this article](/gdevelop5/all-features/filesystem).

## Example

This path:

```
FileSystem::PicturesPath() + FileSystem::PathDelimiter() + "my_screenshot.png"
```

This will save the screenshot to the *Pictures* folder on Windows, Linux and MacOS.

To keep every screenshot instead of overwriting the previous one, include a unique value in the file name, like the current time:

```
FileSystem::PicturesPath() + FileSystem::PathDelimiter() + "screenshot_" + ToString(Time("timestamp")) + ".png"
```

## Reference

All actions, conditions and expressions are listed in [the screenshot extension reference page](/gdevelop5/all-features/screenshot/reference/).