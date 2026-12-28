# Game Analytics

Player analytics are essential during video game development. They provide data on how long players stay engaged with the game and how quickly they lose interest. By understanding these patterns, developers can tailor game features to better suit player preferences, enhancing enjoyment and engagement. Alongside player feedback, this information guides improvements, helping ensure the game's success by making it more appealing and enjoyable for its audience.

![Manage-Games-Dashoard](Manage-Games-Dashboard.png)

## Accessing game metric

Find the game you'd like to access on GDevelop home and click "Manage". Under the thumbnail image you'll see the "Analytics" card displaying the numer of sessions in your game. Click "See all" to access the full report.

![Game-Dashboard](Game-Dashboard.png)

## Interpreting game analytics

The Game Analytics section helps you answer these questions:

* **How many people play?** See the number of **players** and of **new players**, compared to the previous period. If ads are enabled on gd.games, the **ad earnings** are also displayed.
* **Do they like the beginning?** **Left in the first minute** is the share of players who left before 60 seconds, so lower is better. If it's high, look at the **average web loading time** first, then make the start of the game quicker to understand.
* **How long do they stay?** Look at the **average play time**, and at the share of players still playing after each duration. A sudden drop can reveal a level that is too hard or a lack of content.
* **Do they come back?** **Player retention** is the share of new players who played again in the days after their first one. It's only shown when the game has enough new players.
* **Who are they?** See the **devices**, the **countries**, and the apps and websites **where players play**. For example, if most players are on phones, make sure that your touch controls are comfortable.
* **Did the last update help?** Compare the **versions** of your game.

!!! note

    These data are collected anonymously when a game is launched. It's important to respect the privacy of the players, and no personal information is ever collected or stored. This means that while aggregated data can be useful to understand your audience, you can't know about a particular player, because the information is not stored and players are not tracked individually.

If you don't have a GDevelop subscription, you'll only get access to the number of sessions - which should still give you an overview of your game success.
As GDevelop is providing the analytics, the infrastructure cost and the bandwidth to collect the session metrics, we ask you to support GDevelop by getting a subscription.
This will help the development of the game engine for the future and help to strengthen the community!

## About collecting metrics

While GDevelop strive to collect only usage metrics that are anonymized, and limits these to the purpose of analyzing the performance of your game, you may collect other metrics by your own means. In any cases, it's important that you have a clear privacy policy (which will be asked by most app stores anyway) explaining how you use these data and respect the privacy of your users.

!!! tip

    * If you **want to display an explanation** before enabling metrics collection, use the action to disable the metrics collection at the beginning of your game, then use the action to enable them again once the player consent to the metrics collection.
    * If you **don't want to collect any metrics at all**, use the action to disable the metrics collection at the beginning of your game. By doing this, no data will be sent at all. Of course, this means that you won't be able to follow the number of sessions played on your game.
