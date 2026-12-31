---
title: Points
description: Reward your viewers with your own points and currencies
version: 1.1.0
---

Streamer.bot has a built-in points system. You can create multiple kinds of points, hand them out automatically to your viewers, and use them in your actions.

::navigate
To get started, navigate to **Services > Points** in Streamer.bot
::

::warning
The points system is still being worked on during the `1.1.0` beta, so expect changes
::

## Point Definitions

A point definition is a kind of points, such as gems or coins. Every user has a separate balance for each of them, on each platform.

Click `Add Definition` to create one:

::field-group
:::field{name=Name type=Text required}
Singular name, such as `Gem`
:::

:::field{name="Plural Name" type=Text}
Plural name, such as `Gems`
:::

:::field{name=Description type=Text}
Description of what these points are for
:::
::

:kbd{value="Right-Click"} a definition to edit it, reset the points of everyone, copy its id for use in C#, or delete it.

## Automatic Payout Rules

Payout rules give points to your viewers at a set interval. Click `Add Rule` to create one:

::field-group
:::field{name="Point Definition" type=Select required}
The kind of points to give
:::

:::field{name=Enabled type=Toggle}
Toggle this rule on or off
:::

:::field{name=Platforms type=Select required}
The platforms this rule is for
:::

:::field{name=Interval type=Number required}
Time between two payouts, in minutes
:::

:::field{name="Reward Amount" type=Number required}
Number of points to give each time
:::

:::field{name="Target Groups" type=Select}
Only give points to users in these groups. Leave unselected for everyone
:::

:::field{name="Active Only" type=Toggle}
Only give points to viewers who are actively present in chat
:::

:::field{name="Max Balance Cap" type=Number}
Optional limit, to stop users from collecting points endlessly
:::
::

## Group Multipliers

Give users in a group more points. Click `Add Multiplier`, then select the point definition, the group and the multiplier.

::tip
Sub-actions and C# methods only use multipliers when you tell them to
::

## Group Exclusions

Users in an excluded group do not receive points automatically. Use `Exclude Bot Groups` to exclude all of your bot groups at once.

## Points Explorer

Browse and search the balances of your users, per point definition and platform.

## Points Audit Trail

View the history of all changes to points, such as payouts, transfers and resets. Turn it on or off with `Enable Logging`.

## Import Existing Points

::field-group
:::field{name="Import Points from CSV"}
Import points from another bot or service. Select an import profile, or set up your own column mapping under `Advanced Parsing & Field Mappings`
:::

:::field{name="Variable Migrator"}
Turn an existing numeric user global variable into points
:::
::

For both, the `Migration Mode` decides whether the imported points are added to the current balances or replace them.

::caution
`Reset Database` permanently deletes all point definitions, balances, payout rules and logs
::

## Usage

:read-more{to="/api/sub-actions/core/points"}
:read-more{to="/api/csharp/methods/core/points"}
