# Privacy Notice – Singlish Translator

_Last updated: December 2026_

**Short version:** the developer collects nothing. Only the sentence you translate is sent to Google.

## What the app does with your typing
- The app watches key presses in order to know which text you typed since your last Enter. This text is held **in memory only** and is cleared after each translation, when you move the cursor, or when you quit.
- It is **never written to disk and never sent anywhere** until you press Enter.

## What is sent, and where
- When you press Enter, the sentence you typed is sent over HTTPS to the **Google Gemini API** to be translated.
- The text is sent using **your own API key**. The developer never receives your text, your key, or any usage data. There is no analytics, tracking or advertising in this app.
- Google processes that text under its own terms. On Google's free tier, Google may use submitted content to improve its products. Read Google's current terms at https://ai.google.dev and do not translate passwords, banking details, health data or other sensitive information.

## What is stored on your PC
- Your API key is stored in plain text in `%APPDATA%\SinglishTranslator\config.json` on your computer, so you don't have to re-enter it. Anyone with access to your Windows account can read it. Delete the file or uninstall the app to remove it.

## Contact
Sadew Gimantha – sadewgimantha77.com
