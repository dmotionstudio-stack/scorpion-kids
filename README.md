# Bloomly Kid

A safe, offline AI helper for children aged about 8 to 10. **Bloom**, a friendly
face, helps with questions, homework, stories, quizzes, maths, spelling and
pictures, all on your own computer: no account, no cloud, no ads, and nothing
about your child leaves the machine.

This is [Scorpion](docs/SCORPION.md), the offline AI assistant and agent, with
**Kids mode** built in. A grown-up turns it on behind a PIN, and Scorpion then
opens on a kids screen instead of the grown-up app.

<p align="center">
  <img src="docs/images/kids-screen.png" alt="The kids screen: Bloom greets Mia by name, seven big tiles (Ask me, Homework, Stories, Quiz, Maths, Spelling, Pictures), a maths question with hint buttons, a microphone button and a text box. Badges show Safe mode, 60 minutes left today and that it works without the internet." width="820">
</p>

## What a child can do

| Tile | What happens |
|---|---|
| **Ask me** | Ask anything. Short, warm answers in simple words, ending with a question to keep curiosity going. |
| **Homework** | A coach, not an answer machine: hints and questions, one small step at a time, praise for effort. |
| **Stories** | A story written together, a few sentences at a time, with the child choosing what happens next. Exciting but gentle. |
| **Quiz** | Three questions a round on a topic the child picks, points for right answers and a star for 3 out of 3. |
| **Maths** | Eight levels, from adding to 20 up to fractions, word problems and bigger sums. |
| **Spelling** | Four levels of words, said aloud with a clue and a sentence with a gap. |
| **Pictures** | Describe a picture and Bloom paints it, with **Make another** for a new version of the same idea. |

The screen is built for small fingers and voice: big tiles, a large microphone
button, tappable suggestion chips, and replies read aloud. It shows a **Safe
mode** badge, the minutes left today, and that it works without the internet.

### Maths and Spelling

Questions are made, and answers checked, by code, never by the AI model, so a
right answer is never marked wrong. The level follows the child: three right in
a row (and four of the last five) moves up, a rough patch moves down. **Nothing
is timed**, so trying is rewarded, not speed. A wrong answer gets a hint that
names the mistake ("that's what you get by adding", "two letters are swapped"),
one retry, then the answer and why.

### Pictures

Pictures are painted on your computer by LCM Dreamshaper v7 (MIT), a Stable
Diffusion 1.5 model that makes a 512×512 picture in 4 steps. A grown-up installs
it once in **Grown-ups → Pictures** (about 4.1 GB, resumed if interrupted). It
runs on the processor, so expect about half a minute a picture. Requests with
unsuitable words are refused before anything is painted, and every picture is
checked with CLIP before it is shown; one that looks violent, scary or adult is
thrown away.

## For grown-ups

1. Open **Settings → General → Kids mode**. Type the child's first name, pick the
   age level (8 to 10) and the time each day.
2. Type your PIN (or choose one, 4 to 8 digits) and click **Turn on Kids mode**.
   Scorpion reloads into the kids screen and opens there from then on.
3. **Grown-ups** (top right) opens the parent zone with the PIN, or with your
   face if face recognition knows you as the owner. There you can change the
   name, age and daily time, give 15 more minutes today, see the child's
   **learning progress** (level, stars, accuracy and topics that need practice),
   install the picture maker and see the pictures made, read the child's **chat
   history**, clear what Bloom remembers, and **turn off Kids mode**. The parent
   zone closes by itself after 15 minutes.

When the day's time runs out, the screen says "see you tomorrow" and new
messages are refused until the next day. Time counts only while the kids screen
is on screen and someone is using the computer.

## How it is kept safe

The limits are kept by the main process (`src/main/kids.js`), not by the screen,
so they hold even if the page misbehaves:

- **Tools.** A child's chat is offered only the calculator and its own memory.
  No shell, files, running code, web search, computer control, helper agents,
  skills, MCP or browser tools. Anything not on the list is off, including tools
  added later.
- **Model.** It runs on the local model, or a server on your own network, never a
  cloud service.
- **Nothing of yours.** A child's chat gets none of your instructions,
  personality, documents, past chats or memories.
- **Memory.** Kept apart in its own file, holding only a first name and
  interests. Addresses, schools, phone numbers, passwords and the like are
  never saved.
- **Personal details.** Bloom never asks for them, doesn't repeat them if the
  child shares them, and points the child to a trusted grown-up.
- **Everything else waits.** Scheduled agents, check-ins, dreaming and Telegram
  pause while Kids mode is on, and grown-up settings, models, files, connections
  and the PIN refuse to change until the parent zone is open.
- **Apart from your chats.** The child's chats don't appear in your chat list,
  recall or memory; you read them in Grown-ups.

### What this is not

This is a careful design, not a certified product. No child-safety, legal or
educator review has been done, a language model can still say something odd, and
the picture checker is a safeguard, not a guarantee. **Keep a grown-up close**,
especially at first, and read the chat history in Grown-ups now and then. The
word lists and thresholds are plain code: `src/main/picture-core.js` and
`src/main/pictures.js` for pictures, `src/main/persona.js` for Bloom's rules.

## Run it

Requirements: Node.js 20+ and a chat model (a `.gguf` file; a small instruction
model of about 4 billion parameters works well on a normal laptop).

```bash
npm install
npm start
```

In Scorpion, open **Models** and download a model or import a `.gguf`. Voice
(listening and reading aloud) is an optional download in Settings → General →
Voice. Then turn on Kids mode as above.

```bash
npm test
```

The tests cover the tool gating, the time limit, the child's memory filter, the
maths and spelling engine, and the picture code (333 pass).

## Where things are

| Path | What |
|---|---|
| `src/main/kids.js` | Kids mode's rules: tool list, limits, time counting, memory filter, history |
| `src/main/persona.js` | Bloom's prompt: homework, stories, quiz and safety rules |
| `src/main/practice.js` | Maths and Spelling: questions, answer checking, levels, hints |
| `src/main/pictures.js`, `picture-core.js` | The picture maker and its checks |
| `src/renderer/kids.js`, `kids.css` | The kids screen and the parent zone |
| `src/renderer/settings-kids.js` | The Kids mode section of Settings |
| `test/kids.test.js`, `practice.test.js`, `pictures.test.js` | Tests |

The rest is Scorpion itself: the app, voice, face lock and more. Its full
README is [docs/SCORPION.md](docs/SCORPION.md).

## License

Apache-2.0, as Scorpion. The picture model, LCM Dreamshaper v7, is MIT-licensed
and is downloaded on first use, not included.
