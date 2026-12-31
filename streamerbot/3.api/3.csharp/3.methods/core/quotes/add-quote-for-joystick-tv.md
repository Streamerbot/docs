---
name: AddQuoteForJoystickTv
title: AddQuoteForJoystickTv
description: Add a quote for a Joystick.tv user. Returns the ID of the quote, or `-1` if the user is not known
version: 1.1.0
parameters:
  - name: userId
    import: core/users/id
  - name: quote
    description: The text of the quote
---
