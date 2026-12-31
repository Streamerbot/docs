---
title: Remove Banned Word
description: Remove a word from the banned words of your Joystick.tv chat
version: 1.1.0
parameters:
  - name: Word
    type: Text
    required: true
    description: The word. Supports `%variables%`
variables:
  - name: removeBannedWordResult
    type: bool
    description: Whether Joystick.tv accepted the request
    value: True
csharpMethods:
  - JoystickTvRemoveBannedWord
---
