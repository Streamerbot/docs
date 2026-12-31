---
name: YouTubeSetMetaData
title: YouTubeSetMetaData
description: Sets the YouTube meta data for the selected broadcast
version: 0.2.4
parameters:
  - name: title
    description: The new title. Leave empty to keep the current one
  - name: description
    description: The new description. Leave empty to keep the current one
  - name: privacy
    description: Enter either `public`, `private`, or `unlisted`. Leave empty to keep the current one
  - name: categoryName
    description: The name of the category. Leave empty to keep the current one
  - name: broadcastId
    description: The ID of the broadcast. Leave empty to use the latest monitored broadcast
    default: null
---
