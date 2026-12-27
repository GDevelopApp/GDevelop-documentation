# Game Analytics

Player analytics are essential during video game development. They provide data on how long players stay engaged with the game and how quickly they lose interest. By understanding these patterns, developers can tailor game features to better suit player preferences, enhancing enjoyment and engagement. Alongside player feedback, this information guides improvements, helping ensure the game's success by making it more appealing and enjoyable for its audience.

![Manage-Games-Dashoard](Manage-Games-Dashboard.png)

## Accessing game metric

Find the game you'd like to access on GDevelop home and click "Manage". Under the thumbnail image you'll see the "Analytics" card displaying the numer of sessions in your game. Click "See all" to access the full report.

![Game-Dashboard](Game-Dashboard.png)

## Interpreting game analytics

Choose the period to look at, from the last 7 days to the last 12 months. The report gives advice on what to improve first, and compares some metrics with an average game and with the best games made with GDevelop.

* **Players** and **New players:** How many people launched the game, and how many of them did it for the first time.
* **Left in the first minute:** Share of players who left before 60 seconds. If it's high, work on the beginning of the game: make it load faster, and let players have fun right away.
* **Came back the next day** and **Player retention:** Share of new players who played again in the days after their first day. If it's low, give players reasons to return, like new levels, progression or leaderboards.
* **How long players stay** and **Average play time:** Show if players quit quickly or keep playing for a while.
* **Average web loading time:** How long players wait before playing on the web, and how many leave before the end of the loading. [Reduce the size of your images](/gdevelop5/tutorials/how-to-debug-poor-performance) and sounds if it's too long.
* **Ad earnings:** What the ads displayed on gd.games earned, if they are enabled for the game.
* **Devices**, **Where players play**, **Countries** and **Versions:** Useful to decide which controls, platforms and languages to support first.

Some of these metrics are only shown once the game has enough players for them to be meaningful.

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
