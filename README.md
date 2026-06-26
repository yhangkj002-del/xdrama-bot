# xdrama-bot
from telegram import Bot import os import time  TOKEN = os.getenv("BOT_TOKEN") CHANNEL = "@your_channel"  bot = Bot(token=TOKEN)  while True:     bot.send_message(         chat_id=CHANNEL,         text="🎬 XDrama Daily Task is LIVE!"     )      print("sent")     time.sleep(3600) python-telegram-bot==20.0
