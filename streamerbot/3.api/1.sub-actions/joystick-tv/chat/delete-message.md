---
title: Delete Message
description: Delete a message from your Joystick.tv chat
version: 1.1.0
parameters:
  - name: Message Id
    type: Text
    required: true
    default: '%messageId%'
    description: Identifier of the chat message. Supports `%variables%`
variables:
  - name: deleteResult
    type: bool
    description: Whether Joystick.tv accepted the request
    value: True
csharpMethods:
  - JoystickTvDeleteChatMessage
---
