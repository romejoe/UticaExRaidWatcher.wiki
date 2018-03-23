Hi admins or whoever comes across this, I'm writing this to try to explain what I did in my short, but imfamous, time as an admin. It has been about a week, so I am trying my best to remember everything that happened. I'm also going to give an explaination of the bot and the code associated. This repository contains all of the code for the bot. A more indepth explaination as to what the bot does and how it works can be found [here](https://github.com/romejoe/UticaExRaidWatcher/wiki/How-it-works). Furthermore, if you want access to the server that runs the bot, have magik let me know and I'll message you with the server information and the admin credentials.


# TLDR:
I don't know what happened. I was just trying to get the bot that I wrote for the Utica folks running. It wasn't malice, it was an mistake on my part. I'm really sorry. Hopefully all of this info will help.

# Timeline
## March 8, 2018
Talked to nacho on the staff channel about what setting up an ExRaid eligible raid notifier for Utica, similar to the one being worked on for the Rome community. 

## March 9-15, 2018
This time was spend actually developing the bot. The commit history on the bot's repo can give some more info. In this time I used my own discord username and password to connect to the discord server. I won't go into specifics here(see bot description), but the bot's messages were sent to the experimental exraid channel.

## March 15, 2018
The bot was finally relatively stable. I talked to Nacho about setting it up, Magik granted me the Admin role. The first thing I did was create the Utica-exraid-eligible channel. Following that, I authorized  the RocketRaids315Bot-Utica to access the server. I was following this guide: https://github.com/reactiflux/discord-irc/wiki/Creating-a-discord-bot-&-getting-a-token . Following this, I was trying to modify the permissions so that the bot could connect to the created channel. I remember looking at the group permissions page, but if I changed anything I don't remember what. Ultimately, I believe I modified the channel permissions for the exraid channel and was able to get the bot to send messages to the channel. At this point, the permissions for the channel should have allowed admins and moderators the ability to see the channel (I can't remember what the send message permissions were) and the bot had the ability to send messages on the channel. **Here is where I think everything got messed up. Again, not malice, just inexperienced with discord server management. This should probably explain why the audit log looks weird. I was trying different things.** 

At some point, I did browse some of the settings of the server. However, I didn't change anything, at least on purpose. 

## March 16, 2018
After confirming that the bot had been running good, I modified the permissions of the exraid channel to allow everyone except for the gymhuntrbot to see the messages.


**I sincerely hope this helps. Any way that I can help, I will.**