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

- You can save any kind of data.

- You are free to choose a folder to save your data.

- There are no limits on the file size.

- The player can edit the files (i.e. manually correct a wrong screen resolution in a config file with a text editor)


## Asynchronous execution
By default, actions get executed synchronously in GDevelop. This means that the game loop waits for each action to finish its execution before it runs the following event.
Actions that take longer than a few milliseconds to execute will freeze the whole execution of the game until they finish.

To avoid these freezes, GDevelop supports asynchronous execution of specific actions. If you choose the "async" version of the action, the operation will be delegated to a background task that runs in parallel to the game loop. After executing an asynchronous action, GDevelop will immediately execute the next event in the event sheet without waiting for the action to finish.

If the following actions need the result (for example, using a save file that was just loaded), enable **Wait for the action to end before executing the actions (and subevents) following it** in the action parameters. The rest of the game continues to run in the meantime. Read more about this in [asynchronous events](/gdevelop5/events/async).

To get notified about the status of the background task, the asynchronous actions have an optional result variable. This variable will be updated with the result of the operation, at the moment the background task has finished.

By checking its value, you get to know when precisely the operation has finished and with which result:

- **"ok"**: The operation was performed without errors.

- **"error"**: Something went wrong while trying to perform the action.

Saving the name of the next level after completing the previous one in a linear puzzle game, need not be done asynchronously.

On the other hand, when trying to add an autosave function to an open-world game with procedurally generated unlimited terrain, the game developer will probably not get around saving the game asynchronously due to the heap of data to be written into the file.

It is up to the game developer to decide which variant of the action is suitable for the individual situation.

## Save and load files

Files can hold either a simple text or the content of a scene variable, saved as JSON. Saving a variable is usually the easiest way to make a save file: put everything to remember (level, score, inventory...) in a single [structure variable](/gdevelop5/all-features/variables/structures-and-arrays), save it to a file, and load it back into the same variable later.

Before loading a file, use the condition **File or directory exists** to handle the case where the player has no save file yet.

When loading a file, keep the option to normalize the file content enabled unless you need the exact original text. It ensures that line breaks are the same for files edited on Windows, macOS or Linux.

!!! warning

    Saving to a file that already exists replaces its content.

## Create folders

Saving a file does not create the missing folders of its path. To store files in your own folder, first check if it exists and create it if needed. When using nested folders, create the parent folder first.

## List the files of a folder

The action **Read a directory** stores the names of all the files and sub-folders of a folder in an array variable. This is useful to show a list of save files, or to let players add their own levels to a folder of your game.

Use a [For each child variable](/gdevelop5/events/foreach-child-variable) event to go through the array. It contains only names, not full paths: add the folder path and the path delimiter before a name to load the file. If the folder can't be read, the variable contains the text "error" instead of an array.

## Delete files

Deleted files are not moved to the recycle bin and can't be recovered, so consider asking the player for a confirmation first.

!!! warning

    When **Delete a file (Async)** is set to wait for the action to end, it also deletes folders, including everything inside them. Double-check the path you give to this action.

## Expressions
These expressions return the path to special folders on the users' operating system. If you use these expressions for loading and saving files it will be guaranteed to work on all supported operating systems. (Currently Windows, Linux, and macOS)
!!! tip

    The following gives detailed descriptions of what each of the Filesystem expressions are for. To see the syntax of the expressions refer to the filesystem section of [this article](/gdevelop5/all-features/expressions-reference). It is _strongly recommended_ that you do not manually type any expressions, and instead use the expression builder as [mentioned here](/gdevelop5/all-features/expressions).
####  Desktop folder
This expression returns the operating system independent path to the _Desktop_ folder of the user that runs your game.
####  Documents folder
This expression returns the operating system independent path to the _Documents_ folder of the user that runs your game.
This is the standard folder for storing documents.
####  This games executable folder
This expression returns the operating system independent path to the folder where your game is being executed from.
####  Pictures folder
This expression returns the operating system independent path to the _Pictures_ folder of the user that runs your game.
This is the standard folder for storing images.
####  Temp folder
This expression returns the operating system independent path to the _Temp_ folder of the user that runs your game.
This folder is used for temporary files that your operating system can delete at any time.
####  Userdata folder
This expression returns the operating system independent path to the _UserData_ folder of the user that runs your game.
This folder is used for storing application settings.
####  Path delimiter
This expression returns the operating system independent path delimiter character. ("\" on Windows and "/" on Linux and macOS).
Use this expression to build cross-platform file paths that can be accessed on all supported operating systems.

#### Parts of a path
Other expressions extract the folder, the file name or the extension from a path. For example, `FileSystem::FileName` gives "level1.json" for a path ending with this file, and `FileSystem::ExtensionName` gives ".json". This is useful to keep only the files of a given type after reading a folder.

## Example
In order to save a screenshot to the _Pictures_ directory you could write:

```
FileSystem::PicturesPath() + FileSystem::PathDelimiter() + "my_screenshot.png"
```

This will work on Windows, Linux, and macOS.

## Reference

All actions, conditions and expressions are listed in [the file system reference page](/gdevelop5/all-features/filesystem/reference/).