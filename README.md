# Binance Futures Testnet Trading Bot

Python CLI application to place MARKET and LIMIT orders on Binance Futures Testnet (USDT-M).

## Setup

1. Install dependencies:
   pip install -r requirements.txt

2. Create .env file from .env.example and add your Binance Testnet API keys.

## Run Market Order

python src/main.py --symbol BTCUSDT --side BUY --type MARKET --quantity 0.001

## Run Limit Order

python src/main.py --symbol BTCUSDT --side SELL --type LIMIT --quantity 0.001 --price 50000
