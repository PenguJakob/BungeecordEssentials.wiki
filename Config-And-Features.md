# Header and Footer

The config for the header and footer looks as followed:

`Tablist_Header: ""`


`Tablist_Footer: ""`

It looks simple! and it is, the tablist uses variables and most of the config uses variables like this: %VARIABLE%. they define what is put there. So %PLAYER% will display the player's name! For the tablist there are these variables: %PLAYER% %SERVER% %ONLINE% %PING%, and all message related variables in the config use & for color codes, so get coloring! Also to make a new line in the tablist use \n! It is easy to get a nice looking tablist! Use this as an example:

`Tablist_Header: "&e&lServer Name \n &7&oWelcome &e%PLAYER%"`

`Tablist_Footer: "&7&oOnline: %ONLINE% Server: %SERVER% Ping: %PING%"`

That becomes this:

![Image](https://prnt.sc/s9h9x8)