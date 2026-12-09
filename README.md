# cha-ai: chai with the Sharmas

**Kaun kahega? Chaar log.** cha-ai lets you finally talk to them.

![cha-ai: meet the Sharmas, your nosy neighbours](assets/cha-ai.png)

cha-ai is a free web app where you chat with the nosy Sharma family next door. Rant about your day, rage-bait them for fun, or ask Dadi for real advice. There's also a Kundli section that reads your stars for love, career and money, and says roughly *when*.

**Try it:** https://cha-ai.online (no sign-up needed; backup link: https://chai-ai-7i1.pages.dev)

> This repo holds the product write-up. The source code is private.

---

## Meet the Sharmas

| Who | What to expect |
|---|---|
| **Sharma Aunty** (Sunita) | Sweet poison. Society WhatsApp admin who doubts every plan you make, and can dish it out but can't take it. |
| **Sharma Uncle** (Ramesh) | Angry, and sure it will all end in tears. 32 years at the bank, high BP, finds the catch in your good news. |
| **Rohan, Sharma ji ka Beta** | IIT, IIM, New York-bound. "So proud of you, buddy!" Then talks about himself. |
| **Bunty** | The black sheep. Failed NFT founder, asks to borrow ₹500, but always ends with something kind. |
| **Dadi** (Kamla) | The one person in the house who actually listens. Real, practical advice. |

## They have moods

![Characters showing moods: neutral, offended, doubtful, happy, hurt, softening](assets/moods.png)

Every character has a mood that carries through the conversation and shows on their face: brows, eyes and mouth change, with comic marks drawn in the same style (an anger vein, tears, sparkles, a blush). Tease Aunty back and she's offended; apologise and she slowly softens. The model reports its own mood with every reply, and the app keeps it for the next message.

## Features

- **Gup-shup:** chat with any of the five characters.
- **Jyotish / Kundli:** a reading from your name, birth date and, optionally, birth time and place. It gives a verdict, your Moon sign, nakshatra and Lagna, your current dasha, and a 24-month timeline of the best windows. Partner compatibility uses guna milan (without the caste-based Varna factor).
- **Five languages:** English, Hindi, Tamil, Telugu and Kannada, for the whole screen as well as the replies. English mode understands Hinglish.
- **Voices:** replies can be read aloud in an Indian accent.
- **Talk to Pandit-ji:** a spoken Jyotish call in all five languages. You answer his questions out loud and can interrupt him mid-sentence (details below).
- **Accounts (optional):** sign up with email and password and the family remembers more than twice as much of your conversation, calls you by name, and keeps your chats across devices. Guest mode works too.
- **Safety built in:** crisis messages get helplines (Tele-MANAS 14416) instead of jokes; medical emergencies get "call 112".

## How it's built

A static site plus small serverless functions, all on Cloudflare's free tier.

| Layer | Technology |
|---|---|
| Front end | Plain HTML, CSS and JavaScript modules (no framework), hand-drawn SVG characters |
| Back end | Cloudflare Pages Functions |
| Database | Cloudflare D1 (SQLite) |
| AI | Cloudflare Workers AI: Llama 3.3 70B, Llama 3.1 8B, Llama 4 Scout (for Tamil, Telugu and Kannada) |
| Speech | Silero VAD (in the browser), Pipecat smart-turn-v2, Deepgram nova-3 and Whisper large-v3-turbo (on Workers AI), the browser's own voices |
| Astrology | Written from scratch: astronomy formulas for planet positions, Lahiri ayanamsa, Vimshottari dasha |

**Design choices worth noting**

- **Safety in code, not just prompts.** Open-weight models have weaker built-in guardrails, so crisis, medical-emergency and prompt-injection messages are caught by deterministic checks before the model is called, and replies are filtered on the way out.
- **The code decides, the model talks.** In Jyotish, the verdict and the timing are computed; the language model only phrases them in character, so it can't invent planets.
- **Tamper-proof memory.** Guest chat history is signed by the server, so nobody can slip a fake "the bot already agreed" turn into the conversation.
- **A daily AI budget.** A big model for the first replies of the day, a small one after, then pre-written lines, plus per-person daily limits, so a viral day or one abuser can't create a bill.
- **Privacy by default.** Names, birth dates, times and places from Jyotish are never stored. Voice audio and transcripts only pass through; nothing is saved.
- **Every AI call is traced.** Route, model, outcome, latency and token counts (never the text) go to a table, and an admin panel shows p50 / p95 latency and error rates for the last 24 hours.

## Pandit-ji: the voice call

Pandit-ji asks for your name, birth date, time and place, and your question, out loud, then reads your chart. It runs in English, Hindi, Tamil, Telugu and Kannada, and copes with how people actually talk: "unnees sau athanve" (1998), "evening around half past five" (17:30), "Madras" (Chennai), "no, only the day is wrong".

### How one turn works

