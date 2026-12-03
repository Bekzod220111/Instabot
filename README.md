# Movie Code Bot

I post movies on my Telegram channel with a number next to each one. This bot lets people send that number and get the movie back. That's it.

Built with Python, [aiogram 3](https://docs.aiogram.dev/) and SQLite.

## What it does

- Someone sends `24`, the bot sends movie #24
- Post a video in your channel with the number in the caption and the bot saves it by itself
- Admin commands to add, delete and list movies
- Broadcast a message to everyone, and undo it within 48 hours
- See who searched for what, and who blocked the bot

Videos stay on Telegram's servers. The bot only stores a small text `file_id`, so it uses almost no disk space.

## Quick start

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file:

```env
BOT_TOKEN=your-token-from-botfather
ADMIN_IDS=your-telegram-id
DB_PATH=movies.db
CHANNEL_ID=-1001234567890
```

Then run `python bot.py`.

To get movies in automatically, add the bot to your channel as an admin and put the channel ID in `CHANNEL_ID`.

## Commands

Users: `/start`, or just send a number.

Admins (set in `ADMIN_IDS`):

| Command | What it does |
|---|---|
| `/add` | Add a movie |
| `/delete <number>` | Delete a movie |
| `/list`, `/count` | List movies, count them |
| `/stats` | Users and movies at a glance |
| `/recent`, `/history <user_id>` | See searches |
| `/blocked` | Who blocked the bot |
| `/broadcast`, `/undo <id>` | Message everyone, take it back |
| `/cancel` | Cancel what you're doing |

## Running it 24/7

On an Ubuntu server, run it as a systemd service so it restarts on its own:

```ini
[Unit]
Description=Movie Telegram Bot
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/movie-bot
ExecStart=/home/ubuntu/movie-bot/venv/bin/python bot.py
Restart=always

[Install]
WantedBy=multi-user.target
```

To update: `git pull && sudo systemctl restart moviebot`

## Heads up

Don't commit `.env` or `movies.db`. They hold your bot token and your users' data.
