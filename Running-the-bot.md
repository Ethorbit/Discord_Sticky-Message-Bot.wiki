Now that you've [created the bot application on Discord](), you need to run the bot.

## Docker
<details>
   <summary>Docker Container</summary>

## ![DockerHub](https://i.imgur.com/tItmtNW.png) Docker
[![build](https://github.com/Ethorbit/Discord_Sticky-Message-Bot/actions/workflows/docker-image.yml/badge.svg)](https://github.com/Ethorbit/Discord_Sticky-Message-Bot/actions/workflows/docker-image.yml)

Instantly deploy on a server using Docker: https://hub.docker.com/r/ethorbit/discord_sticky-message-bot
> docker run -dit -e BOT_TOKEN="Your bot token" -e STICKY_COOLDOWN="20000" --name sticky-bot ethorbit/discord_sticky-message-bot:linux
</details>

## Manually
<details>
   <summary>Manually</summary>
   
   * Install [node.js](https://nodejs.org/en/download/) and [git](https://git-scm.com/downloads)
   * Run command: 
      > git clone "https://github.com/Ethorbit/Discord_Sticky-Message-Bot.git"
   * Create a file called `.env` inside ./Discord_Sticky-Message-Bot/src/ and add this to it:
     ```
     BOT_TOKEN="Your bot's token here"
     STICKY_COOLDOWN=20000
     ```
   * Run command to start bot:
      > node ./Discord_Sticky-Message-Bot/src/bot.js

   Wait a little and the bot should come online.
   
   If this is on a server, you just need to configure it so that the command runs when the system starts up.
</details>
