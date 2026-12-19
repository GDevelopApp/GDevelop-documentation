---
title: Device vibration
---
# Device vibration

These actions give you access to the vibration functionality on mobile devices.

Vibration is supported on these devices:

HTML web games:

- Android: Yes
- Apple iOS: **No**

Native mobile apps:

- Android: Yes
- Apple iOS: Yes

!!! note

    The **[gamepad](/gdevelop5/all-features/gamepad)** extension can be used to control vibration on game controllers.

### Actions

#### Vibrate

This action vibrates the device once by the given value in milliseconds. (numerical value).

#### Vibrate by pattern

This action vibrates the device in a pattern. Every first value represents the time of vibration, every second the time of silence. Each value must be given in milliseconds as a comma-separated list of whole numbers. *Don't forget the quotation marks!*

!!! warning

    The pattern must only contain digits and commas: no spaces, decimals or other characters. If the text doesn't follow this format (for example `"1000, 500"`), the action is ignored and the device won't vibrate.

!!! note

        **Example:** "1000,500,1000"

    One second of vibration, followed by half a second of silence and then one more second of vibration.

#### Stop vibration

This action immediately stops any ongoing vibration, including the remaining steps of a pattern.

!!! tip

    Starting a new vibration (with either action) also replaces the one currently running, so you don't need to stop it first.

!!! note

    Browsers only allow vibration after the player has interacted with the page (a tap or a click). In a web game, a vibration triggered before any interaction (for example at the very start of the first scene) may be ignored.

![](/gdevelop5/all-features/devicevibrationevents.png)

## Reference

All actions, conditions and expressions are listed in [the device vibration reference page](/gdevelop5/all-features/device-vibration/reference/).
