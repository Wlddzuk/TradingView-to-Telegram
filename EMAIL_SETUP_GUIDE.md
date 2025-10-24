# 📧 Email-Based Setup Guide (Free TradingView)

This guide is for users with **FREE TradingView accounts** who cannot use webhooks.

## 🎯 How It Works

```
TradingView Pine Script
    ↓ (sends email alert)
Gmail INBOX
    ↓ (IMAP polling every 5 min)
Vercel Serverless Function
    ↓ (parses & formats)
Telegram Bot
    ↓
Your Telegram Channel 🎉
```

---

## 📋 Prerequisites

- ✅ **Free TradingView account** (no premium needed!)
- ✅ **Gmail account** (for receiving alerts)
- ✅ **Telegram Bot** (from @BotFather)
- ✅ **Vercel account** (free tier works)
- ✅ **GitHub account** (for automated polling)

---

## 🚀 Step-by-Step Setup

### **Step 1: Set Up Gmail App Password**

1. Go to [Google Account Settings](https://myaccount.google.com/)
2. Security → 2-Step Verification (enable if not already)
3. Search for "App passwords"
4. Create new app password → Select "Mail" and "Other (Custom name)"
5. Copy the 16-character password (format: `xxxx xxxx xxxx xxxx`)

⚠️ **Important**: Use the **app password**, NOT your regular Gmail password!

---

### **Step 2: Create Telegram Bot**

1. Message [@BotFather](https://t.me/BotFather) on Telegram
2. Send `/newbot`
3. Follow prompts to name your bot
4. Copy the **bot token** (looks like: `1234567890:ABCdefGHIjklMNOpqrsTUVwxyz`)

5. **Get your Chat ID**:
   - Send any message to your bot
   - Visit: `https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getUpdates`
   - Find `"chat":{"id":-1001234567890}` in the response
   - Copy the chat ID (including the minus sign!)

---

### **Step 3: Deploy to Vercel**

1. **Fork this repository** on GitHub

2. **Sign up for Vercel**: https://vercel.com/

3. **Import your GitHub repo**:
   - New Project → Import Git Repository
   - Select your forked repo

4. **Configure Environment Variables** in Vercel dashboard:
   ```
   GMAIL_EMAIL=your-email@gmail.com
   GMAIL_APP_PASSWORD=xxxx-xxxx-xxxx-xxxx
   GMAIL_FOLDER_NAME=INBOX

   TELEGRAM_BOT_TOKEN=your_bot_token_here
   TELEGRAM_CHAT_ID_DEFAULT=-1001234567890

   DEFAULT_PAIRS=BTCUSDT,ETHUSDT,ETHBTC,ADAUSDT
   SUPPORTED_TIMEFRAMES=15,60,240,D
   TZ_DISPLAY=Europe/London
   ```

5. **Deploy!** Vercel will give you a URL like: `https://your-project.vercel.app`

---

### **Step 4: Set Up Automated Email Polling**

Since Vercel functions don't run on a schedule, use **GitHub Actions** to poll every 5 minutes:

1. In your GitHub repo, create `.github/workflows/poll-emails.yml`:

```yaml
name: Poll TradingView Emails

on:
  schedule:
    # Run every 5 minutes
    - cron: '*/5 * * * *'
  workflow_dispatch: # Allow manual trigger

jobs:
  poll:
    runs-on: ubuntu-latest
    steps:
      - name: Poll Email Check Endpoint
        run: |
          curl -X GET "https://your-project.vercel.app/api/email_check"
```

2. Replace `your-project.vercel.app` with your actual Vercel URL

3. **Enable GitHub Actions**:
   - Go to repo Settings → Actions → General
   - Enable "Allow all actions"

4. Commit and push this file

---

### **Step 5: Install Pine Script in TradingView**

1. Open TradingView → Pine Editor
2. Copy the contents of `multi_symbol_ema_bounce_alerts.pine`
3. Paste into Pine Editor
4. Click "Add to Chart"
5. The script will show on your chart (any symbol/timeframe works!)

---

### **Step 6: Create TradingView Email Alert**

**CRITICAL**: You only need **ONE alert** for all symbols/timeframes!

1. Right-click on chart → Add Alert
2. **Condition**: Select your indicator → "Any alert() function call"
3. **Alert name**: "EMA Bounce Signals"
4. **Options**:
   - ✅ **Once Per Bar Close** (important!)
   - ✅ **Send email** (CRITICAL - check this box!)
   - Webhook URL: Leave empty (not needed for free account)
5. **Expiration**: Set to never expire
6. Click "Create"

⚠️ **Make sure "Send email" is checked!** This is how signals reach your system.

---

## ✅ Testing Your Setup

### **1. Test Email Polling Manually**

Visit in your browser:
```
https://your-project.vercel.app/api/email_check
```

You should see:
```json
{
  "status": "ok",
  "message": "No new signals found",
  "signals_processed": 0,
  "debug": ["✅ IMAP connection established", "✅ Logged in as your-email@gmail.com", ...]
}
```

### **2. Send Test Email**

Send yourself an email with this exact format:
```
action:ENTRY|symbol:ETHUSDT|tf:60|bar_time:1234567890|entry:3450.12|stop:3400.00|target:3690.36|rr:3.0|signal_id:ETHUSDT_60_1234567890|secret:walid-ema-bounce-2025
```

Then poll again:
```
curl https://your-project.vercel.app/api/email_check
```

You should receive a Telegram message!

### **3. Verify GitHub Action**

1. Go to your repo → Actions tab
2. You should see "Poll TradingView Emails" running every 5 minutes
3. Click on any run to see logs

---

## 📊 What Signals Look Like

When a signal triggers, you'll receive:

```
🚀 **EMA BOUNCE SIGNAL** 🚀

💰 **COIN PAIR**: ETH/USDT
⏰ **TIMEFRAME**: 1h
📅 **Signal Time**: 2025-01-10 14:35 UTC

📈 **TRADE DETAILS**:
🔵 **ENTRY**: $3,450.12
🔴 **STOP LOSS**: $3,400.00
🟢 **TAKE PROFIT**: $3,690.36

📊 **RISK METRICS**:
💸 **Risk**: 1.45% (Entry to Stop)
🎯 **Reward**: 3.0R (3:1 Risk/Reward)

🆔 Signal ID: ETHUSDT_60_1234567890
```

---

## 🔧 Monitoring & Configuration

### **Monitored Symbols**

Currently tracking **4 symbols × 4 timeframes = 16 combinations**:

| Symbol | Timeframes |
|--------|------------|
| BTCUSDT | 15m, 1h, 4h, 1D |
| ETHUSDT | 15m, 1h, 4h, 1D |
| ETHBTC | 15m, 1h, 4h, 1D |
| ADAUSDT | 15m, 1h, 4h, 1D |

### **Adding More Symbols**

Edit `multi_symbol_ema_bounce_alerts.pine` line 35:
```pine
SYMS = array.from("BINANCE:BTCUSDT", "BINANCE:ETHUSDT", "BINANCE:SOLUSDT")
```

Then update the Pine script in TradingView.

### **Changing Timeframes**

Edit line 36:
```pine
TFS = array.from("15", "60", "240", "D")  // 15m, 1h, 4h, 1D
```

---

## 🐛 Troubleshooting

### **No emails arriving?**

1. Check TradingView alert settings - "Send email" must be checked
2. Check your Gmail spam folder
3. Verify the alert hasn't expired
4. Make sure the Pine script is added to any chart

### **Emails arriving but no Telegram messages?**

1. Test the endpoint: `https://your-project.vercel.app/api/email_check`
2. Check Vercel logs for errors
3. Verify your bot token and chat ID are correct
4. Make sure you've sent at least one message to your bot first

### **Duplicate signals?**

This is expected for now. Database persistence is coming soon to prevent duplicates.

### **Gmail authentication failing?**

1. Make sure you're using an **app password**, not your regular password
2. Check that 2-Step Verification is enabled
3. Try generating a new app password

---

## 💡 Tips for Free TradingView Users

1. **One alert covers everything**: The multi-symbol script sends all signals from one alert
2. **Email delay**: Expect 5-10 minute delay (5 min polling + email delivery)
3. **Cost**: Completely free! (Vercel free tier + GitHub Actions free tier)
4. **Reliability**: GitHub Actions are very reliable for scheduled tasks

---

## 🔒 Security Notes

- **Never commit `.env`** to GitHub (it's in .gitignore)
- **Use app passwords** for Gmail, not your main password
- **Regenerate tokens** if accidentally exposed
- The email secret (`walid-ema-bounce-2025`) is just for validation, not security

---

## 📈 Next Steps

Once your setup is working:

1. Monitor for a day to ensure signals are flowing
2. Adjust strategy parameters in Pine script if needed
3. Consider setting up Vercel KV for signal deduplication
4. Add more symbols/timeframes as desired

---

## 🆘 Need Help?

- Check Vercel logs: Vercel Dashboard → Your Project → Logs
- Check GitHub Actions: Your Repo → Actions tab
- Review email_check response: `/api/email_check`
- Open an issue on GitHub

---

**Ready to receive free TradingView signals!** 🚀📧📱
