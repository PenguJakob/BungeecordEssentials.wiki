# Header and Footer

The config for the header and footer looks as followed:

`Tablist_Header: ""`


`Tablist_Footer: ""`

It looks simple! and it is, the tablist uses variables and most of the config uses variables like this: %VARIABLE%. they define what is put there. So %PLAYER% will display the player's name! For the tablist, there are these variables: %PLAYER% %SERVER% %ONLINE% %PING%. Also to make a new line in the tablist use \n! It is easy to get a nice looking tablist, Use this as an example:

`Tablist_Header: "&e&lServer Name \n &7&oWelcome &e%PLAYER%"`

`Tablist_Footer: "&7&oOnline: %ONLINE% Server: %SERVER% Ping: %PING%"`

That becomes this:

![Tablist_Image](https://user-images.githubusercontent.com/16159410/80851222-f4db3600-8be5-11ea-8e7f-863b2c75da67.png)

and that is how to get a nice tablist, have fun!


# Staff Chat

The staff chat in this plugin works a bit different but works its core purpose. You can chat through staff chat two ways: the command /sc or the chat beginner(default is #). What is the chat beginner? Well, it is what you put at the beginning of you chat to talk through staff chat.

Example: you could put in chat "# hacker in KitPVP!"

![Screenshot_7](https://user-images.githubusercontent.com/16159410/80851492-c1011000-8be7-11ea-81e3-d075b866685b.png)

![Screenshot_8](https://user-images.githubusercontent.com/16159410/80851494-c65e5a80-8be7-11ea-9002-d72fd6de57af.png)

and it would come up in staff chat(without the #).

staff chat also broadcasts to all staff on all servers!

The message for staff chat looks like this:

`StaffChat_Message: "&8[&aSC&8] &a%PLAYER%&8: &7%MESSAGE%"`
the config looks like this:

`Chat_Beginner: "# "`

this feature has these variables: %PLAYER% %MESSAGE% %SERVER%

you can also change the Beginner to whatever you want, some good examples: "$ ","@ ", and "! "

I would not recommend something like this: "staff "

but whatever you want!


# punishments

punishments work network-wide and you can affect anyone on the network from any server!

below are all the punishment types

## Bans

bans are simple you cant get access to the server while banned

There are two commands and two types of bans:

**Tempbans:**

With the command /tempban

the args are /tempban player time reason

The rest is self-explanatory but the time works like this, it works on a scale of s = second, m = minute, h = hour, d = day, w = week, mo = month. you type it out like this 1d2h3m

Example: /tempban JonDoe 1d2h3m Hacking

![Screenshot_9](https://user-images.githubusercontent.com/16159410/80852151-f4de3480-8beb-11ea-95e8-34aebbc17171.png)



**Permanent Bans:**

Perm bans use the /ban command

the args are /ban player reason

this command is self-explanatory

![Screenshot_10](https://user-images.githubusercontent.com/16159410/80852154-f7d92500-8beb-11ea-92f7-7e59c807b892.png)

**You can unban any banned player with the /unban command**


## Mutes

Like bans there are also two commands to mute:


**Temp Mute**

This is done with the /tempmute command

the args are /tempmute player time reason

the time works the same as temp bans

![Screenshot_11](https://user-images.githubusercontent.com/16159410/80852155-fdcf0600-8beb-11ea-84e8-a823ad93f881.png)


**Perm Mute**

This is done with the /mute command

Args are /mute player reason

![Screenshot_12](https://user-images.githubusercontent.com/16159410/80852156-fe679c80-8beb-11ea-8aaf-a6766dd5027a.png)


**you can unmute any muted player with /unmute**

## kick

This command can be used to kick any player on the network off the server.

Usage: /kick player reason

![Screenshot_13](https://user-images.githubusercontent.com/16159410/80852215-6cac5f00-8bec-11ea-87cb-70198ee0854a.png)


# Hub command

This is a fully customizable command that can transport your players to the hub of your network!

The config for this is as following:


`Hub_Command_Enabbled: true`


This one is self-explanatory is enables and disables the command



`Hub_Command: "hub"`


This changes what you type so /hub or you can change it to lobby and you would do /lobby


`Hub_Server: lobby`


This is what server the player will be sent to it must be the same as the bungeecord config!!!
