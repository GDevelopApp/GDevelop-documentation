# Game Analytics

Player analytics are essential during video game development. They provide data on how long players stay engaged with the game and how quickly they lose interest. By understanding these patterns, developers can tailor game features to better suit player preferences, enhancing enjoyment and engagement. Alongside player feedback, this information guides improvements, helping ensure the game's success by making it more appealing and enjoyable for its audience.

![Manage-Games-Dashoard](Manage-Games-Dashboard.png)

## Accessing game metric

Find the game you'd like to access on GDevelop home and click "Manage". Under the thumbnail image you'll see the "Analytics" card displaying the numer of sessions in your game. Click "See all" to access the full report.

![Game-Dashboard](Game-Dashboard.png)

## Interpreting game analytics

Choose the period to look at, from the last 7 days to the last 12 months. A tip is displayed first, to help you choose what to improve next. The Game Analytics section then provides the following metrics and indicators. Several of them are compared to an average game and to the best games made with GDevelop:

* **Players and new players:** How many people played your game, and how many discovered it. A player is counted each day they play.
* **Came back the next day** and **Player retention:** Share of new players who played again in the days after their first game. If it's low, give players a reason to come back: new levels, progression, daily rewards...
* **Left in the first minute:** Share of players who left before 60 seconds. If it's high, check that the game loads quickly and that players understand what to do right away.
* **How long players stay:** Share of players still playing after each duration. A sudden drop can show a level that is too difficult or a lack of content.
* **Average play time:** Time a player spends in the game in a day.
* **Average web loading time:** How long players wait before the game starts in a browser, and how many leave before the end. See [how to optimize the loading](/gdevelop5/all-features/resources-loading).
* **Ad earnings:** What you earned with the ads displayed on gd.games, if they are enabled for your game.
* **Devices, where players play, countries and versions:** Compare them to find a problem that only affects some players, like a new version or phones on which players leave sooner.

!!! note

    Some metrics are displayed only when there are enough players for them to be meaningful. If the loading time is missing, export and publish your game again to measure it.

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
