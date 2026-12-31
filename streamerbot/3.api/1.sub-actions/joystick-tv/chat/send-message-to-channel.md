---
title: Send Message to Channel
description: Send a message to your Joystick.tv chat
version: 1.1.0
parameters:
  - name: Message
    type: Text
    required: true
    description: |
      The message to send. Supports `%variables%`

      Each line is sent as a separate message
csharpMethods:
  - SendJoystickTvMessage
---
