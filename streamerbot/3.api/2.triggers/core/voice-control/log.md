---
title: Log
description: Trigger for everything heard by Voice Control
version: 1.1.0
variables:
  - name: spokenText
    type: string
    description: The text that was heard
    value: hello everyone
  - name: spokenTextConfidence
    type: number
    description: Voice Recognition confidence raw value
    value: 0.92
  - name: spokenTextConfidencePercent
    type: number
    description: Confidence value as a percentage
    value: 92
---

::note
This triggers for all recognized speech, even when it is below your `Min Confidence Threshold`
::
