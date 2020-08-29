# ⚠️ **Warning:** Under Construction

# Introduction
If you've ever used [Discord](https://discord.com) for a reasonable amount of time then you should be aware of a little thing called Discord Bots. A Discord bot is an artificial user, one that interacts with normal Discord users and handles tedious automated tasks through API calls and coding. In this article I will be guiding you through how to setup your own self-hosted version of the [CommandCleanup](https://github.com/FatAussieFatBoy/CommandCleanup) Discord bot.

> 📝 **Note:**  
> If at any point you decide that self-hosting sounds boring or hard, then don't worry! I've already done all the hard yards and have a [public release of the bot](https://top.gg/bot/420013638468894731) that you can add to your guild, without any need to self-host your own version :heart:

# Prerequisites
Before we get started you will first need to make sure you have a [Discord Account](https://discord.com/register) with a verified email and a [Discord Server](https://support.discord.com/hc/en-us/articles/204849977-How-do-I-create-a-server-) that you have administrator privileges to that will be used for testing and running the bot.

# Discord Setup
Next is to create a Discord application to use as a bridge between the bot coding and the Discord API.

Step 1: Visit the [Discord Developer Applications page](https://discord.com/developers/applications).  
Step 2: Create a new application and give it a name.

![New Discord Application][discord-new-app-gif]

Step 3: Make the application a bot, go-to the **Bot tab**, click **Add Bot**.

![Make Application a Bot][discord-add-bot-gif]

Step 4: Store the **Bot Token** away into a notepad to use later.  
> ⚠️ **Warning:** Never share or upload your bot token as it allows anyone to log in as your bot.

Step 5: Create a bot invite link and add the bot to your server via the **OAuth2 tab**, don't forget to check any permissions the bot might require.

![Invite Discord Bot][discord-invite-gif]

> 📝 **Note:**  
> The minimum required permissions are; `VIEW CHANNELS`, `SEND MESSAGES`, `READ MESSAGE HISTORY` and `MANAGE MESSAGES`. However, for simplicity in this article I've chosen to use only the `ADMINISTRATOR` permission.

# GitHub Repository Setup

---

[discord-new-app-gif]: https://media.giphy.com/media/Y0siuQeG6XPXaStpwf/giphy.gif
[discord-add-bot-gif]: https://media.giphy.com/media/MCdHLakEHxD3WUNkJ7/giphy.gif
[discord-invite-gif]: https://media.giphy.com/media/jt9RbWy0JvxLif74C6/giphy.gif