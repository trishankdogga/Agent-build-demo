# Day 9: PrepPal Capstone on Telegram

The Day 8 supervisor team connects to real tools: a Telegram bot, Google Sheets and Gmail.

## Features
- Students chat with PrepPal on **Telegram**.
- The mentor gets each score with **Approve / Reject** buttons.
- Approved scores are saved to **Google Sheets** (CSV backup if Sheets fails).
- A score report is **emailed** to the mentor.
- Every step is written to `team.log`.

## Flow
```
Student (Telegram) → supervisor → coach → mentor_approval (buttons) → records → Sheets + Gmail
```

## Tech
LangGraph, LangChain, Groq, ChromaDB, Pydantic, gspread, python-telegram-bot, smtplib.

## Setup
Add these to Colab Secrets (see `.env.example`):
`GROQ_API_KEY`, `TELEGRAM_BOT_TOKEN`, `MENTOR_CHAT_ID`, `GMAIL_ADDRESS`, `GMAIL_APP_PASSWORD`, `MENTOR_EMAIL`

- Bot token: create a bot with @BotFather on Telegram.
- Mentor chat id: send `/myid` to the bot.
- Gmail app password: Google Account → Security → App passwords.

## Run
1. Open `Day9_PrepPal_Telegram_Capstone.ipynb` in Google Colab.
2. Run all cells in order and allow Google sign-in.
3. Chat with the bot on Telegram. Run the stop cell to shut it down.

Secrets are never stored in this repo.
