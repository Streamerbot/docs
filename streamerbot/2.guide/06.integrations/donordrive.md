---
title: DonorDrive
description: Monitor charity donation events sent from the DonorDrive platform
navigation.icon: null
icon: IconDonorDrive
version: 0.1.5
logo: /img/icons/donordrive.png
---

Integrate Streamer.bot with [DonorDrive](https://donordrive.com)

## Configuration

::steps{level=3}

### Add a DonorDrive service to Streamer.bot

:::navigate
Navigate to **Integrations > DonorDrive** in Streamer.bot
:::

1. :kbd{value="Right-Click"} anywhere in the panel and select `Add`
2. Enter a name for this DonorDrive service
3. Select a charity provider, or enter a custom API endpoint

::

:wip

::tip
Donors can hide the amount of a donation, and registration fees also arrive as donations. Check `donorAmountHidden` and `isRegFee` in your action to handle these
::

::note
Starting with Streamer.bot `1.1.0`, the `created` variable is in UTC, and [Incentive](/api/triggers/integrations/donordrive/incentive) triggers also work for teams
::

## Usage

:read-more{to="/api/triggers/integrations/donordrive"}
