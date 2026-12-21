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

Settings you can compare:
- **Wait for full**: get the whole answer, then speak it (first version).
- **Streaming**: stream the answer over SSE and speak each sentence as soon as it is complete.
- **Skip model thinking**: Gemini 2.5 Flash "thinks" before it answers by default; `thinkingBudget: 0` turns that off for faster first words.

**Run comparison** asks the same question 9 times, rotating through: wait + thinking (v1), wait without thinking, streaming without thinking, and shows the average time to first audio for each.

Other details: Hindi answers come back in Devanagari and are read with a Hindi voice when the browser has one; a new question cancels the one still loading; you can type instead of speaking; the API key is sent in a header, not in the URL.

## Run

Open `index.html` in Chrome, paste a Gemini API key (free from aistudio.google.com) and tap the mic. The key is kept only in your browser.

Deploy: drag this folder into Vercel, or `npx vercel`.
