---
title: Send Message to Channel
description: Send a chat message to your YouTube channel
parameters:
  - name: Broadcast
    type: Select
    required: true
    default: All
    description: |
      Select which broadcasts to send the message to

      - `All`: every monitored broadcast
      - `Latest`: the latest monitored broadcast
      - `From Variable`: the broadcast in the `broadcast.id` variable
  - name: Message
    type: Text
    required: true
    description: |
      Enter the message to send. Supports `%variables%`

      Each line is sent as its own message, up to 200 characters. If any line is longer after its variables are filled in, nothing is sent
  - name: Send using bot account
    type: Toggle
    default: true
    description: Send the message from your YouTube bot account. When disabled, your broadcaster account is used
  - name: Fallback to Broadcaster
    type: Toggle
    default: true
    description: |
      Use your broadcaster account when the bot account is not available

      When disabled, nothing is sent if the bot account is not available. Only used when `Send using bot account` is enabled
csharpMethods:
  - SendYouTubeMessage
  - SendYouTubeMessageToLatestMonitored
---
