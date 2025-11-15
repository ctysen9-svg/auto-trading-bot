# Auto Trading Bot (JavaScript)

This is a fully automated trading bot template designed to work with Zerodha Kite Connect API.  
You can deploy it on **Railway**, **Replit**, **Vercel**, or your local machine.

---

## 🚀 Features
- Zerodha KiteConnect API integration  
- Real‑time WebSocket data  
- Supports technical indicators (RSI, Supertrend, EMA etc.)  
- Auto Buy/Sell logic (you add your strategy)  
- Logging & error protection  
- Runs 24/7 on cloud  

---

## 📦 Project Structure
```
auto-trading-bot/
├── index.js          # Main bot file
├── package.json      # Node dependencies
├── README.md         # Documentation (this file)
```

---

## 🔧 Installation

### 1. Install Dependencies
Run this inside the project folder:

```
npm install
```

### 2. Start the Bot
```
npm start
```

---

## 🔑 Environment Variables

Create a `.env` file inside your project folder:

```
KITE_API_KEY=your_api_key
KITE_API_SECRET=your_api_secret
KITE_ACCESS_TOKEN=your_access_token
```

> ⚠️ Do NOT share your API keys publicly.

---

## 🧠 Strategy Section  
Inside **index.js**, you can add your trading strategy. Example placeholder:

```js
function runStrategy(candle) {
    // Example:
    // if (candle.close > candle.open) BUY
    // if (candle.close < candle.open) SELL
}
```

You tell me what strategy you want, and I will code it.

---

## 🚀 Deploy to Railway

1. Go to https://railway.app  
2. Click **“New Project”**  
3. Upload this project folder  
4. Railway will auto-detect Node.js  
5. Set environment variables in **Project Settings → Variables**

---

## ❗Important
You must have an active Zerodha **Kite Connect Subscription** to use this bot.

---

## 🙋 Need More?
Type:
```
add full trading bot code
```
and I will generate the complete automation system.
