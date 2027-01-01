# Game Analytics

Player analytics are essential during video game development. They provide data on how long players stay engaged with the game and how quickly they lose interest. By understanding these patterns, developers can tailor game features to better suit player preferences, enhancing enjoyment and engagement. Alongside player feedback, this information guides improvements, helping ensure the game's success by making it more appealing and enjoyable for its audience.

![Manage-Games-Dashoard](Manage-Games-Dashboard.png)

## Accessing game metric

Find the game you'd like to access on GDevelop home and click "Manage". Under the thumbnail image you'll see the "Analytics" card displaying the numer of sessions in your game. Click "See all" to access the full report.

![Game-Dashboard](Game-Dashboard.png)

## Interpreting game analytics

The Game Analytics section shows how your game is doing over the chosen period, compared with the previous one. The most useful indicators are:

* **Players** and **new players:** How many people play your game, and how many discover it. A player is counted each day they play.
* **Came back the next day** and **player retention:** The share of new players who play again in the days after their first one. This is a good sign that your game is worth coming back to.
* **Left in the first minute:** The share of players who leave before 60 seconds. If it's high, look at the loading time and the very beginning of your game.
* **Average play time** and **how long players stay:** The time spent in your game, and the share of players still playing after a few minutes.
* **Average web loading time:** Many players leave before the game starts if it's too long to load. Reduce the size of your images, sounds and 3D models to improve it.
* **Devices**, **countries**, **where players play** and **versions:** Useful to know if you should improve touch controls, translate your game, or if an update helped.

Some indicators compare your game with average games and with the best ones, and are only shown once there are enough players for them to be meaningful.

## Find where players stop playing

The **Where players stop playing** section shows the scenes and levels reached by your players, and how many play sessions end at each one. The place losing the most players is highlighted: it's often the best thing to improve next. For example, a level where many players stop may be too hard, and a menu where they stop may be confusing.

There is nothing to add to your game: scenes, and external layouts with a number in their name (like "Level 1" and "Level 2"), are followed automatically. Games exported before this feature was added must be exported again.

The number of steps, the history and the versions of the game which can be compared depend on your subscription.

You can also show what players do next, or only look at some play sessions: new players, players on a touch screen, those who completed a level...

### Follow the steps of your game

If your game has only a few scenes, for example because all the levels are in the same one, use the **Player analytics** actions in your events to tell what the player is doing:

* **Mark a step of the game as reached** when the player starts a level, a race, a boss fight or opens a menu. Use it again when they retry.
* **Mark a step of the game as completed** when they win or finish it. Players leaving after this are not considered as stuck at this step.
* **Mark a step of the game as failed** when they lose.

Steps can be reached in any order. For example, when a race starts, mark the step `"Desert"` with the group `"Track"` as reached. The analytics then show this track, and all the tracks together.

### Record what players do

Use **Record something that happened** to know what players choose or use: the car they drive, a power-up, the difficulty... You can then compare the players who did it with the others. Use **Record a number** for a score, a number of coins or a lap time.

!!! warning

    Never put the name, the email or anything else identifying a player in the names of steps or events.

!!! tip

    Make sure that these actions are run once when something happens (for example with the **Trigger once** condition), and not at every frame. Nothing is sent in previews: publish your game to see the results.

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
