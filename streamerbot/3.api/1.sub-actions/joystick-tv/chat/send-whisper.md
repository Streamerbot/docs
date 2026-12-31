---
title: Send Whisper
description: Send a whisper to a Joystick.tv user
version: 1.1.0
parameters:
  - name: User Login
    type: Text
    required: true
    description: Login name of the user. Supports `%variables%`
  - name: Message
    type: Text
    required: true
    description: The message to send. Supports `%variables%`
variables:
  - name: whisperResult
    type: bool
    description: Whether Joystick.tv accepted the request
    value: True
csharpMethods:
  - JoystickTvSendWhisper
---
