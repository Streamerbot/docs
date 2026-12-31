---
title: Focused App Changed
description: Triggers when the focused application has changed in Wave Link 3
version: 1.1.0
variables:
  - name: appId
    type: string
    description: Identifier of the focused application. Can be used in the [Add Application to Channel](/api/sub-actions/elgato/wave-link-3/channels/add-application-to-channel) sub-action
  - name: appName
    type: string
    description: Name of the focused application
    value: Spotify
  - name: channelId
    type: string
    description: Identifier of the channel the application is in
  - name: channelName
    type: string
    description: Name of the channel the application is in
    value: Music
---
