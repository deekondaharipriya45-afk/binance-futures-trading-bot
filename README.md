📘 Binance Futures Testnet Trading Bot (CLI)
📌 Overview

This project is a simplified Python-based CLI Trading Bot that places orders on Binance Futures Testnet (USDT-M).

The application demonstrates:

1. Binance Futures API integration

2. Structured modular code design

3. CLI-based user input

4. Input validation

5. Logging of API requests and responses

6. Exception handling

This project was built as part of a technical assessment.

🚀 Features

1. Place MARKET orders

2. Place LIMIT orders

3. Supports both BUY and SELL

4. CLI-based input using argparse

5. Structured code (client, orders, validators, logging)

6. Logs API requests, responses, and errors

7. Exception handling for invalid inputs and API failures

📂 Project Structure
trading_bot/
│
├── bot/
│   ├── __init__.py
│   ├── client.py
│   ├── orders.py
│   ├── validators.py
│   └── logging_config.py
│
├── cli.py
├── requirements.txt
├── README.md
└── .gitignore
🛠 Setup Instructions
1. Clone the Repository
git clone https://github.com/deekondaharipriya45-afk/binance-futures-trading-bot.git
cd binance-futures-trading-bot
2. Create Virtual Environment
python -m venv venv

Activate:

Windows:

venv\Scripts\activate

Mac/Linux:

source venv/bin/activate
3. Install Dependencies
pip install -r requirements.txt
4. Create .env File

Create a file named .env in the root directory:

BINANCE_API_KEY=your_api_key
BINANCE_SECRET_KEY=your_secret_key

Use Binance Futures Testnet (Demo) API keys only.

🧪 How To Run
▶ Place MARKET Order
python cli.py --symbol BTCUSDT --side BUY --type MARKET --quantity 0.003
▶ Place LIMIT Order
python cli.py --symbol BTCUSDT --side BUY --type LIMIT --quantity 0.003 --price 50000
📝 Example Output
====== Order Request Summary ======
Symbol   : BTCUSDT
Side     : BUY
Type     : MARKET
Quantity : 0.003

====== Order Response ======
Order ID     : 12550382042
Status       : NEW
Executed Qty : 0.000
Avg Price    : 0.00

Order placed successfully!
📄 Logging

All API requests, responses, and errors are logged to:

trading_bot.log

Logging includes:

Order request details

API responses

Error messages

⚠️ Important Notes

1. Uses Binance Futures Testnet (Demo) environment

2. Minimum notional value must be ≥ $100 (Binance Futures rule)

3. .env file is excluded from Git for security

4. API keys are not hardcoded

🧠 Assumptions

1. User has valid Binance Futures Testnet API credentials

2. User has sufficient demo margin balance

3. User runs the application in a Python 3.x environment
