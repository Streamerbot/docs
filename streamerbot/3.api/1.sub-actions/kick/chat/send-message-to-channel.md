---
title: Send Message
description: Send a Kick chat message
parameters:
  - name: Message
    type: Text
    required: true
    description: |
      Enter the message contents
  - name: Send using bot account
    type: Toggle
    default: true
    description: Send the message from your Kick bot account. When disabled, your broadcaster account is used
  - name: Fallback to Broadcaster
    type: Toggle
    default: true
    description: |
      Use your broadcaster account when the bot account is not available

      When disabled, nothing is sent if the bot account is not available. Only used when `Send using bot account` is enabled
variables: []
csharpMethods:
  - SendKickMessage
---