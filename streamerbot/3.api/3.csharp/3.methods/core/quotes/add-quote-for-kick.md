---
name: AddQuoteForKick
title: AddQuoteForKick
description: Add a quote for a Kick user. Returns the ID of the quote, or `-1` if the user is not known
version: 1.0.0
parameters:
  - name: userId
    import: core/users/id
  - name: quote
    description: The text of the quote
  - name: captureGame
    description: Set to `true` to save the current category of your Kick channel with the quote
    default: false
example: |
  using System;

  public class CPHInline
  {
      public bool Execute()
      {
          CPH.TryGetArg("userId", out string userId);
          CPH.TryGetArg("rawInput", out string quote);

          int quoteId = CPH.AddQuoteForKick(userId, quote, true);
          CPH.LogInfo($"Added quote {quoteId}");
          return true;
      }
  }
---

:read-more{to="/guide/core/quotes"}
