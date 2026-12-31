---
name: AddQuoteForYouTube
title: AddQuoteForYouTube
description: Add a quote for a YouTube user. Returns the ID of the quote, or `-1` if the user is not known
version: 0.2.0
parameters:
  - name: userId
    import: core/users/id
  - name: quote
    description: The text of the quote
example: |
  using System;

  public class CPHInline
  {
      public bool Execute()
      {
          CPH.TryGetArg("userId", out string userId);
          CPH.TryGetArg("rawInput", out string quote);

          int quoteId = CPH.AddQuoteForYouTube(userId, quote);
          CPH.LogInfo($"Added quote {quoteId}");
          return true;
      }
  }
---

:read-more{to="/guide/core/quotes"}
