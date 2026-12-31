---
title: Set Title and Description
description: Set the title and your description on your YouTube stream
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
  - name: Description
    type: Text
    required: true
    description: The new description for your stream, up to 5000 characters
variables:
  - name: success
    type: bool
    description: Were the title and description updated?
    value: True
csharpMethods: []
---
