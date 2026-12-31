---
title: Set Title
description: Update the title of your YouTube stream
version: 0.2.4
parameters:
  - name: Broadcast
    type: Select
    required: true
    default: All
    description: |
      Select which broadcast to update

      - `All` - All monitored broadcasts
      - `Latest` - The latest monitored broadcast
      - `From Variable` - The broadcast with the ID in the `%broadcast.id%` variable
  - name: Title
    type: Text
    required: true
    description: The new title for your stream, up to 100 characters
variables:
  - name: titleSuccess
    type: boolean
    description: Was the title updated?
    value: True
  - name: success
    type: boolean
    description: Set to `False` when no broadcast was found
    value: False
csharpMethods:
  - YouTubeSetTitle
---
