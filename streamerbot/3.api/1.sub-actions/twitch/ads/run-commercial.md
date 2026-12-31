---
title: Run Commercial
description: Start an ad break on your Twitch channel
parameters:
  - name: Duration
    type: Select
    required: true
    description: |
      Duration of ad break, in seconds
      - Accepted Values: `30`, `60`, `90`, `120`, `150`, `180`
variables: []
csharpMethods:
  - TwitchRunCommercial
---

::note
Starting with Streamer.bot `1.1.0`, an ad only runs if the last one was at least 8 minutes ago
::
