---
title: Project Manager
---
# Project Manager

When a project is opened, you can click on the top-left 3 line button on the toolbar to access the project manager.

![](Project-editor-closed.png)

The project manager shows the structure of your entire game.

![](Project-editor-opened.png)

You can fold and unfold each category by clicking on the small arrow next to each category.

  * **1. Game settings:** This is where you can customize the global settings of the game. For example, the default size of the game window or the package name for Android and iOS. You can see [all settings in "Properties"](/gdevelop5/interface/project-manager/properties). You can also [set the icons for your game](/gdevelop5/interface/project-manager/icons) and [manage the resources](/gdevelop5/interface/project-manager/resources) from the game.

  * **2. Scenes:** Scenes are the different screens and levels in your game. Everything in GDevelop is created in [scenes](/gdevelop5/interface/scene-editor). By default, the first scene in the list is loaded when the game starts. To start the game from a different scene without reordering the list, right-click that scene and choose **Set as start scene** (the start scene is then marked with a flag).

  * **3. Extensions:** Extend GDevelop and make your objects and logic more modular by creating **custom behaviors**, new actions, conditions, expressions, or even custom objects using events. [Read more about extensions](/gdevelop5/extensions/create) to learn how to create them, use them in your game and share them.

  * **4. External events:** [External events](/gdevelop5/interface/events-editor/External-events) are event sheets that are not linked to any particular scene. You can create an external event sheet and then link to it anywhere in your game's events. This allows developers to create their game logic once, and then reuse that logic throughout their project.

  * **5.External layouts:** Similar to external events, you can create an external layout for anything you want to use throughout your project(like UI and menu set ups), and then load them into any scene you choose. See [External Layouts](/gdevelop5/interface/scene-editor/external-layouts) to learn how to use them.

## Organize the project with folders

When a game grows, you can group scenes, extensions, external events, external layouts and [gameplay tests](/gdevelop5/interface/gameplay-tests) in folders: for example, a folder for the levels and another one for the menus. Right-click an item and choose **Move to folder**, or drag it to a folder. Right-click a folder to rename it or to add another folder inside.

!!! warning

    Deleting a folder also deletes what it contains.
