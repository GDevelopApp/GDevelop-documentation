---
title: Steamworks
---

# Steamworks (Steam integration)

GDevelop has native support for Steamworks, a suit of tools provided by steam to help integrate your game with their platform and provide common game development features, including

- Achievements
- Networking
- Matchmaking
- UGC (User Generated Content) Workshop
- Getting player information
- Anti-cheat/DRM

To use Steamworks in GDevelop, you will need to:

1. Register your game on Steamworks, and obtain an **App ID** for your game
2. Open the **Game properties** in the **Project Manager**
3. Scroll down to the **Steamworks section** and enter your **App ID** in the corresponding text-field
4. Use actions, conditions and expressions in the "**Steamworks**" section

!!! warning

    Steamworks features only work in a game **exported for Windows, macOS or Linux and launched through Steam**. They do nothing in previews, in the web export, or on mobile. Before relying on any Steamworks feature, use the **"Steamworks is properly loaded"** condition: if Steam is not installed or the game is not running on PC, it won't trigger, letting you gracefully disable the related functionality.

## Available features

The Steamworks section groups actions, conditions and expressions by the Steam feature they relate to. The most commonly used are:

- **Achievements**: unlock (*Claim achievement*) or lock (*Unclaim achievement*) an achievement, and check if the player already owns one. Achievements must first be created on the Steamworks partner website — the action references them by the same **Achievement ID**. Claiming an achievement triggers Steam's notification pop-up automatically.
- **Player information**: read the player's Steam ID, name, country code and Steam level, or check if they bought the game.
- **Rich presence**: set attributes so friends can see what the player is currently doing in the game.
- **Steam Cloud**: write, read, delete and check for save files stored on the player's Steam Cloud, so progress follows them across devices.
- **Matchmaking (lobbies)**: create and join lobbies, list available ones, set lobby attributes and joinability, and read the players connected to a lobby — useful as a base for multiplayer sessions.
- **Workshop**: create, update, subscribe to and download User Generated Content items, to let players share and install mods or levels.
- **Steam Apps**: check whether the player owns or installed a given application or DLC.
- **Steam Input**: read action sets and analog/digital inputs from Steam-configured controllers.
- **Utilities**: detect whether the game is running on a **Steam Deck**, get the current time from Steam's servers, or read the game's App ID.

## Enabling Steam DRM

!!! warning "Mobile and HTML5 builds"

    Steam DRM **only protects PC builds**, since Steam is a PC-only platform and do not write code for Mobile and HTML5. If you publish builds tagetting these other platforms, ensure you protect them with **other DRM solutions** to not render Steam DRM useless.

If you want to prevent someone who has not bought your game on Steam from running your PC build, all you need to do is:

1. Open the **Game properties** in the **Project Manager**
2. Scroll down to the **Steamworks section**
3. Check the "**Require Steam**" checkbox

This will make the game close itself and launch steam if it was not started through steam. Steam will automatically launch the game if it is installed and indeed owned by the user.

[Click here](https://partner.steamgames.com/doc/features/drm) to learn more about Steam DRM.

## Publishing

Once your game is in a playable state and has integrated Steamworks features, you can publish your game on steam [using this guide](/gdevelop5/publishing/publish-to-steam/).

## Reference

All actions, conditions and expressions are listed in [the Steamworks reference page](/gdevelop5/all-features/steamworks/reference/).
