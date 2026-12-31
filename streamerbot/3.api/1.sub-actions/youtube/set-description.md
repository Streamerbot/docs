---
title: Set Description
description: Update the description of your YouTube stream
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
  - name: Description
    type: Text
    required: true
    description: The new description for your stream, up to 5000 characters
variables:
  - name: descriptionSuccess
    type: boolean
    description: Was the description updated?
    value: True
  - name: success
    type: boolean
    description: Set to `False` when no broadcast was found
    value: False
csharpMethods:
  - YouTubeSetDescription
---
