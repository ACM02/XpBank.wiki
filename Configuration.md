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

### Player specific

These placeholders will not work in all places as player information is sometimes not connected to a placeholder.

`%XP_HELD` - This will be replaced by the amount of experience a given player is holding. 

`%XP_STORED` - This will be replaced by the amount of experience a given player has in the XpBank.

`%TOTAL_XP%` - This will be replaced by the experience held by a player plus their experience stored in the XpBank. 

`%TOTAL_XP_LEVEL` - This will be replaced by the experience held by a player plus their experience stored in the XpBank converted to a number of experience levels.

## Message configuration
Several of the messages in XpBank can be customized as well, all of these messages will support all placeholders listed above.

`messages.noPermission` - Message sent to players when they run a command they do not have permission to use

`messages.improperUse` - Message sent to players when they use improper arguments in a command

`messages.exeeds-hold-limit` - Message sent if a player tries to hold more than the maximum xp

`messages.exeeds-store-limit-target` - Message sent to player if they're trying to give someone xp but it would push them over the maximum amount that can be held

`messages.exceeds-store-limit` - Message sent to player if a player tries to store more than the maximum xp

## GUI
XpBank offers customization for the GUI interface as well. All items in any can be edited, which includes: (Placeholders can be used in the `display-name` and `lore` of the items, player specific ones can be used in `gui.main-menu.xp-stored` and `gui.main-menuxp-held`)

### Main menu

`gui.main-menu.name` - The name used for the main menu.

`gui.main-menu.deposit` - The item used to enter the deposit menu

`gui.main-menu.withdraw` - The item use to enter the withdraw menu

`gui.main-menu.xp-stored` - The item used to tell the player how much experience they have in the bank

`gui.main-menu.xp-held` - The item used to tell the player how much experience they are holding

### Deposit menu

`gui.deposit-menu.name` - The name used for the deposit menu

`gui.deposit-menu.25-percent` - The item used to deposit 25% of the player's experience.
`gui.deposit-menu.50-percent` - The item used to deposit 50% of the player's experience.
`gui.deposit-menu.75-percent` - The item used to deposit 75% of the player's experience.
`gui.deposit-menu.100-percent` - The item used to deposit 100% of the player's experience.

`gui.deposit-menu.1-level` - The item used to deposit 1 level of the player's experience.
`gui.deposit-menu.5-levels` - The item used to deposit 5 levels of the player's experience.
`gui.deposit-menu.10-levels` - The item used to deposit 10 levels of the player's experience.
`gui.deposit-menu.15-levels` - The item used to deposit 15 levels of the player's experience.

`gui.deposit-menu.max` - The item used to deposit the maximum experience the player can deposit.

### Withdraw menu

`gui.deposit-menu.name` - The name used for the deposit menu

`gui.withdraw-menu.25-percent` - The item used to deposit 25% of the player's XpBank balance.
`gui.withdraw-menu.50-percent` - The item used to deposit 50% of the player's XpBank balance.
`gui.withdraw-menu.75-percent` - The item used to deposit 75% of the player's XpBank balance.
`gui.withdraw-menu.100-percent` - The item used to deposit 100% of the player's XpBank balance.

`gui.withdraw-menu.1-level` - The item used to withdraw 1 level from the XpBank.
`gui.withdraw-menu.5-levels` - The item used to withdraw 5 levels from the XpBank.
`gui.withdraw-menu.10-levels` - The item used to withdraw 10 levels of from the XpBank.
`gui.withdraw-menu.15-levels` - The item used to withdraw 15 levels of from the XpBank.

`gui.withdraw-menu.max` - The item used to withdraw the maximum experience the player can withdraw.