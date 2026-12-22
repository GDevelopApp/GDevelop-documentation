# Game Analytics

Player analytics are essential during video game development. They provide data on how long players stay engaged with the game and how quickly they lose interest. By understanding these patterns, developers can tailor game features to better suit player preferences, enhancing enjoyment and engagement. Alongside player feedback, this information guides improvements, helping ensure the game's success by making it more appealing and enjoyable for its audience.

![Manage-Games-Dashoard](Manage-Games-Dashboard.png)

## Accessing game metric

Find the game you'd like to access on GDevelop home and click "Manage". Under the thumbnail image you'll see the "Analytics" card displaying the numer of sessions in your game. Click "See all" to access the full report.

![Game-Dashboard](Game-Dashboard.png)

## Interpreting game analytics

Choose the period to look at, from the last 7 days to the last 12 months. At the top of the page, an advice tells you what to improve first according to the results of your game.

The Game Analytics section then helps you answer these questions:

* **Is my game getting more players?** The **Players** chart shows new and returning players. New builds and [Marketing Boosts](/gdevelop5/interface/games-dashboard/marketing) are marked on it, so you can see their effect. If ads are enabled for your game on gd.games, you can also see the **Ad earnings**.
* **Do players like the beginning of my game?** **Left in the first minute** is the share of players who left before 60 seconds. If it's high, try to make the first moments of the game clearer or more exciting.
* **Do players stay?** **How long players stay** shows the share of players still playing after each duration, and **Average play time** is the time a player spends in the game in a day. A sudden drop can reveal a level that is too hard or a lack of content.
* **Do players come back?** **Player retention** is the share of new players who played again in the days following their first day. Daily rewards, new levels or leaderboards can give players a reason to come back.
* **Is my game too long to load?** **Average web loading time** also shows how many players left before the end of the loading. If it's long, reduce the size of your images, sounds and 3D models. It's only measured when the game is played on the web.
* **Who plays my game, and where?** Players are shown by device, by website or app, by country and by version of the game. For example, if many players use a touch screen, make sure that your game is easy to play on a phone.

!!! tip

    Some of these metrics are only displayed once your game has enough players for them to be meaningful.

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
