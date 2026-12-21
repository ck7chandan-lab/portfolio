# TinyTalk

A small voice helper for parents. Tap the mic, ask a parenting question or ask for a bedtime story, and it answers out loud.

- Speech to text: browser Web Speech API (Chrome / Edge)
- AI: Google Gemini API (streaming)
- Text to speech: browser speechSynthesis
- Works in English and Hindi

## Latency work

The app logs, for every question, the time from recognised speech to:
1. the first text from the model,
2. the first audio played,
3. the full answer.

There are two modes so you can compare:
- **Wait for full**: get the whole answer, then speak it.
- **Streaming**: stream the answer and speak each sentence as soon as it is complete.

## Run

Open `index.html` in Chrome, paste a Gemini API key (free from aistudio.google.com) and tap the mic. The key is kept only in your browser.

Deploy: drag this folder into Vercel, or `npx vercel`.
