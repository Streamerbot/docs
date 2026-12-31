---
title: Mute User (by Message)
description: Mute the author of a Joystick.tv chat message
version: 1.1.0
parameters:
  - name: Message Id
    type: Text
    required: true
    default: '%messageId%'
    description: Identifier of the chat message. Supports `%variables%`
variables:
  - name: muteResult
    type: bool
    description: Whether Joystick.tv accepted the request
    value: True
csharpMethods:
  - JoystickTvMuteMessageAuthor
---

::note
Joystick.tv mutes a user by one of their messages, so a `Message Id` is needed instead of a user name
::
