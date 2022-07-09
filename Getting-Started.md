This will help you to fill out the Input.txt file with your information

Making a custom twitch account to be your bot is up to you.

## Authentication Info
* https://dev.twitch.tv/console 
* Set the application name to whatever you want
* Set your redirect to https://twitchtokengenerator.com
* Set category to Chat Bot
* Copy your client ID into Input.txt after CLIENT_ID:
* Copy your client secret into Input.exe after CLIENT_SECRET:
* https://twitchtokengenerator.com/
* Fill out the info
* Scopes required is just chat:read, chat:edit
* Generate Token! to get the Access Token and Refresh Token which go after ACCESS_TOKEN: & REFRESH_TOKEN: 

## Channel & Bot Info
* The broadcaster ID of the channel you want to get the info from
* Can get the ID here https://www.streamweasels.com/tools/convert-twitch-username-to-user-id/
* Channel name is just the name of the channel your streaming from
* Bot name is just either your twitch name or a bot account you made for this.

## Stream Raiders
* Just put a message after STREAMRAIDER_MSG: of what you want viewers to see every 15 mins
* Include !streamraiders in your stream title

## Shoutouts
* Automatically shouts out listed viewers once per bot reset upon their first message.
* Include the user's name in the Input.txt file after SHOUTOUT:

## Builds
* For builds to currently show up the game must be in the game compatibility list
* Builds must be put in as <BuildName>:<Link to Build> after <GAMENAME>:
* Build name should be all one word
* Build name should be included in stream title after a hashtag
* How game names are written is in the game compatibility list inside quotes