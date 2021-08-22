This page is a usage reference for Bot Users. If you're looking for information on how to modify and/or extend the bots capabilities head over to the [repository itself](https://github.com/BitPatty/RaceAnnouncerBot).

## Usage

### Inviting the bot

You can invite the bot to servers you manage through the following link: 

https://discord.com/oauth2/authorize?client_id=875658570522320936&permissions=67193920&scope=bot

> Keep all the permissions checked - the bot will refuse to work if you remove any of the requested permissions.

### Bot interactions

Only users with the `Administrator` role can interact with the bot. Commands are identified by bot mentions, such as `@Race Announcer Bot help` which posts a quick reference of the most important commands:

![Discord Help Command Preview](https://archive.org/download/race-announcer-bot-discord-commands/discord_help_command.png)

#### Registering/Removing a tracker

To track games in your Discord, mention the bot and tell it which game/platform it should track and in which channel to post the announcements. For that you will have to enter the slug of the game. If you don't know where you can find the slug, check out the reference in the [Identifying a games slug section](#identifying-a-games-slug).

![Discord Track/Untrack Command](https://archive.org/download/race-announcer-bot-discord-commands/discord_track_untrack_command.png)

#### Listing registered trackers
Last but not least there's a list command which allows you to list all trackers in your Guild:

![Discord List Command](https://archive.org/download/race-announcer-bot-discord-commands/discord_list_trackers.png)

### Reactions

The bot will react to some your commands with an emote depending on whether it managed to process your input. You will receive a checkmark if everything is ok, a red X if your command can not be processed and a red question mark if it doesn't understand your command.

## Identifying a games slug

The slug for racetime games can be found in the URL as well as on the game page itself:

![Racetime Slug](https://archive.org/download/race-announcer-bot-discord-commands/racetime_slug.png)

The slug for SRL games can be found in the URL:

![SRL Slug](https://archive.org/download/race-announcer-bot-discord-commands/srl_slug.png)

## Removing the bot

To remove the bot from your Discord server you can simply kick it.


