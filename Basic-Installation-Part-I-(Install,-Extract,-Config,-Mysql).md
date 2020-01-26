# This is a simple guide to getting NitroSync onto your Garry's Mod server. This guide does not cover setting up the OAuth/Bot configuration.

## Downloading

***
![](https://i.imgur.com/sed5XiC.png)

* Download the file from gmodstore.com. It will be a zipfile.

![](https://i.imgur.com/GTApUqe.png)

## Extracting

***

* Use your favorite extraction program to unzip this (winrar.. etc). In this case I am using the default windows ZIP extractor.
* Extract the files into your addons file.

![](https://i.imgur.com/acmGqN8.png)

Navigating inside the folder structure should look like this:

![](https://i.imgur.com/x1nTFQp.png)

**If not then you have extracted it wrong and the script will not function.**

## Configuring the Main configuration File

***
### Game Config File

1. Navigation to lua/nitro_sync/configs/game_config.lua
2. Open this file in your editor (visual studio code for me)
3. You can change whatever you like in this file. Your admin groups, open the menu on spawn, chat commands etc.

### Mysql Config File
1. Navigation to lua/nitro_sync/configs/mysql_config.lua
2. Open this file in your editor (visual studio code for me)
3. Change **NitroSync.Config.Database.Module** to your preferred Module. "mysqloo" or "sqlite"
4. If you selected sqlite, then your done and can move on to the bot. **If you selected mysqloo then you have more work.**
5. You must have a database created in order to use the mysql features of this script.

Example Database configuration:

![](https://i.imgur.com/2BgDFE2.png)