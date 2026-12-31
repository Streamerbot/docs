---
name: SendKickMessage
title: SendKickMessage
description: Sends a chat message to the Kick chat
version: 1.0.0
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