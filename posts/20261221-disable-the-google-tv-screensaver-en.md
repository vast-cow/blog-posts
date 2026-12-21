---
title: "Disable the Google TV screensaver"
description: "Since there is no disable option in the standard settings, we introduce the procedure of enabling developer options and turning on \"Stay awake.\" No restart or ADB commands are required, and caution is needed for burn-in on OLED TVs."
pubDatetime: 2026-12-21T23:35:00+09:00
---
Yes. **With Chromecast with Google TV (4K/HD), you can effectively disable the screensaver from Developer options.**

There is no item to disable it in the normal settings, but you can work around this with the following method.

[image](https://www.google.com/s2/favicons?domain=https://www.googlenestcommunity.com\&sz=32)

Google Nest Community+2



## **Steps to disable**

1. Open "Settings" in the top right of the home screen
2. Open "System" → "Device information"
3. Press "Android TV OS build" 7 times in a row
4. Developer options become enabled
5. Return to "System"
6. Open "Developer options"
7. **Turn on "Stay awake"**

With this, the screensaver (Ambient mode) will no longer start automatically even if left idle.

## **Notes**

- Restarting, factory resetting, or ADB commands are basically unnecessary.
- Automatic screen off may also be suppressed.
- If you use an OLED TV, be careful about burn-in.
- Setting item names may differ slightly depending on the OS version.

Also, for older Chromecast models that do not come with a remote, this method cannot be used, and the screensaver cannot be disabled.
