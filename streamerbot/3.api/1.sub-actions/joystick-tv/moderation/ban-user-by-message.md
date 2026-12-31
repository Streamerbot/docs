---
title: Ban User (by Message)
description: Ban the author of a Joystick.tv chat message
version: 1.1.0
parameters:
  - name: Message Id
    type: Text
    required: true
    default: '%messageId%'
    description: Identifier of the chat message. Supports `%variables%`
variables:
  - name: banResult
    type: bool
    description: Whether Joystick.tv accepted the request
    value: True
csharpMethods:
  - JoystickTvBanMessageAuthor
---

::note
Joystick.tv bans a user by one of their messages, so a `Message Id` is needed instead of a user name
::
