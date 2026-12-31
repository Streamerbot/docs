---
name: SendYouTubeMessageToLatestMonitored
title: SendYouTubeMessageToLatestMonitored
description: Sends a chat message to the most recently monitored YouTube broadcast
version: 0.2.4
parameters:
  - name: message
    description: The message to send
  - name: useBot
    description: Set to `true` to send the message from your bot account
    default: true
  - name: fallback
    description: Set to `true` to use your broadcaster account when the bot account is not available
    default: true
---
