---
title: First Words
description: Trigger for a YouTube chatter's first message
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
  - name: messageId
    type: string
    description: The id of the message
  - name: message
    type: string
    description: The message sent to the chat
  - name: publishedAt
    type: DateTime
    description: The time the message was published at
    value: 8/4/2023 10:56:06 AM
  - name: rawInput
    type: string
    description: The raw message sent to the chat
  - name: rawInputEscaped
    type: string
    description: The raw message sent to the chat escaped
  - name: "input#"
    type: string
    description: "Each word from `rawInput`. `input0`, `input1`, and so on..."
  - name: firstMessage
    type: bool
    description: Is this the first message **ever** from the user, as seen by Streamer.bot?
    value: False
  - name: firstMessageTimestamp
    type: DateTime
    description: When the user sent their first message
    value: 12/1/2026 8:00:00 PM
  - name: emoteCount
    type: number
    description: Number of emotes in the message
    value: 0
  - name: parts
    type: string
    description: The parts of the message, such as text and emotes, as JSON
  - name: emotes
    type: string
    description: The emotes in the message, as JSON
  - name: rawInputUrlEncoded
    type: string
    description: The message URL encoded
  - name: inputEscaped#
    type: string
    description: The indexed word escaped
  - name: inputUrlEncoded#
    type: string
    description: The indexed word URL encoded
  - name: returningChatter
    type: boolean
    description: Has the user chatted before?
    value: True
commonVariables:
  - YouTubeUser
  - YouTubeBroadcast
  - YouTubeBroadcaster
---
