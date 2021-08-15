This page is intended as a reference for Bot Users. If you're looking for information on how to modify and/or extend the bots capabilities check out the [repository itself](https://github.com/BitPatty/RaceAnnouncerBot).

## Usage (Discord)

### Inviting the bot

To invite the bot, open the following link: https://discord.com/oauth2/authorize?client_id=875658570522320936&permissions=67193920&scope=bot. Keep all the permissions checked - the bot will refuse to post any messages if you remove one of the requested permissions.

### Commands

The commands are triggered by mentioning the bot, such as `@Race Announcer help` to post a quick reference of tracking commands:

![Discord Help Command Preview](https://archive.org/download/race-announcer-bot-discord-commands/discord_help_command.png)

To track games in your Discord, mention the bot and tell it which game/platform it should track and in which channel. For that you will have to enter the slug of the game. If you don't know where you can find the slug, you can find a reference in the [Identifying a games slug section](#identifying-a-games-slug).

![Discord Track/Untrack Command](https://archive.org/download/race-announcer-bot-discord-commands/discord_track_untrack_command.png)

Last but not least there's a list command which allows you to list all trackers in your Guild:

![Discord List Command](https://archive.org/download/race-announcer-bot-discord-commands/discord_list_trackers.png)

### Reactions

The bot will react to some your commands with an emote depending on whether it managed to process your input. You will receive a checkmark if everything is ok, a red X if your command can not be processed and a red question mark if it doesn't understand your command.

## Identifying a games slug

The slug for racetime games can be found in the URL as well as on the game page itself:

![Racetime Slug](https://archive.org/download/race-announcer-bot-discord-commands/racetime_slug.png)

The slug for SRL games can be found in the URL:

![SRL Slug](https://archive.org/download/race-announcer-bot-discord-commands/srl_slug.png)




