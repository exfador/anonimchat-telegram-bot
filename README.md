![Telegram Q&A](https://raw.githubusercontent.com/exfador/exfador/fdb1a880080dd2e3558e6246f057c2256d9ee6ba/assets/cxh-anonimchat-telegram-bot.png)

# Questions and replies in Telegram

Share your question link. A reader opens it and sends a question. You receive it in Telegram and can reply through the bot.

> [!IMPORTANT]
> **Questions are not anonymous.** VIP users can see who asked a question. The bot also logs questions and replies. Tell readers before sharing a link.

## Who sees what?

- **Readers** use the link to send questions and receive replies.
- **Recipients** answer in Telegram. VIP access also reveals sender identities.
- **Administrators** manage VIP access, view user counts, check response time and send announcements.

## Code map

[<kbd>Message routing</kbd>](handlers.py) · [<kbd>Conversation states</kbd>](states.py) · [<kbd>Database</kbd>](database.py) · [<kbd>Bot entry point</kbd>](bot.py)

The bot uses Python, aiogram 3, aiomysql, requests and ping3.

[<kbd>Author</kbd>](https://t.me/exfador) · [<kbd>Telegram channel</kbd>](https://t.me/naumov_glav)
