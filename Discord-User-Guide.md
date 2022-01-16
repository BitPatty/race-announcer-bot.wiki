This page is a usage reference for bot users. If you're looking for information on how to modify and/or extend the bots capabilities head over to the [repository](https://github.com/BitPatty/RaceAnnouncerBot).

> If you're migrating from the old Race Announcer Bot, make sure to kick the old bot after you're done. If you encounter problems during the migration message `psy#1363` on Discord.

> Note: The SRL integration doesn't work properly for now. It doesn't update when the last entrant finishes due to a change in SRLs API.

## Usage

### Inviting the bot

You can invite the bot to servers you manage through the following link: 

https://discord.com/api/oauth2/authorize?client_id=875658570522320936&permissions=67128320&scope=bot%20applications.commands

> Note: Keep all the permissions checked - the bot will refuse to work if you remove any of the requested permissions.

### Bot interactions

Only users with the `Administrator` permission can interact with the bot. Enter `/` in discord to get a list of available commands.

![Bot Interaction List](https://share.zint.ch/images/race-announcer-bot/rab_commands.png)


#### Registering/Removing a tracker

To track games in your Discord, mention the bot and tell it which game/platform it should track and in which channel to post the announcements. For that you will have to enter the slug of the game. If you don't know where you can find the slug, check out the reference in the [Identifying a games slug section](#identifying-a-games-slug):

`/track <provider> <slug> <channel>`, or `/untrack <provider> <slug>`

> You can't track the same game of the same platform in multiple channels simultaneously. If you have an existing tracker for Game A of racetime in Channel A and register a tracker for Game A of racetime in Channel B it will simply replace the previously registered tracker.

> You can only track games/categories that have been approved by racetime/SRL. If your game/category just got approved you might have to wait around an hour for it to be synced by the bot before you can register a tracker.

#### Listing registered trackers
You can use the `/list` command to list all active trackers in your Guild.

### Replies

The bot will reply to some your commands with an emote or a message depending on whether it managed to process your input. You will receive a checkmark if everything is ok, a red X if your command can not be processed and a red question mark if it doesn't understand your command.

***

## Identifying a games slug

The slug for racetime games can be found in the URL as well as on the game page itself:

![Racetime Slug](https://archive.org/download/race-announcer-bot-discord-commands/racetime_slug.png)

The slug for SRL games can be found in the URL:

![SRL Slug](https://archive.org/download/race-announcer-bot-discord-commands/srl_slug.png)

## Removing the bot

To remove the bot from your Discord server you can simply kick it.

## Fair Use Notice

The Race Announcer Bot service is a free, public instance intended for use in speedrunning community
Discord guilds to track races. If it is established that the bot is being used
excessively (e.g. the amount of games tracked by an individual guild exceeds normal levels), we reserve
the right to curtail or restrict the service (on a temporary or permanent basis) with or without prior
notice for these guilds or take other appropriate steps such that the tracking performance for other
guilds will not be impacted negatively.

## Questions & Issues

The following bots are official instances:
- `Race Announcer Bot#4507` (User ID: 875658570522320936)
- `Race Announcer Bot PPRD#9035` (User ID: 446990157543899136)

If your bot has a different User ID it is not managed by us and you should contact the respective bot owner.

If you have questions, want to report problems or request new features either open a new issue in the [RaceAnnouncerBot Repository](https://github.com/BitPatty/RaceAnnouncerBot/issues/new/choose) or message `psy#1363` on Discord.

