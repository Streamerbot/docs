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
  - name: returningChatter
    type: boolean
    description: Has the user chatted before?
    value: True
  - name: monthsSubscribed
    type: number
    description: The amount of months the user is subscribed. Only for subscribers
    value: 3
  - name: isReply
    type: boolean
    description: Is this message a reply?
    value: True
  - name: reply.messageId
    type: string
    description: The message ID of the message that was replied to
  - name: reply.msgBody
    type: string
    description: The text of the message that was replied to
    value: My chat message
  - name: reply.userId
    type: string
    description: The user ID of the user who was replied to
    value: 718933593
  - name: reply.userLogin
    type: string
    description: The login name of the user who was replied to
    value: kickuser123
  - name: reply.userName
    type: string
    description: The name of the user who was replied to
    value: kickuser123
  - name: reply.profilePicture
    type: string
    description: URL of the profile image of the user who was replied to
  - name: reply.platform
    type: string
    description: The platform of the user who was replied to
    value: kick
commonVariables:
  - KickBroadcaster
  - KickUser
  - KickChat
---
