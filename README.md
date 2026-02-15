# Will You Be My Valentine? 💜

A playful and interactive Valentine's Day experience that captures your valentine's choices and sends them to you via Telegram.

## Quick Deploy 🚀

**Fastest way to deploy:** Drag this folder to [Netlify Drop](https://app.netlify.com/drop) and get a shareable link in 30 seconds!

## Features

- ✨ **Interactive Valentine's proposal** with playful "No" button responses
- 📅 **Date selection** - Pick your Valentine's Day date
- 🍽️ **Food preferences** - Multiple cuisine options
- 🍰 **Dessert choices** - Sweet treat selections
- 📱 **Mobile optimized** - Perfect for iPhone with notch & home indicator support
- 💬 **Telegram integration** - Get their choices sent directly to your Telegram
- 💾 **Auto-save** - Selections persist even if they navigate away
- 🔄 **Retry on failure** - Network issues won't spoil the moment

## Preview

User flow: **Proposal** → **Thank you** → **Pick date** → **Choose food** → **Select desserts** → **Choices sent to Telegram** → **Final celebration page**

## Deployment

### Option 1: Netlify Drop (Recommended - Simplest)

1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag the entire `moonshine` folder onto the page
3. Wait 30 seconds for upload
4. Copy the generated URL (something like `random-name.netlify.app`)
5. Share the link with your valentine! 💜

**That's it!** No commands, no configuration, just drag and drop.

### Option 2: GitHub Pages

```bash
# Create a new repository on GitHub (empty, no README)

# From the moonshine directory:
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/valentine.git
git push -u origin main
```

Then in your GitHub repo:
1. Go to **Settings** → **Pages**
2. Under **Source**, select **Deploy from a branch**
3. Select **main** branch and **/ (root)** directory
4. Click **Save**
5. Your site will be at: `https://YOUR_USERNAME.github.io/valentine/`

## Telegram Setup

Before deploying, you need to configure the Telegram bot to receive your valentine's choices.

### Step 1: Create a Telegram Bot

1. Open Telegram and search for **@BotFather**
2. Send the message: `/newbot`
3. Follow the prompts to name your bot
4. Copy the **bot token** (looks like: `123456789:ABCdefGHIjklMNOpqrsTUVwxyz`)

### Step 2: Get Your Chat ID

1. Send a message to your new bot (any message: "hello", "test", etc.)
2. Visit this URL in your browser (replace `<YOUR_BOT_TOKEN>`):
   ```
   https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getUpdates
   ```
3. Look for `"chat":{"id":123456789}` - that number is your chat ID

### Step 3: Add Your Credentials

Open `dessert.html` and find these lines (around line 102-103):

```javascript
const BOT_TOKEN = 'YOUR_BOT_TOKEN_HERE';
const CHAT_ID = 'YOUR_CHAT_ID_HERE';
```

Replace them with your actual values:

```javascript
const BOT_TOKEN = '123456789:ABCdefGHIjklMNOpqrsTUVwxyz';
const CHAT_ID = '123456789';
```

### Step 4: Deploy and Share!

After deploying via Netlify Drop or GitHub Pages, share the link with your valentine. When they complete the flow, you'll receive a message like:

```
🌹 Valentine's Choices! 🌹

📅 Date: 2025-02-14
🍽️ Food: Korean, Japanese
🍰 Dessert: Gelato, Yochi
```

## Troubleshooting

### Telegram not sending messages?

**Check the browser console:**
1. Right-click → Inspect → Console tab
2. Go through the flow and click "Continue UwU"
3. Look for error messages

**Common errors:**

- **401 Unauthorized** → Bot token is incorrect or expired
- **400 Bad Request: chat not found** →
  - You haven't started a conversation with your bot (send it a message!)
  - Chat ID is wrong
- **Network error** → Check internet connection

### Getting "Failed - Try Again"?

- Check internet connection
- Verify bot token hasn't expired
- Check Telegram isn't blocked in your region
- Try again - the button re-enables for retry

### Selections not saving?

- Make sure you're not in private/incognito browsing mode
- Try clearing browser cache
- Check console for localStorage errors

### No message received?

- Verify you replaced `YOUR_BOT_TOKEN_HERE` and `YOUR_CHAT_ID_HERE` with actual values
- Make sure you've sent a message to your bot first
- Double-check the chat ID is correct (numbers only, no quotes)

## Technology

- HTML5
- CSS3 (with mobile-first responsive design)
- Vanilla JavaScript
- Telegram Bot API
- localStorage API for data persistence
- Tailwind CSS (via CDN)

## File Structure

```
moonshine/
├── index.html          # Main proposal page
├── thankyou.html       # Celebration page
├── date.html           # Date picker
├── food.html           # Food selection
├── dessert.html        # Dessert selection (with Telegram integration)
├── lastpage.html       # Final thank you page
├── css/                # Stylesheets
├── food/               # Food images
├── activities/         # Activity images
├── README.md           # This file
└── (assets)            # Images and audio
```

## Privacy & Data

All data is stored locally in the user's browser using localStorage and sent directly to your Telegram bot. No servers, no databases, no third-party tracking. Completely private and secure.

## License

Feel free to use this for your Valentine's Day proposals! 🌹

---

Made with 💜 for Valentine's Day
