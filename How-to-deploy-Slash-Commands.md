### *This wiki/tutorial is still under development. There are so many things to be reconfigured. We apologize for any inconvenience.*

Disclaimer
---
This tutorial is completely **optional**. You can to not follow this tutorial if you want to. We do NOT offer any kind of support if you use our `canary` releases.

Introduction
---
This is a tutorial about how to deploy slash command feature. If you want this feature enabled, you must follow the prerequisites below.

Prerequisites
---
You must follow the [Shaii Self host Tutorial](https://github.com/hyperion-foundation/shaii/wiki/Shaii-Self-host-Tutorial) first before get into this tutorial.

If you think you've done the [Shaii Self host Tutorial](https://github.com/hyperion-foundation/shaii/wiki/Shaii-Self-host-Tutorial), you can immediately follow this tutorial.

Step-by-Step (Already have an app/bot)
---
You must already have the bot `token`. If you think you didn't save the bot `token`, you can reset the bot token before follow this tutorial.

1. Go to [Discord Developer Portal](https://discord.com/developers/applications).
2. Choose any bot that want to be used.
3. Click the `OAuth2` button, and copy the `Client ID`.
4. Open any text editor (e.g. Visual Studio Code, etc).
5. Open the `.env.example` file from the shaii on your text editor.
6. Replace the `CLIENT_ID` in the `.env.example` file with your bot `Client ID` you copy before.
7. Before you save the file, you should rename the `.env.example` file to `.env`, and then you can save it.
8. Open any CLI (Command Line Interface) (e.g. Command Prompt, Git Bash, etc).
9. Make your CLI point to your bot folder:
- Example:
  - Command Prompt:
  `D:` -> `cd D:\shaii`
  - Git Bash:
  `cd /d/shaii`
10. Execute the `deploy-command.js` file by typing this command: `node deploy-command.js`.
> If the execution was successful, the CLI will respond with this message: `Successfully reloaded 16 application (/) commands.`

> If the execution was failed, the CLI will respond with a message based on your error (e.g. unknown token, errors on the slash command files, etc).
11. The slash command should be available now if you don't receiving any errors while deploying. You can start your bot by typing this command: `node index.js` (without process manager) or `pm2 start index.js` (with process manager).
