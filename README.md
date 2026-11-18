# Kurama 🦊 Telegram Trading-Signals Bot

Kurama is a Telegram bot, built in Python by **Eniola** (freelance web designer & software engineer), that delivers market signals for forex and crypto pairs straight into a chat.

## What it does

- 📊 Generates buy/sell signals from technical indicators: RSI, MACD, Bollinger Bands, Stochastic, moving averages, ADX, ATR, Ichimoku, Fibonacci retracements and more
- 🔔 Optional auto-signals on a timer, plus a "top signals" view
- 💱 Live prices from free public data sources, with fallbacks and a short-lived cache
- 🧰 Inline-keyboard menus, an admin panel (stats, broadcast) and JSON-based storage
- 🌐 Flask web server with `/health` and webhook endpoints for hosting (e.g. PythonAnywhere)

## Tech

Python · Flask · pyTelegramBotAPI · Requests

## Setup

1. Create a bot with [@BotFather](https://t.me/BotFather) and copy its token.
2. Install dependencies: `pip install flask pytelegrambotapi requests`
3. Set your own bot token and admin ID in the config section at the top of the script (ideally loaded from environment variables, never committed), then run the app.

> ⚠️ Signals are for information only and are not financial advice.

## Author

**Eniola**: Freelance Web Designer & Software Engineer, Denmark
GitHub: [@dadaeniola510-dotcom](https://github.com/dadaeniola510-dotcom)
