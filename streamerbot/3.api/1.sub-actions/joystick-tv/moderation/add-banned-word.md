---
title: Add Banned Word
description: Add a word to the banned words of your Joystick.tv chat
version: 1.1.0
parameters:
  - name: Word
    type: Text
    required: true
    description: The word. Supports `%variables%`
variables:
  - name: addBannedWordResult
    type: bool
    description: Whether Joystick.tv accepted the request
    value: True
csharpMethods:
  - JoystickTvAddBannedWord
---
