---
title: First Words
description: Trigger for a Kick First Words
parameters:
  - name: User Name
    type: Text
    required: false
    description: |
      If you want to filter on a user name, you can enter a user name in this field

      - Leaving this blank will trigger on **any** user
  - name: Is UserId
    type: Toggle
    description: Turn this on if the text in the `User Name` field is a user id
variables:
  - name: firstMessage
    type: bool
    description: indicator whether the user's message was the first message **ever** in the channel
    value: True
  - name: firstMessageTimestamp
    type: DateTime
    description: When the user sent their first message
    value: 12/1/2026 8:00:00 PM
  - name: returningChatter
    type: boolean
    description: Has the user chatted before?
    value: True
  - name: monthsSubscribed
    type: number
    description: The amount of months the user is subscribed. Only for subscribers
    value: 3
  - name: isInternal
    type: boolean
    description: Was this message sent by Streamer.bot?
    value: False
commonVariables:
  - KickBroadcaster
  - KickUser
  - KickChat
---

## Details
This triggers when someone sends their first message of the stream.

The exact reset time is set in `Platforms -> Kick -> First Words` and is `12h` by default. That means that Streamer.bot must have been closed for 12 hours in order to reset the First Words trigger.

::tip
If you want to reset the First Words trigger, you can do so by going to `Platforms -> Kick -> First Words` and clicking the `Reset` button. This will reset the First Words trigger and allow it to be triggered again.
::
