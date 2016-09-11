#Installation Guide
NOTE: Current build only works on Windows OS.

##First time setup
First of all, we're going to use some external software to use our music functionality (ffmpeg and youtube-dl).

###To install ffmpeg:
1. Go to [FFMPEG](https://ffmpeg.org/download.html) and download the compressed file.
2. Extract it wherever you want. 
3. Add the bin directory of the ffmpeg file to your 'path' local variable.
4. That's it!

###To install youtube-dl:
1. Go to [YOUTUBE-DL](http://rg3.github.io/youtube-dl/download.html) and download the .exe file.
2. Place it wherever you want.
3. Add the file path to your local 'path' local variable.
4. That's it!

Now that we have our software set-up we can proceed to join our bot to the server.

###Create bot and joining server:
1. Go to [Discord Applications](https://discordapp.com/developers/applications/me).
2. Create New Application, name your bot whatever you like.
3. Create bot user.
4. Visit this page: https://discordapp.com/oauth2/authorize?&client_id=CLIENT_ID&scope=bot replacing “CLIENT_ID” with your client ID provided on the app page.
5. Select the server you want the bot to join.
6. That's it!

###Setting up the bot
1. Download the project folder or clone it.
2. Go to target folder and open init.txt.
3. On token: place the token provided on your Discord app page.
4. On Guild ID: place the server id. For this, on your discord server right click on the top left side of the client (where your server name is located) and copy id (if this option is not available set discord on developer mode).
5. Bot role: Only users with this role will use the most crucial commands (music functionality, etc). Remember to create this role on your discord as well.
6. The bot should already be on your server, give the bot all possible permissions.

###Running the bot
1. Run antaresbot.jar on target folder.
2. To stop the bot, use !logout command.





