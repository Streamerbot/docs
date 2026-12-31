---
title: Upcoming Ad
description: Trigger for an upcoming Twitch Ad Run
version: 0.2.3
parameters:
  - name: Minutes
    type: Toggle
    description: |
      Choose at how many minutes before the ad the trigger runs, from `1` to `5`. All are on by default
variables:
  - name: minutes
    type: number
    description: The number of minutes until the ad run will start
    value: 5
  - name: nextAdAt
    type: DateTime
    description: The exact UTC date and time that the next ad run will start
    value: '2024-03-03 01:10:20'
  - name: snoozesLeft
    type: number
    description: The maximum number of snoozes left
    value: 3
  - name: adLength
    type: number
    description: The length of the upcoming ad run, in seconds
    value: 150
commonVariables:
  - TwitchBroadcaster
---

::tip
By default, this trigger runs at 1 minute intervals starting at 5 minutes until the upcoming ad
::
