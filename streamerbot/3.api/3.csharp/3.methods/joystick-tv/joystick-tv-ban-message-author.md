---
name: JoystickTvBanMessageAuthor
title: JoystickTvBanMessageAuthor
description: Bans the author of a Joystick.tv chat message
version: 1.1.0
parameters:
  - name: messageId
    import: joystick-tv/message-id
example: |
  using System;

  public class CPHInline
  {
      public bool Execute()
      {
          CPH.TryGetArg("messageId", out string messageId);

          CPH.JoystickTvBanMessageAuthor(messageId);
          return true;
      }
  }
---
