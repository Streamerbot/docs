---
title: Reply to Message
description: Send a reply to a specific Kick chat message
parameters:
  - name: Reply Id
    type: Text
    default: '%messageId%'
    required: true
    description: |
      Enter the unique ID of the message to reply to

      ::tip
      All triggers that contain the `Kick Chat` variables, will populate the `%messageId%`{lang=cs} variable
      ::
  - name: Message
    type: Text
    required: true
    description: |
      Enter the message contents
  - name: Send using bot account
    type: Toggle
    default: true
    description: Send the reply from your Kick bot account. When disabled, your broadcaster account is used
  - name: Fallback to Broadcaster
    type: Toggle
    default: true
    description: |
      Use your broadcaster account when the bot account is not available

      When disabled, nothing is sent if the bot account is not available. Only used when `Send using bot account` is enabled
variables: []
csharpMethods:
  - KickReplyToMessage
---
