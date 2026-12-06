---
title: Details
---
# CrazyGames SDK Extension

This extension allows games to be hosted on the CrazyGames website and display modules in games such as ads, banners, and various functionalities offered by CrazyGames.

!!! note

    Please refer to the [CrazyGames SDK documentation](https://docs.crazygames.com/sdk/intro/) to learn how to set up compatible environments for games and to get tips about development and testing with their *QA Tool*.

## Try the CrazyGames SDK demo

A **demo project** highlights how to use the CrazyGames SDK in GDevelop.
It can be exported as an HTML5 game and uploaded as a new submission for QA on the [CrazyGames Developer Portal](https://developer.crazygames.com/games).

![CrazyGames SDK demo](CrazyGames_SDK_demo.png)

[Open the demo](https://gdevelop.io/game-example/free/crazygames-sdk-demo){ .md-button .md-button--primary }

## Display Video Ads

A video ad filling the entire game screen can be displayed using the **Display video ad** action. An ad can either be `"midgame"` or `"rewarded"`.

- **Midgame**: Show an advertisement when a user dies, a level has been completed, etc.

- **Rewarded**: An advertisement that can be requested by the user in exchange for a reward (an additional life, a retry when the user dies, a bonus starting item, extra starting health, etc.). Rewarded ads should be shown when users explicitly consent to watch an advertisement.

![](crazy-games-video-ad-action.png)

You can use the **Video ad just finished playing** condition to resume the game after the end of the ad.

![](crazy-games-video-ad-events.png)

### Adblock detection

CrazyGames games must be playable even if an ad blocker exists. To avoid blocking in your game, you can use the **Ad blocker is detected** condition, or use it to restrict certain parts of your game while warning your players that by deactivating their blocker they will be able to access the rest of the content.

## Banners
### Request a Banner

An ad banner can be placed with X and Y position and use a part of the game screen. The **Display a banner** action offers the sizes served by CrazyGames: `728x90`, `300x250`, `320x50`, `468x60` and `320x100`.

![](ad_example.png)

!!! warning

    The same banner can be displayed again only 20 seconds after its last display. If it is requested before that, an error is returned in the debugger and is also readable with the **Get last error** and **Last error code** expressions (the code is then `bannerCooldown`).

    The banner must also be fully inside the game window, otherwise it won't be displayed.

Banners are not available in every session: CrazyGames doesn't show them during Basic Launch, in Kids mode or when the game runs in the CrazyGames mobile app. Your game must work without them, and the **Last error code** expression explains why a banner wasn't shown.

### Request a responsive banner

The **Display a responsive banner** action takes an area of the screen (position, width and height) and lets CrazyGames show the banner size that fits best in it. Use it when the space available for the banner changes with the screen size.

### Clearing the Banners

There are two possible actions for clearing banners:

- Delete all the banners in game.
- Delete a banner by its name.

## Game

### Mute audio

Players can mute the audio of the games on CrazyGames, and every game must respect this setting. The extension does it for you: as soon as the SDK is loaded, it mutes all the sounds and musics of the game when CrazyGames asks for it, and unmutes them when the player changes the setting back. This setting takes priority over the audio settings of your game: changing the volume in your events doesn't bring the sound back.

Use the condition **Audio is muted by CrazyGames** to show this state in the audio settings of your game.

![](crazy-games-mute-audio-events.png)

!!! tip

    To test it, add `?muteAudio=true` to the address of your game when it runs locally.

### Chat setting

Use the expression **Is the user chat disabled** to know if the player prefers the chat disabled. If your game has a chat, disable it in this case.

### Gameplay start/stop

Some actions or events are triggered automatically and can be used to track when and how users are playing your games. You can get the stats directly on the CrazyGames game dashboard.

- The **Gameplay Start** action has to be called whenever the player starts playing or resumes playing after a break (menu/loading/achievement screen, game paused, etc.).

- The **Gameplay Stop** action has to be called on every game break (entering a menu, switching levels, pausing the game, etc.). Don't forget to call the Gameplay Start when the gameplay resumes.

### Happy Time

Celebrate special moments in the game with sparkling confetti. Celebrate the defeat of a boss, reaching a new high score, or something big.

![](HappyTime.png)

### Game progress

Use the **Report game progress** action to tell CrazyGames how much of the game the player has completed, as a percentage from 0 to 100.

### Offline mode

The condition **Playing offline** is true when the game runs from a copy downloaded in the CrazyGames app. Hide the features that need an internet connection in this case.

### Game context

The **Set a game context value** action attaches a value about the state of the game (the level, the game mode...) to the feedback reports that players send to CrazyGames. It helps understand in which situation a problem happened. The **Clear the game context** action removes all these values.

### Multiplayer Features

Games can be joined directly in multiplayer mode.

Use the expression **Is instantly joining a lobby** to determine if the player should be forwarded directly to a game lobby or multiplayer mode.

If the expression returns true, your game should immediately switch to multiplayer mode.

### Room data

Tell CrazyGames which multiplayer room the player is in with the **Update the room** action, and if friends can join it. CrazyGames then shows the invite options to the player. When the player leaves the room, use the **Leave the room** action.

![](crazy-games-room-data-events.png)

Friends who accept the invite get the room id in the invite parameter `roomId`:

- If the game was opened from the invite link, the condition **Game started from an invite** is true and the expression **Get invite parameters** gives the room id.
- If the friend was already playing, the condition **Invite just accepted** is true for one frame and the expression **Accepted invite parameter** gives the room id.

![](crazy-games-invite-accepted-event.png)

### Invite Link

Returns a URL to invite friends to join your game session. This URL can be added to the clipboard or displayed in the game to let the user select it.

### Invite Button

!!! warning

    CrazyGames replaces the invite button with [room data](#room-data), and the **Display invite button** and **Hide invite button** actions are deprecated. Use the **Update the room** action in new games.

Display on CrazyGames website a popup containing the invite link with a copy button. This is very useful in a multiplayer game to give a friend the possibility to join a session quickly.

![](invite_button_crazygames.png)
![](invite-popup.png)



## User
The user conditions and actions are only usable on CrazyGames' website. Be sure to check the availability of their information once the user is logged.

### Auth prompt

Use the action **Show CrazyGames login window** to ask the player to log in to the game before getting their information for the multiplayer.

### Check availability

The **Is user account available** is an expression that returns True when the player is playing on CrazyGames. It returns False on other websites that embed your CrazyGames game.

###  Retrieve user data

Use this action to fetch the user information/data from CrazyGames gaming platform.

!!! note

        When the SDK is loaded an automatic silent authentification is called, and when the action **Retrieve user data** is triggered there is also an automatic check for the authentification to ensure the player is logged, if not logged The Auth Prompt is called.

Once availability is confirmed and the user is logged in, the game can access the player's information:

- The Username
- The URL of the profile picture
- The system information (Country code, OS, browser, device)
- The user token (An encoded string of the user information, [read more](https://docs.crazygames.com/sdk/user/#get-user-token))

 See [the references](/gdevelop5/extensions/crazy-games-ad-api/#expressions) to see how to use the expressions to get these informations.

!!! note

    The user token returned by this extension is signed with the `IN_GAME_AUTH` key recommended by CrazyGames. If your server verifies the token, use the keys at [https://userportal.crazygames.com/.well-known/jwks.json](https://userportal.crazygames.com/.well-known/jwks.json), as explained in [Verify the token](https://docs.crazygames.com/sdk/user/#verify-the-token). Before version 3.2.0 of the extension, the token was signed with the legacy key.

### Account link prompt

**Show account link prompt** action is made for supporting advanced account use cases, you'll need to handle account linking between the CrazyGames account and the other providers. Check [User linking page](https://docs.crazygames.com/sdk/user-linking/user-linking-html5-v3/) to find out more about user account linking.

### Friends list

The **Load the friends list** action loads a page of the friends of the signed-in player into a variable. The variable is a structure with:

- `friends`: an array of friends, each with an `id`, a `username` and a `profilePictureUrl`.
- `page`, `size`, `hasMore` and `total`: use `hasMore` to know if another page must be loaded.

A page holds 50 friends at most.

## Leaderboard

Games invited to the CrazyGames leaderboards can submit the scores of their players with the **Submit a score** action. The action encrypts the score with the encryption key of the leaderboard, as CrazyGames requires: copy this key from the leaderboard settings of the [CrazyGames Developer Portal](https://developer.crazygames.com/games).

![](crazy-games-leaderboard-event.png)

!!! note

    CrazyGames always accepts the submission and checks the score on its servers: the range of scores and the cooldown between two submissions are set in the leaderboard settings. In the QA tool, a `submitScore` line appears in the log for each submission.

## Data

The data allows saving and retrieving user progress. For players logged in to CrazyGames, the data is synced on all the devices where they play the game.

For guest players, the data is stored in the browser. When a guest logs in, CrazyGames automatically transfers their guest progress to their account if they haven't played the game with that account before.

To save data, use the **Save session data** action.
A parameter name will be requested to store your data and retrieve it via the **Get user session data** expression, which returns `"null"` when nothing is saved with this name.

To delete data, use the **Remove session data** action for one name, or the **Clear all session data** action to delete all the saved data of the player. Clearing the data cannot be undone.

![](crazy-games-session-data-events.png)

!!! warning

    Select the **Progress Save** option when you submit your game on the CrazyGames Developer Portal, otherwise the data won't be saved. Rely only on these actions to save progress, for both guests and logged-in players, rather than on other storage such as the Storage actions.

!!! warning

    There is a 1MB data limit: data above it isn't backed up anymore. The save is made 1 second after the action is called, and can sometimes be delayed by up to 30 seconds. Be careful not to perform this action on all frames.


## In-game Purchase

CrazyGames has partnered with [Xsolla](https://xsolla.com/) to offer you the possibility to integrate in-game purchases. Purchases are only available to players signed in to CrazyGames: guest players must not be able to buy items. In-game purchases are invite-only, so you must [get in touch with CrazyGames](mailto:developer-relations@crazygames.com) first.

Once you are invited, you can then get access to the Xsolla project dashboard and get a token from Xsolla to manage transactions in your game thanks to the **Generate Xsolla token** action, which gets a fresh authentication token that is valid for 1 hour. We recommend that you retrieve the token each time before using it for a transaction.

To perform transactions you must [use the Xsolla SDK as explained here](https://docs.crazygames.com/sdk/in-game-purchases/#registering-orders).

Once an order is completed (its status is `done`), you can send it to the CrazyGames analytics with the **Track a Xsolla order** action, which takes the order given by Xsolla as JSON text.


## Debug and Testing

### Ad error

To check if an ad has encountered an error, you can directly use the condition **Video ad had an error** to bypass a moment in your game.

### Catch any errors

To help debug your game and view errors or other responses from the SDK, you can use the expression **Get last error** which returns a String.

If you want to check for a specific error, use the **Last error code** expression or condition. It returns the code of the error given by CrazyGames, for example `unfilled` (no ad available), `adCooldown` (a midgame ad was requested too soon after the previous one), `adblock`, `bannerCooldown` or `userNotAuthenticated`.


!!! tip
    
        Use this expression alongside the console log action to capture errors in the debugger or display them in a text object.

### Testing in the QA tool

To test ads and banners, your game needs to be uploaded to the QA Tool from the [CrazyGames Developer Portal](https://developer.crazygames.com/games). Doing so will help you verify each action and expression to ensure your game functions correctly and meets the validation requirements for their gaming platform.

# References
!!! tip

    Learn more about all the events from the extension on the [reference page](/gdevelop5/extensions/crazy-games-ad-api/).
