# 🤖 Twitch GPT Bot

A Twitch chatbot powered by GPT (via OpenRouter) that responds to viewer questions in real time using the `!gpt` command.

## 🧠 Features

- Listens for `!gpt` commands in Twitch chat.
- Sends the message to a GPT model via OpenRouter.
- Responds concisely and in a friendly tone (20 words or fewer).
- Filters ignored users (defined in `.env`).
- Optional context injection from a local `.txt` file.

---

## ⚙️ Setup Instructions

### 1. Clone the Repo

```bash
git clone https://github.com/yourusername/twitch-gpt-bot.git
cd twitch-gpt-bot
```

### 2. Create a .env file in the project root. Here's the example structure:

```
BOT_NAME=YourBotName
CLIENT_ID=your_twitch_client_id
BOT_TOKEN=oauth:your_twitch_bot_token
CHANNEL_NAME1=yourchannel
CHANNEL_NAME2=yourchannel
OPENROUTER_API_KEY=your_openrouter_api_key
REFERER_URL=https://yourwebsite.com
MODELNAME=openai/gpt-3.5-turbo
IGNORED_USERS=user1,user2,user3
FILENAME=context.txt
```

### 3. Create a txt file containing all the personal context of the streamer. 

The twitch bot can respond to user question based on the contents of the txt file. For example, if the user asks the birthday of the streamer, and the txt file contains the information, the bot can answer the question based on the information you have provided in the txt file. This can be especially helpful if you provide the list of games the streamer has played so that when a user asks if the streamer has played the game before, the bot can answer the question correctly. 


### 4. More feature soon! 


