---
title: Test
description: Trigger for a Test trigger
version: 0.2.0
variables:
  - name: isTest
    type: boolean
    description: Is this action a test?
    value: True
parameters:
  - name: Comment
    type: Text
    description: Optional comment, shown in the `Criteria` column of the trigger
---

## Details
Using this trigger you can test your action, to do this simply `right-click` on the trigger and click the `Test Trigger` button

Add the arguments you want to test with as names and values, directly in the list. Press :kbd{value="Enter"} to move from a name to its value, and then to the next row.