---
title: Add Application to Channel
description: Add an application to a specific audio channel
version: 1.1.0
parameters:
  - name: Channel
    type: Select
    required: true
    description: Audio channel to add the application to
  - name: App ID
    type: Text
    required: true
    description: Identifier of the application, such as `%appId%` from the [Focused App Changed](/api/triggers/elgato/wave-link-3/system/focused-app-changed) trigger
---
