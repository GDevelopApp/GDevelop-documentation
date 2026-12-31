---
title: Steamworks
---

# Steamworks (Steam integration)

GDevelop has native support for Steamworks, a suite of tools provided by Steam to help integrate your game with their platform and provide common game development features, including:

- Achievements
- Cloud saves
- Matchmaking (lobbies)
- UGC (User Generated Content) Workshop
- Steam Input controllers
- Getting player information, and rich presence
- DRM

To use Steamworks in GDevelop, you will need to:

1. Register your game on Steamworks, and obtain an **App ID** for your game
2. Open the **Game properties** in the **Project Manager**
3. Scroll down to the **Steamworks section** and enter your **App ID** in the corresponding text-field
4. Use actions, conditions and expressions in the "**Steamworks**" section

!!! note

    Steamworks features only work in desktop games (Windows, macOS and Linux), and Steam must be running on the computer. This is also true when testing your game in a preview.

## Check that Steam is available

If Steam is not running, or if the game is played on another platform, Steamworks actions do nothing and expressions return empty or placeholder values. Use the **Is Steamworks Loaded** condition to verify that Steam features can be used: for example, show an "Invite friends" button only when the condition is true, or invert it to fall back to a local save.

## Achievements

First, create your achievements on the Steamworks website and publish the changes there. Then, use the **Claim achievement** action with the *API Name* of the achievement (not its display name) when the player fulfills the requirements:

```
Condition: The variable BossesDefeated is ≥ 10
           Player has previously claimed the Steam achievement "DEFEAT_10_BOSSES" (inverted)
Action:    Claim Steam achievement "DEFEAT_10_BOSSES"
```

The **Unclaim achievement** action is useful to reset an achievement while you're testing your game.

## Save the player's progress on Steam Cloud

Steam Cloud lets players find their progress again on another computer. It must first be set up for your game on the Steamworks website. In your events, check with **Is Steam Cloud enabled?** that it can be used, as players can also disable it for their account.

Files on Steam Cloud contain text, so a good approach is to store everything to save in a single structure variable:

- To save, use the **Write a file** action with `ToJSON(SaveData)` as the contents, where `SaveData` is your variable.
- To load, check that the file exists with the **File exists** condition, then use the action to convert JSON to a variable with `Steamworks::ReadCloudFile("save.json")`.

## Let players meet in lobbies

Lobbies let players find each other before starting a game together. A typical flow is:

1. A player uses **Create a lobby**, choosing who can see it. They can then invite friends with **Open invite dialogue**.
2. Other players use **Get a list of lobbies**, then **Join a lobby (by ID)** with one of the IDs stored in the array.
3. The lobby owner can share information, like the name of the chosen map, using **Set a lobby attribute**. Other players read it with `Steamworks::CurrentLobbyAttribute("map")`.

Creating, listing and joining lobbies takes some time: these are [asynchronous actions](/gdevelop5/events/async/), and the actions and sub-events after them wait for the result. Always check the result variable: it contains the text `"failure"` if something went wrong.

!!! warning

    A lobby only gathers players: it does not synchronize objects or exchange gameplay data. For this, you can share a [P2P](/gdevelop5/all-features/p2p/) ID as a lobby attribute so that players can connect to each other. If you don't need Steam lobbies, the [multiplayer feature](/gdevelop5/all-features/multiplayer/) handles both lobbies and synchronization.

## Share creations on the Workshop

If your game has a level editor or supports mods, players can publish their creations on the Steam Workshop:

1. Use **Create a Workshop item** to get an ID for the new item. The item is still empty at this point.
2. Write the content on the computer using the [File system](/gdevelop5/all-features/filesystem/) actions.
3. Use **Update a Workshop item** with this ID to set the title and description, and upload the content. Fields left empty are not modified, so the same action can be used later to release a new version.

For players who subscribed to an item, verify that it's installed with **Check workshop item state**, then find its files with the `Steamworks::WorkshopItemLocation` expression.

## Adapt the game to the player

- `Steamworks::GameLanguage()` gives the language chosen for the game on Steam, as an English name like `"french"`. Use it to select the right translation when the game starts.
- The **Is on Steam Deck** condition lets you use bigger texts or show gamepad controls on the small screen.
- The **Player installed DLC** condition lets you unlock additional content bought by the player.
- `Steamworks::SteamID()` identifies a player uniquely. Always store it as text: it is too big to be stored as a number without being altered.

## Enabling Steam DRM

!!! warning "Mobile and HTML5 builds"

    Steam DRM **only protects PC builds**, since Steam is a PC-only platform and does not provide DRM for mobile and HTML5. If you publish builds targeting these other platforms, ensure you protect them with **other DRM solutions** to not render Steam DRM useless.

If you want to prevent someone who has not bought your game on Steam from running your PC build, all you need to do is:

1. Open the **Game properties** in the **Project Manager**
2. Scroll down to the **Steamworks section**
3. Check the "**Require Steam**" checkbox

This will make the game close itself and launch Steam if it was not started through Steam. Steam will automatically launch the game if it is installed and indeed owned by the user. This has no effect in previews, so you can continue testing your game from GDevelop.

If you prefer not to block the game, leave the checkbox unchecked and use the **Player bought the game** condition, for example to display a message inviting the player to buy the game.

[Click here](https://partner.steamgames.com/doc/features/drm) to learn more about Steam DRM.

## Publishing

Once your game is in a playable state and has integrated Steamworks features, you can publish your game on Steam [using this guide](/gdevelop5/publishing/publish-to-steam/).
