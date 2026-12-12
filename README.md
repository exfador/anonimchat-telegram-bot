# Telegram Q&A bot with aiogram 3

Share a question link, receive questions in Telegram and reply through the bot.

> [!IMPORTANT]
> Senders can be identified. VIP users can see who asked a question, and the bot logs questions and replies. Tell participants about this before sharing a link.

## How it works

The [message handlers](handlers.py) route incoming questions to the recipient and deliver replies. Administrators can manage VIP access, view user counts, check response time and send announcements.

## Components

[Bot entry point](bot.py) · [Database](database.py) · [Conversation states](states.py)

The bot uses Python, aiogram 3, aiomysql, requests and ping3.

[Author](https://t.me/exfador) · [Telegram channel](https://t.me/naumov_glav)
