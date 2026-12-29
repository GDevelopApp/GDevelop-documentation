# Game Analytics

Player analytics are essential during video game development. They provide data on how long players stay engaged with the game and how quickly they lose interest. By understanding these patterns, developers can tailor game features to better suit player preferences, enhancing enjoyment and engagement. Alongside player feedback, this information guides improvements, helping ensure the game's success by making it more appealing and enjoyable for its audience.

![Manage-Games-Dashoard](Manage-Games-Dashboard.png)

## Accessing game metric

Find the game you'd like to access on GDevelop home and click "Manage". Under the thumbnail image you'll see the "Analytics" card displaying the numer of sessions in your game. Click "See all" to access the full report.

![Game-Dashboard](Game-Dashboard.png)

## Interpreting game analytics

Choose a period at the top of the page, from the last 7 days to the last 12 months. The main metrics are compared with the previous period, and some also show the values of an average game and of the best games, so you know what to improve first. Advice adapted to your game is also displayed.

* **Players and new players:** how many people play your game, and how many discover it. A player is counted each day they play.
* **Came back the next day** and **player retention:** share of the new players who played again in the days after their first day. If it's low, give players a reason to return: saved progress, a leaderboard, new levels...
* **Left in the first minute:** share of the players who left before 60 seconds, including loading screens (this is also called the "bounce rate"). Lower is better. If it's high, make the game load faster and let players start playing immediately.
* **How long players stay** and **average play time:** share of the players still playing after each duration, and time spent by a player in a day. A sudden drop can show that a part of the game is too hard or not interesting enough.
* **Average web loading time:** how long players wait before the game starts in a browser, and how many left before the end of the loading. If it's not measured yet, export your game again.
* **Ad earnings:** what your game earned with the ads shown on [gd.games](/gdevelop5/publishing/web/).
* **Devices, where players play, countries and versions:** who your players are. For example, if most of them have a touch screen, make sure that your game is comfortable to play on a phone. Compare the versions to check if an update made players stay longer.

Some metrics are only displayed when the game had enough players for them to be meaningful.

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
