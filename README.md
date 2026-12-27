# Discord Server Profile Picture Auto-Changer

A Node.js Discord bot that automatically chooses a random server icon from a local folder and applies it to one Discord server.

The bot changes the icon once when it connects, then rotates it at the interval configured in `.env`.

## Features

- Randomly selects a server icon from the `icons` directory
- Supports PNG, JPG, JPEG, and GIF files
- Changes the icon automatically at a configurable interval
- Ignores unsupported files and warns when no valid icons are found
- Uses Discord's `Manage Server` permission to update the server icon

## Requirements

- Node.js 20.6 or newer
- A Discord application and bot
- Permission to manage the target server
- The bot present in the target server

## Discord Bot Setup

1. Create an application at the [Discord Developer Portal](https://discord.com/developers/applications).
2. Open **Bot**, create a bot, and copy its token.
3. Enable the bot for your application and invite it to your server.
4. When creating the invite, give the bot the **Manage Server** (`MANAGE_GUILD`) permission.
5. Copy the server ID from Discord for `GUILD_ID`.

## Installation

```bash
npm install discord.js
mkdir -p icons
```

Create or update `.env` in the project root:

```env
DISCORD_TOKEN=your_bot_token
GUILD_ID=your_discord_server_id
UPDATE_INTERVAL=60
```

| Variable | Description |
| --- | --- |
| `DISCORD_TOKEN` | Bot token from the Discord Developer Portal |
| `GUILD_ID` | Numeric ID of the server whose icon will change |
| `UPDATE_INTERVAL` | Minutes between icon changes |

`UPDATE_INTERVAL` must be a positive number. For example, `30` changes the icon every 30 minutes.

## Adding Icons

Place PNG, JPG, JPEG, or GIF files directly inside the `icons` directory:

```text
icons/
├── icon-1.png
├── icon-2.jpg
└── icon-3.gif
```

Keep the icon files small enough for Discord's upload limits and use a size appropriate for a server icon.

## Running the Bot

```bash
node index.mjs
```

When connected successfully, the bot prints a ready message, changes the server icon immediately, and continues changing it on the configured interval.

Keep the process running with a terminal session or a process manager/hosting service.

## Troubleshooting

- **`No valid icons found`**: Make sure the `icons` directory contains at least one PNG, JPG, JPEG, or GIF file.
- **`bot is not present in said guild`**: Check `GUILD_ID` and make sure the bot is a member of that server.
- **`insufficient perms in said guild`**: Grant the bot `Manage Server` permission and restart the process.
- **Login or authentication error**: Verify `DISCORD_TOKEN` and regenerate the bot token if it was exposed.

## Security

Never commit `.env` or Discord bot tokens to source control. Keep the token private and rotate it immediately if it is ever exposed.

Replit users can remove the local `.env` workflow and use Replit's Secrets feature instead, keeping the same variable names.

## License

This project is licensed under the [WTFPL](https://choosealicense.com/licenses/wtfpl/)

Code provided by **[Aman](https://github.com/execaman)**.
Published by **[R.Panja](https://github.com/rpanjacodes)**.
