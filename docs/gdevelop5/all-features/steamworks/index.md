---
title: Steamworks
---

# Steamworks (Steam integration)

GDevelop has native support for Steamworks, a suite of tools provided by Steam to help integrate your game with their platform and provide common game development features, including:

- Achievements
- Matchmaking (lobbies)
- Steam Cloud saves
- Workshop (User Generated Content)
- Steam Input controllers
- Player information and rich presence
- DRM

To use Steamworks in GDevelop, you will need to:

1. Register your game on Steamworks, and obtain an **App ID** for your game
2. Open the **Game properties** in the **Project Manager**
3. Scroll down to the **Steamworks section** and enter your **App ID** in the corresponding text-field
4. Use actions, conditions and expressions in the "**Steamworks**" section

## Testing your integration

Steamworks features only work in the **desktop** version of your game. To try them in a preview, use the GDevelop desktop app, with Steam running and logged in to an account that has access to your App ID.

If you also publish your game outside of Steam (for example on the web), use the **Is Steamworks Loaded** condition to hide or replace what relies on Steam, such as an "Invite friends" button.

## Achievements

Achievements must first be created, and published, on the [Steamworks partner website](https://partner.steamgames.com/doc/features/achievements). Then, use the **Claim achievement** action with the "API Name" you gave to the achievement there (not its display name). Steam takes care of showing the notification to the player.

While testing, use the **Unclaim achievement** action to remove an achievement from your account and be able to claim it again.

## Saving progress on Steam Cloud

Steam Cloud lets players find their progress on any computer they play on. After enabling it for your game [on the Steamworks partner website](https://partner.steamgames.com/doc/features/cloud), you can write and read text files from your events. For example, to save a structure variable called `Progress`:

1. Check that Steam Cloud is enabled with the **Is Steam Cloud enabled?** condition. Players can turn it off, so keep a local save, using [Storage](/gdevelop5/all-features/storage/) for example, as a fallback.
2. Use the **Write a file** action, with `ToJSON(Progress)` as the file contents.
3. When the game starts, check that the file exists, then use the **Convert JSON to a variable** action with the `Steamworks::ReadCloudFile("progress.json")` expression to restore the variable.

## Lobbies

Lobbies let players gather before playing together. One player creates a lobby, and the others join it from a list of lobbies or by using its ID. Players can also invite their Steam friends with the **Open invite dialogue** action.

Creating, listing and joining lobbies takes some time, as Steam must be contacted. The result is stored in the variable you choose: check that it does not contain the text `"failure"` before continuing.

!!! note

    Lobbies only gather players: they **do not synchronize the game** between them. You can store information about the match in *lobby attributes*, such as the chosen level or game mode, which the other players can read.

    Anyone who can see the lobby can read its attributes, so don't store anything private in them. In particular, sharing a [P2P](/gdevelop5/all-features/p2p/) ID in a public lobby can expose the player's IP address to strangers.

## Steam Input controllers

With [Steam Input](https://partner.steamgames.com/doc/features/steam_controller), your events check for *actions* that you configure for your game on Steam (like "jump" or "move") rather than for specific buttons. Players can then remap them for any controller from Steam.

!!! warning

    Controllers are numbered from **0** in Steamworks actions, conditions and expressions, unlike the [Gamepad](/gdevelop5/all-features/gamepad/) ones, which start at 1.

## Enabling Steam DRM

!!! warning "Mobile and HTML5 builds"

    Steam DRM **only protects PC builds**, since Steam is not available for mobile and HTML5 games. If you publish builds targeting these other platforms, ensure you protect them with **other DRM solutions** to not render Steam DRM useless.

If you want to prevent someone who has not bought your game on Steam from running your PC build, all you need to do is:

1. Open the **Game properties** in the **Project Manager**
2. Scroll down to the **Steamworks section**
3. Check the "**Require Steam**" checkbox

This will make the game close itself and launch Steam if it was not started through Steam. Steam will automatically launch the game if it is installed and indeed owned by the user. Previews are not affected by this option.

If you would rather let the game start, for example to show a message inviting the player to buy it, leave the option unchecked and use the **Player bought the game** condition instead.

[Click here](https://partner.steamgames.com/doc/features/drm) to learn more about Steam DRM.

## Publishing

Once your game is in a playable state and has integrated Steamworks features, you can publish your game on Steam [using this guide](/gdevelop5/publishing/publish-to-steam/).

## Reference

All actions, conditions and expressions are listed in [the Steamworks reference page](/gdevelop5/all-features/steamworks/reference/).
