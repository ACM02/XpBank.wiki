# **How do I use XpBank?**

***
## Installation
Installing XpBank on your server is very simple!

Step 1. Make sure your server supports plugins (Any of Spigot, CraftBukkit, or Paper will work)

Step 2. Download XPBank.jar from the [official spigot page](https://www.spigotmc.org/resources/xpbank.101132/)

Step 3. Put XPBank.jar into your plugins folder in your server directory and restart your server! That's it! 

## Commands
You've intalled XpBank, great! Now what?

First, let's go over some notation for commands in case you aren't familiar.

XpBank comes several commands that let you navigate the features of the plugin. We're going to start by looking at the command you'll probably use the most: `/xpbank`
### /xpbank
`/xpbank` - This command will either: Output the amount of xp you have stored into your chat **or** open the XpBank GUI. To control what this command does just change the value of `guiMenu` in the [configuration](https://github.com/ACM02/XpBank/wiki/Configuration).

`/xpbank xpheld` - Outputs the amount of xp your player is carring (In your xp bar) in experience points.

`/xpbank xpstored` - Outputs the amount of xp you have stored into your chat.

`/xpbank deposit <amount> [levels/points]` - Deposits `<amount>` experience points into the bank, or `<amount>` levels into the bank depending on what value is put for `[levels/points]`. If unspecified, experience points will be deposited.

`/xpbank deposit max` - Deposits either all of the experience held by your player, or until the bank is full. 

`/xpbank withdraw` - 