# **XpBank configuration options**
***
XpBank comes with several configuration options which can be edited in the `config.yml` file under the `XpBank` folder located in the `plugins` directory of your server after you run it with XpBank installed.

## Non-message/Non-item values
There are 5 values in `config.yml` that control some of the basic functionality of the plugin. They are:

`maxXpStored` - This is the maximum amount of experience any user can store in the XpBank.

`maxXpHeld` - This is the maximum amount of experience that can be held by a player. Note: This does NOT have ANY effect on experience gained through any means other than through the bank.

'seePlayerBalances' - `true`/`false` value which enables or disables the `/xpbal` command 

'topXpCommand' - `true`/`false` value which enables or disables the `/topxp` command 

'guiMenu' - `true`/`false` value which enables or disables the GUI menu, this controls the behavior of `/xpbank` 

## Placeholders
XpBank has a set of special placeholders that can be used in messages and items in the `config.yml` file. They are:

`%MAX_LEVEL_HELD%` - This will be replaced with the value in `maxXpHeld` converted to a number of experience levels.

`%MAX_LEVEL_STORED` - This will be replaced with the value in `maxXpStored` converted to a number of experience levels.

`%MAX_XP_HELD%` - This will be replaced with the value in `maxXpHeld`.

`%MAX_XP_STORED` - This will be replaced with the value in `maxXpStored`.

`%XP_HELD` - This will be replaced by the amount of experience a given player is holding. This placeholder will not work in all places as some do not have player information.

`%XP_STORED` - This will be replaced by the amount of experience a given player has in the XpBank. This placeholder will not work in all places as some do not have player information.

## Message configuration
Several of the messages in XpBank can be customized as well, all of these messages will support all placeholders listed above.

`messages.noPermission` - Message sent to players when they run a command they do not have permission to use

`messages.improperUse` - Message sent to players when they use improper arguments in a command

`messages.exeeds-hold-limit` - Message sent if a player tries to hold more than the maximum xp

`messages.exeeds-store-limit-target` - Message sent to player if they're trying to give someone xp but it would push them over the maximum amount that can be held

`messages.exceeds-store-limit` - Message sent to player if a player tries to store more than the maximum xp

## GUI
XpBank offers customization for the GUI interface as well. All items in the main menu can be edited, which includes: (Placeholders can be used in the `display-name` and `lore` of the items, player specific ones can be used in `xp-stored` and `xp-held`)

`deposit` - The item used to enter the deposit menu

`withdraw` - The item use to enter the withdraw menu

`xp-stored` - The item used to tell the player how much experience they have in the bank

`xp-held` - The item used to tell the player how much experience they are holding

