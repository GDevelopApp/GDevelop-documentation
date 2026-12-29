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

To get notified about the status of the background task, the asynchronous actions have an optional result variable. This variable will be updated with the result of the operation, at the moment the background task has finished.

By checking its value, you get to know when precisely the operation has finished and with which result:

- **"ok"**: The operation was performed without errors.

- **"error"**: Something went wrong while trying to perform the action.

Saving the name of the next level after completing the previous one in a linear puzzle game, need not be done asynchronously.

On the other hand, when trying to add an autosave function to an open-world game with procedurally generated unlimited terrain, the game developer will probably not get around saving the game asynchronously due to the heap of data to be written into the file.

It is up to the game developer to decide which variant of the action is suitable for the individual situation.

### Wait for an asynchronous action to finish

Rather than checking the result variable on every frame, you can make the rest of the event wait for the operation: right-click on the action and choose **Toggle Wait the Action to End**. The next actions and the sub-events will then only run once the operation is finished, while the rest of the game continues to run. Read more about this in [asynchronous events](/gdevelop5/events/async).

This is the easiest way to load a large save file and then use its content: put the events using the loaded variable in sub-events of the event loading the file. They will run even if the operation failed, so still check that the result is `"ok"`.

## Choosing where to save files

File paths must be absolute, and folders are not the same on every computer. Rather than writing a path like `"C:\Users\..."` yourself, start from one of the expressions giving the path to a special folder:

- **Userdata folder**: the best choice for save files and settings, as players don't need to see them.
- **Documents**, **Pictures** and **Desktop folders**: for files that players will want to find, open or share, like screenshots or exported levels.
- **Temp folder**: for files that you don't need to keep. The operating system can delete them at any time.
- **Game executable folder**: to read files distributed next to your game. Avoid saving files here, as players may not have the permission to write in the folder where the game is installed.

Then, add the **Path delimiter** expression between each folder and file name, because it's not the same character on Windows as on Linux and macOS. For example, for a save file:

```
FileSystem::UserdataPath() + FileSystem::PathDelimiter() + "save.json"
```

!!! note

    When you preview your game from the desktop app, the userdata and executable folders are the ones of GDevelop. They will be different once your game is exported.

## Saving and loading data

To save the progress of a player, store everything in a [structure variable](/gdevelop5/all-features/variables/structures-and-arrays) and save this scene variable into a JSON file. A single action is enough to save it, and another one to load it back with all its children. For simple content, like a log or a text written by the player, save and load a text instead.

A few things to know:

- Saving **replaces** the whole content of the file if it already exists. To add a line to an existing file, load its text first, then save it with the new line added.
- Use the **File or directory exists** condition before loading, so that you can start a new game when there is no save yet.
- Players can modify files. If a file does not contain valid JSON, the variable is left unchanged but the result is still `"ok"`: check that the variable contains a child you expect before using it.
- Deleting a file is permanent: it's not moved to the trash.

## Working with folders

Saving a file does not create the missing folders of its path. If you want to use your own folder, for example "Saves", create it first. Add an inverted **File or directory exists** condition to do it only when needed, as creating a folder that already exists can give an error. To create a folder inside another one, create the parent folder first.

To show a list of saves or custom levels, use the action to read a directory. It fills an array variable with the names of all the files and sub-folders, which you can go through with a [for each child variable event](/gdevelop5/events/foreach-child-variable). These are only names: add the path of the folder and the path delimiter before a name to load the file. You can also use the expression returning the extension of a file (like `".json"`) to ignore the other files.

## Example
In order to save a screenshot to the _Pictures_ directory you could write:

```
FileSystem::PicturesPath() + FileSystem::PathDelimiter() + "my_screenshot.png"
```

This will work on Windows, Linux, and macOS.

## Reference

All actions, conditions and expressions are listed in [the file system reference page](/gdevelop5/all-features/filesystem/reference/).