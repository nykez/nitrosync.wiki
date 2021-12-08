##   **Notice**: _(12/8/2021)_: Your bot must have SERVER MEMBER INTENT *`*ENABLED**`. Example: https://i.imgur.com/mJ8QaNv.png


***


## This is the most important part of installing the script. Failure to do this properly will result in the script not working properly. Please follow all parts of the guide thoroughly and do not skip!

# GuildID

***

Getting your GuildID is very simple. (Screenshot below)

![](https://i.imgur.com/nYjAtqE.png)

1. Now it's copied to the clipboard navigate to _nitro_sync/lua/nitro_sync/configs/discord_config.lua_
2. Open the file
3. Scroll to the bottom until you see `NitroSync.Config.Discord.GuildID`
4. Paste your value in.

Example: `NitroSync.Config.Discord.GuildID = "8837203712"`

# Invite Link

***

This one is pretty self-explanatory. If you don't know how to generate a invite link then you're gonna have some trouble getting this script to work properly. [Either way here is a guide](https://support.discordapp.com/hc/en-us/articles/208866998-Invites-101)

1. Once you have your invite link copied to the clipboard:
2. Open up the file nitro_sync/lua/nitro_sync/configs/discord_config.lua
3. Find the line with `NitroSync.Config.Discord.InviteLink`
4. Paste your value in

Example: `NitroSync.Config.Discord.InviteLink = "https://discord.gg/jg96mKk"`

# Creating OAuth and Bot Token

***

Things are gonna get a bit tricky here. But if you follow this guide step by step then you won't have any issues and you will be done :)

Navigate to https://discordapp.com/developers/applications/ (Sign in if it asks you)

In the top right corn of this page click "New Application"

A modal will pop up. Give your application a nice name.
    
After creating you will be brought to a new page of your newly created application. Yay!

** Note ** 
On this page you must create a redirect URL for the application to work properly.
This is recommended to just redirect to your website.

![](https://i.imgur.com/YPeCQYm.png)

Click Add Redirect ->

Now enter your redirect url and click Save Changes (this box will popup after you enter the url.)

![](https://i.imgur.com/p2IDtM6.png)

** Now last thing **

Add this URL to the list

Click the drop down (Under OAuth2 URL Generator) and add your redirect then click save

![](https://i.imgur.com/3fGzbcq.png)


5. Next: On the left-side nav bar click "Bot"

6. Now on this page, click (right-side) Add Bot

7. Congrats you just created a bot!

8. Give the bot a nice name, a nice avatar because this will be added to your server.

9. Next:

![](https://i.imgur.com/9upiA2U.png)

10. Copy and ClientID to the file nitro_sync/lua/nitro_sync/discord_config.lua

`Example: NitroSync.Config.Discord.ClientID = "737027172a1200000"`

11. **Reveal the secret code. Copy that code.**

12. Copy and Secret to the file nitro_sync/lua/nitro_sync/discord_config_secured.lua
Paste the value into `NitroSync.Config.Discord.ClientSecret`

Example: `NitroSync.Config.Discord.ClientSecret = "asjdhasdbjhbj12723t21notasectet123"`

 # Notice: (12/8/2021): Your bot must have SERVER MEMBER INTENT **ENABLED**. Example: https://i.imgur.com/mJ8QaNv.png

## Final Step

Enter this URL (while signed in) and replace _CLIENT_ID with the clientID we had earlier copied. It will then ask you to pick a server to invite this Bot to. Pick whatever server you plan on using.

`https://discordapp.com/api/oauth2/authorize?client_id=_CLIENTID_&permissions=8&response_type=code&scope=bot%20identify%20connections%20guilds%20rpc`

![](https://i.imgur.com/5YLYTh1.png)

Done :)