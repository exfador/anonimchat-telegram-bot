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

[<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-message-routing-d13c.svg" alt="Message routing" align="middle">](handlers.py) [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-conversation-states-e74f.svg" alt="Conversation states" align="middle">](states.py) [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-database-8834.svg" alt="Database" align="middle">](database.py) [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-bot-entry-point-f241.svg" alt="Bot entry point" align="middle">](bot.py)

The bot uses Python, aiogram 3, aiomysql, requests and ping3.

[<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-author-5506.svg" alt="Author" align="middle">](https://t.me/exfador) [<img src="https://raw.githubusercontent.com/exfador/exfador/b1d9eb9efe112dee19326035ee62d0e062d17ce2/assets/buttons/nav-telegram-channel-47fd.svg" alt="Telegram channel" align="middle">](https://t.me/naumov_glav)
