---
title: Screenshot extension
---
# Screenshot extension

This extension lets you save a screenshot of the running game in a specified folder.

Note: As of GDevelop 5.0.0-beta92 the screenshot action is no longer an extension. Just add an action and search for `screenshot` or go to `Other Actions`/`Screenshot`/`Take screenshot`.

### Actions

#### Take screenshot

Use this action to save a screenshot of everything which is currently drawn on the game window into a *png* file. If the save path does not contain `.png`, the extension is automatically added at the end of the file name.

!!! warning

    Saving a screenshot requires access to the file system, so this action only works in games exported for **Windows, macOS or Linux** (and in previews launched from the desktop version of GDevelop). In web browsers and on mobile (Android/iOS), the action does nothing.

##### Parameters:

**Save path**: The file path where the screenshot should be saved.

The save path needs to be an absolute path on the file system (Like "C:\MyFolder\MyScreenshot.png" on Windows).

Relative paths are not supported.

!!! note

    In order to create a game that runs on all supported platforms you should use the special folders from the file system extension in combination with the path separator. These determine the path to common folders like *Pictures*, *Documents* or *Desktop* automatically. You can read more about it in [this article](/gdevelop5/all-features/filesystem).

## Example

This path:

```
FileSystem::PicturesPath() + FileSystem::PathDelimiter() + "my_screenshot.png"
```

This will save the screenshot to the *Pictures* folder on Windows, Linux and macOS.

A file that already exists at the save path is overwritten. To keep every screenshot (for example, when the player presses a "screenshot" key several times), make each file name unique, for instance by adding the current time:

```
FileSystem::PicturesPath() + FileSystem::PathDelimiter() + "screenshot_" + ToString(Time("timestamp")) + ".png"
```

The file is written in the background after the action is run: if the screenshot can't be saved (for example, because the folder doesn't exist or isn't writable), an error is logged in the console but the game continues normally. Make sure the folder exists before taking the screenshot (you can create it with the *Create a directory* action of the [file system extension](/gdevelop5/all-features/filesystem)).

## Reference

All actions, conditions and expressions are listed in [the screenshot extension reference page](/gdevelop5/all-features/screenshot/reference/).