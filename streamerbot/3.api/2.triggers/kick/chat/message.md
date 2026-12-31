---
title: Chat Message
description: Trigger for a Kick Chat Message
variables:
  - name: isInternal
    type: boolean
    description: |
      If message was sent via Streamer.bot sub-action or C#

      Messages from Streamer.bot Chat are not considered as internal since `0.2.5`
    value: True / False
  - name: firstMessage
    type: bool
    description: Is this the first message **ever** from the user, as seen by Streamer.bot?
    value: False
  - name: firstMessageTimestamp
    type: DateTime
    description: When the user sent their first message
    value: 12/1/2026 8:00:00 PM
commonVariables:
  - KickBroadcaster
  - KickUser
  - KickChat
---
