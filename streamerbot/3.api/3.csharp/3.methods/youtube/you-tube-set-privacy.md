---
name: YouTubeSetPrivacy
title: YouTubeSetPrivacy
description: Updates the privacy setting of the specified YouTube broadcast
version: 0.2.4
parameters:
  - name: privacy
    value: '"public"'
    description: Enter either `public`, `private`, or `unlisted`
  - name: broadcastId
    value: '"U-4CGMhr2O0"'
    description: The ID of the broadcast. Leave empty to use the latest monitored broadcast
    default: null
---
