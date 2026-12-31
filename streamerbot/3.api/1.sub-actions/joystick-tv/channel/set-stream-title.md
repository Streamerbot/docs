---
title: Set Stream Title
description: Change the title of your Joystick.tv stream
version: 1.1.0
parameters:
  - name: Title
    type: Text
    required: true
    description: The new title. Supports `%variables%`
variables:
  - name: setTitleResult
    type: bool
    description: Whether Joystick.tv accepted the request
    value: True
csharpMethods:
  - JoystickTvSetTitle
---
