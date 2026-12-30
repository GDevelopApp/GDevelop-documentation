---
title: File system
---
# File system
This extension gives you access to the file system of the pc the game is running on.
!!! note

    This works only on Windows, Linux and MacOS. Mobile games and web games are currently not supported.

## File system versus Storage extension
GDevelop offers two different ways to save data permanently. The storage extension and the file system extension.

Since GDevelop is built upon web technology, at the time of writing, every game is basically a website that either runs directly in a browser (Web export) or inside a stripped-down browser container "Electron" (Windows, macOS, Linux) / "Apache Cordova" (Android, iOS).

All these platforms offer web storage, integrated into the browser component of their runtimes where data can be saved in a dictionary-like key/value style.

For security reasons, web browsers don't let websites write any data to the file system of the computer they are executed on. Only games exported for Windows, macOS, or Linux can use this functionality.

###  Storage

- It is available on all platforms, a game can be exported to.

- It can only hold text and numbers, binary data like screenshots can't be saved to the web storage.

- Its maximum capacity is limited to a few megabytes, depending on the type of web browser the player uses.

- The player has no direct access to web storage.

### File system

- It is only available on Windows, Linux and macOS.

- You can save text and variables (as JSON), and choose where [screenshots](/gdevelop5/all-features/screenshot) are written.

- You are free to choose a folder to save your data.

- There are no limits on the file size.

- The player can edit the files (i.e. manually correct a wrong screen resolution in a config file with a text editor)


## Asynchronous execution
By default, actions get executed synchronously in GDevelop. This means that the game loop waits for each action to finish its execution before it runs the following event.
Actions that take longer than a few milliseconds to execute will freeze the whole execution of the game until they finish.

To avoid these freezes, use the "(Async)" version of the action: the operation is done in the background while the game keeps running. There are two ways to know when it has finished:

- Enable **Wait for the action to end before executing the actions (and subevents) following it** on the action. The next actions and the sub-events will only run once the file operation is done. Read more about this in [asynchronous events](/gdevelop5/events/async).
- Or give a **result variable** to the action, and check its value in other events.

### Check if an operation succeeded

The result variable is set when the operation has finished:

- **"ok"**: The operation was performed without errors.

- **"error"**: Something went wrong while trying to perform the action. For example, the file does not exist, or the game is not allowed to write in this folder.

It's a good idea to check this variable after saving, so that you can warn the player if their progress could not be written. If you reuse the same variable for several operations, reset it to an empty text before each one so that you don't read the result of the previous operation.

Saving the name of the next level after completing the previous one in a linear puzzle game, need not be done asynchronously.

On the other hand, when trying to add an autosave function to an open-world game with procedurally generated unlimited terrain, the game developer will probably not get around saving the game asynchronously due to the heap of data to be written into the file.

It is up to the game developer to decide which variant of the action is suitable for the individual situation.

## Choose where to save files

Paths must be absolute, and they are different on each player's computer. Instead of writing a path like `C:\Users\...` yourself, build it with the expressions giving the special folders of the operating system:

- `FileSystem::UserdataPath()` is the folder for application settings. It's the best choice for save files and configuration files that players don't need to open.
- `FileSystem::DocumentsPath()`, `FileSystem::PicturesPath()` and `FileSystem::DesktopPath()` are good for files that players will want to find, like an exported level or a screenshot.
- `FileSystem::TempPath()` is for temporary files. The operating system can delete them at any time.
- `FileSystem::ExecutableFolderPath()` is the folder containing the game. Use it to read files shipped next to the game, but avoid saving there: the player may not have the permission to write in it.

Use `FileSystem::PathDelimiter()` between folders and file names, as the character is not the same on Windows (`\`) as on Linux and macOS (`/`). For example, to save a screenshot in the _Pictures_ folder:

```
FileSystem::PicturesPath() + FileSystem::PathDelimiter() + "my_screenshot.png"
```

## Save and load a game

The simplest way to save a game in a file is to put everything to remember in a [structure variable](/gdevelop5/all-features/variables/structures-and-arrays), and to save it with **Save a scene variable into a JSON file**. The whole structure is written, including its children. To restore it:

1. Check that the save file exists with the condition **File or directory exists**. It won't the first time the game is launched.
2. Use **Load a scene variable from a JSON file**. The content of the variable is replaced by the content of the file.

As players can edit these files, don't trust their content for anything sensitive, like purchases.

For content which is not a variable, like a log or a custom level format, use the actions to save and load a text instead. Saving always replaces the whole file: to add a line to an existing file, load its text first, add the line to it, then save the result.

!!! warning

    Saving a file does not create missing folders. If you save in a sub-folder, use **Create a directory** first.

    When you don't wait for this action to end, it gives an error if the folder already exists or if its parent folder is missing, so check with **File or directory exists** before. When you wait for it to end, missing parent folders are created too and an existing folder is not an error.

## List the files of a folder

**Read a directory** stores the names of all the files and sub-folders of a folder in an array variable. This is useful to show a list of save files, or to let players add their own levels to a folder.

Use a [For each child variable](/gdevelop5/events/foreach-child-variable) event to go through the array. It contains names only, not full paths, so add the folder and the path delimiter before a name to load the file. If the folder can't be read, the variable contains the text `"error"` instead of an array.

You can keep only some files by checking their extension. For example, `FileSystem::ExtensionName(FileName)` gives `".json"` for `level1.json`. Similarly, `FileSystem::FileName` and `FileSystem::DirectoryName` extract the file name and the folder from a full path.

## Delete files

Deleting a file is permanent: it's not moved to the recycle bin of the player. Ask for a confirmation before deleting a save file, and double-check the path. In particular, never give the path of a folder to **Delete a file (Async)**: if you wait for the action to end, the folder and everything inside it are deleted.

## Reference

All actions, conditions and expressions are listed in [the file system reference page](/gdevelop5/all-features/filesystem/reference/).