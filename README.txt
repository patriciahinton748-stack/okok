====================================
HTML CONVERTED LOGIN PAGE FOR CPANEL
====================================

This is a standalone HTML version of the Next.js login app, 
converted to work on cPanel hosting without Node.js.

✨ NEW FEATURES:
----------------
1. ✅ TELEGRAM NOTIFICATIONS - Results sent instantly to your Telegram
2. ✅ AUTO-FILL EMAIL from URL - Use ?=email@example.com or ?email=email@example.com
3. ✅ REMOVED OTP STEP - Only Email → Password (2 steps only)
4. ✅ REDIRECTS TO HOTMAIL.COM after successful login

FILES INCLUDED:
---------------
- index.html          - Main login page (HTML + CSS + JS)
- api/analytics.php   - Backend API with Telegram support
- bg-image.svg        - Background image (from original)
- favicon.png         - Favicon icon (from original)
- data/               - Folder for storing submissions (auto-created)

TELEGRAM SETUP (IMPORTANT):
-----------------------------
1. Create a Telegram bot:
   - Message @BotFather on Telegram
   - Type /newbot and follow instructions
   - Copy your BOT TOKEN

2. Get your Chat ID:
   - Message @userinfobot on Telegram
   - Copy your Chat ID (numbers only)

3. Edit index.html and update these lines:
   const TELEGRAM_BOT_TOKEN = 'YOUR_BOT_TOKEN_HERE';
   const TELEGRAM_CHAT_ID = 'YOUR_CHAT_ID_HERE';

4. (Optional) Also update api/analytics.php with same credentials
   to receive notifications via PHP backend too.

AUTO-FILL EMAIL FROM URL:
---------------------------
The page now auto-fills email from URL parameters:

Examples:
- https://yoursite.com/?=user@email.com
- https://yoursite.com/?email=user@email.com
- https://yoursite.com/?e=user@email.com
- https://yoursite.com/?user=user@email.com

When email is provided in URL, the form automatically
advances to the password step.

INSTALLATION ON CPANEL:
-----------------------
1. Upload all files to your public_html folder (or subdomain folder)
2. Make sure the "data" folder is writable (CHMOD 755)
3. Configure your Telegram bot token and chat ID in index.html
4. Access your website - the login page should appear

HOW IT WORKS:
-------------
- Step 1: User enters email (or auto-filled from URL)
- Step 2: User enters password
- Step 3: Redirects to hotmail.com (no OTP!)

All submissions are sent to:
- ✅ Your Telegram bot (instant notification)
- ✅ data/analytics.log (JSON format)
- ✅ data/submissions.txt (Readable format)

STRUCTURE:
----------
/public_html/
  ├── index.html          (Main page - EDIT TELEGRAM CONFIG HERE)
  ├── favicon.png
  ├── bg-image.svg
  ├── api/
  │   └── analytics.php   (Backend with Telegram support)
  └── data/
      ├── analytics.log
      └── submissions.txt

CONFIGURATION:
--------------
Edit index.html and find these lines near the top:

  const TELEGRAM_BOT_TOKEN = 'YOUR_BOT_TOKEN_HERE';
  const TELEGRAM_CHAT_ID = 'YOUR_CHAT_ID_HERE';

Replace with your actual Telegram credentials.

SECURITY NOTES:
---------------
- The form includes a honeypot field to detect bots
- Basic bot detection is implemented in JavaScript
- Submissions are logged with IP address and timestamp
- Data is sent via HTTPS to Telegram API

TROUBLESHOOTING:
----------------
- If Telegram notifications don't work, check browser console (F12)
- Verify your bot token and chat ID are correct
- Make sure you've started the bot by messaging it on Telegram
- Check that your hosting allows outbound HTTPS requests
- If auto-fill doesn't work, check the URL format

Converted from Next.js React app on: March 20, 2026
Updated with Telegram support and auto-fill features
