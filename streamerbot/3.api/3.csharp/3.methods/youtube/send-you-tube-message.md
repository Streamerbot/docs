---
name: SendYouTubeMessage
title: SendYouTubeMessage
description: Send a message to your YouTube chat
parameters:
  - name: message
    description: The message to send
  - name: useBot
    description: Set to `true` to send the message from your bot account
    default: true
  - name: fallback
    description: Set to `true` to use your broadcaster account when the bot account is not available
    default: true
  - name: broadcastId
    description: The ID of the broadcast. Leave empty to send the message to every monitored broadcast
    default: null
example: |
  using System;

  public class CPHInline
  {
      public bool Execute()
      {
          CPH.SendYouTubeMessage("Hello from Streamer.bot!");
          return true;
      }
  }
---
