---
title: Set Media Layer Source
description: Change the source of an image or media layer in Meld Studio
parameters:
  - name: Connection
    import: meld-studio/connection
  - name: Scene
    import: meld-studio/scene
  - name: Layer
    import: meld-studio/layer
  - name: URL
    type: Text
    required: true
    description: Enter the new source. Variables are supported, for example `%targetUserProfileImageUrl%`
---