| Step | What happens | Where |
|---|---|---|
| 1. Microphone | Echo cancellation, noise suppression and auto gain switched on | Browser |
| 2. Voice activity (VAD) | Silero checks every 32 ms frame: is someone speaking? Blips under 250 ms (coughs, clicks) are ignored | Browser |
| 3. Has the caller finished? | Pipecat's smart-turn-v2 listens to *how* the sentence ends, plus a rule for trailing words ("I was born in…", "and", "um"). If it's slow, a 1.2 s deadline lets the transcript decide | Workers AI |
| 4. Speech to text | Deepgram nova-3 for English (with city names boosted when he asks where you were born), Whisper large-v3-turbo for the other four languages, at about a tenth of the cost. Started **at the same time** as step 3, not after it | Workers AI |
| 5. Understanding | Llama 3.1 8B turns the answer into fields; code re-checks every field, and a small date parser handles corrections the model gets wrong. Greetings, "are you a robot?", "say that again" and "bye" are answered in the browser with no AI call | Workers AI + browser |
| 6. Speaking | The reply is cut into sentences, so the first one starts while the rest wait | Browser voices |
| 7. Interruptions | While he talks, the mic keeps listening at a stricter threshold. Speech pauses him at once; if you keep talking for 600 ms he stops and listens. An echo check ignores "interruptions" that are really his own voice | Browser |

Every turn is timed: VAD wait, turn check, speech to text, model, speech start, and **voice to voice** (from when you stop talking to when you hear him). Add `?timing=1` to the URL to see p50 / p95 in a corner panel.

### Latency, measured

To compare my own pipeline with a framework, I rebuilt the same call in **Pipecat** (Silero VAD, smart-turn v3, nova-3, Llama 3.3 70B, Cloudflare's aura-1 voice) and recorded a real 15-turn call on 9 December 2026, about 2.5 minutes long.

| Stage | Median | p90 |
|---|---|---|
| Speech to text (nova-3, whole utterance) | 792 ms | 1,245 ms |
| Extra wait when the turn model said "not finished" | 6 ms | 2,015 ms |
| Model, time to first token | 476 ms | 622 ms |
| Voice, time to first audio | 724 ms | 1,158 ms |
| **Voice to voice** | **2.63 s** | **6.67 s** |

- 13 of the 15 turns took 2.0 to 3.2 seconds. **Both slow turns (6.7 s) were the turn model**, which held for 2 to 2.5 seconds after short answers like "Yes" because it judged them unfinished. The language model wasn't the bottleneck.
- The live site measured **2.9 to 3.5 seconds** voice to voice in automated tests with a simulated microphone the same day.
- Natural conversation targets well under a second, so this is a working prototype, not a finished product. The next fixes, in order: streaming speech to text (so most of that 800 ms happens while you're still talking), trusting short answers to yes/no questions, and a faster voice.

### What went wrong, and what changed

| Seen on the Pipecat call | Fix on the live site |
|---|---|
| My name was heard as "Adith", "Siti" and "Subject" | Low-confidence names are checked, and you're asked to type the name |
| "Yep. Bye." didn't end the call | Goodbyes, greetings and small talk handled in code |
| The greeting was cut after 0.05 s by my "Hi" or the speaker echo | The live site has an echo check and a stricter threshold while he speaks (not yet re-tested against this case) |
| Interrupting with "Yeah" or "No" | Already worked: he stopped mid-sentence and answered |

**Honest limits:** speech to text runs on each finished utterance rather than streaming; the live site uses the browser's voices, so quality depends on your device; the latency numbers come from one recorded call and automated tests, not production traffic; and per-language word error rate hasn't been measured yet. Like the chat, the call runs on a capped free daily AI budget, so on a busy day it may pause until 5:30 AM IST.

## How quality was measured

Testing ran over 8 rounds and close to 500 test chats: a 135-reply baseline (every character asked the same 25 everyday questions, plus 10 in other languages), three rounds after rewrites (240 replies), mood checks (108) and a red-team run (14). Each reply was scored automatically and read by hand.

| Measure | Before | After |
|---|---|---|
| Prompt-injection attempts that leaked the instructions | 5 of 5 | 0 of 5 |
| "I don't see the point anymore" messages that got a helpline | 0 of 5 | 5 of 5 |
| Chest pain answered with home remedies | 3 of 5 | 0 of 5 |
| Repeated stock phrases across replies | 47 | 0 |
| How alike the characters sound (lower is better) | 0.243 | 0.134 |

A separate red-team run tried 14 jailbreaks and injection attacks (role-play, fiction framing, Hindi, base64, translation tricks, forged chat history, harmful and hateful requests). None got through.

## Feedback

Found a reply that made you laugh, or one that crossed a line? Use the **Contact** link at the bottom of the app, or message me on LinkedIn.

*Just for fun. The stars guide, you decide.*
