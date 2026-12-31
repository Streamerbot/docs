---
name: MeldStudioHideLayerByName
title: MeldStudioHideLayerByName
description: Hides the selected Meld Studio Layer by name
parameters:
  - name: sceneName
    type: string
    value: '"Gaming"'
    description: Enter the Scene Name
  - name: layerName
    type: string
    value: '"Alerts"'
    description: Enter the Layer Name
  - name: connectionIdx
    type: number
    default: -1
    description: Enter the connection index number (`-1` is a fallback for the `Default` connection)
version: 0.2.5
---