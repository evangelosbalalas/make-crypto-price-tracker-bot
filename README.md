# Automated Crypto Price Tracker, Portfolio Logger & Telegram Alert Bot (Make.com)

An end-to-end no-code automation workflow built in *Make.com* that monitors cryptocurrency prices in GBP (£), logs historical portfolio valuations into *Google Sheets, and sends real-time **Telegram* alerts when price volatility exceeds user-defined thresholds.

## 🚀 Key Features
* *Client-Controlled Configuration:* Reads coins, alert thresholds (%), and holdings directly from a Watchlist tab in Google Sheets—no need to edit the Make scenario to add/remove assets.
* *Live Market Data (REST API):* Fetches real-time GBP prices and 24-hour percentage changes via the CoinGecko public API with automated JSON parsing.
* *Automated Portfolio & History Logging:* Calculates current position values (Price_GBP × Holdings) and appends timestamped records to a Price_History sheet.
* *Smart Volatility Filtering:* Uses a Router and conditional Filter to trigger Telegram notifications only when 24h price movement meets or exceeds the target threshold (preventing notification spam).
* *Built-in Error Handling:* Includes a dedicated error-handling route on the HTTP module that immediately alerts the user via Telegram if the API call fails.

## 🛠️ Tech Stack & Modules
* *Orchestration:* Make.com (Scheduled Trigger, Router, Filters, Error Handler)
* *Data Source:* CoinGecko REST API (HTTP - Make a request)
* *Database / UI:* Google Sheets (Search Rows, Add a Row)
* *Notifications:* Telegram Bot API (Send a Text Message)

## 📊 Estimated Business Value (ROI)
* *Problem:* Manually checking multiple asset prices, calculating portfolio values in GBP, and logging them into a spreadsheet takes ~15 minutes/day (~7.5 hours/month) and is prone to manual entry errors.
* *Solution:* Fully automated scheduled pipeline executing in <5 seconds per run with 100% data accuracy and instant volatility alerts.

## ⚙️ Setup Instructions
1. Import Crypto Price Tracker & Telegram Alert Bot!.blueprint.json into a new Make.com scenario (More -> Import Blueprint).
2. Create a Google Sheet with two tabs:
   * Watchlist (Coin_ID, Symbol, Alert_Threshold_Pct, Holdings)
   * Price_History (Timestamp, Coin, Price_GBP, 24h_Change_pct, Position_Value_GBP)
3. Connect your Google Sheets account and add your Telegram Bot Token (via @BotFather) and Chat ID.
4. Set your preferred schedule and toggle the scenario *ON*.
