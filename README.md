# Captain Zoom's Brainy Blast-Off! 🚀

A funny, fact-packed quiz for curious kids aged 9 to 11. Captain Zoom flies her brain-powered rocket across the galaxy, and every right answer fills up the fuel tank!

- **60 multiple-choice questions** across 7 themed rounds
- Each question has 1 correct answer, 2 believable ones and 1 joke answer (except History of India, which has 4 real options) (like "Planet Ketchup 🍅" or "invisible gnomes pulling on strings 🧙")
- A **"Did you know?"** fact after every answer
- Kind, encouraging feedback for right *and* wrong answers, so nobody feels bad
- One ⭐ **Super Silly Bonus** question worth double points
- **A timer for each question** (30 seconds by default), shown as a shrinking fuel bar that turns orange and ticks in the last 5 seconds. If time runs out, kids get a kind message, the answer and the fun fact (no points for that one). Choose Off, 20s, 30s or 45s on the home screen.
- **Sound effects**: a cheerful ding for right answers, a gentle "wah-wahh" for wrong ones, a cartoon boing for joke answers, and fanfares for the bonus and round ends. Tap 🔊 to turn sound off.
- Confetti, colourful buttons, and it works on phones, tablets and computers

## The rounds

| Round | Subject | Questions |
|---|---|---|
| 🧠 Brain Blasters | Science | 9 |
| ⏳ Time-Machine Mayhem | History | 8 |
| 🌍 Globe Gobblers | Geography | 8 |
| 🥷 Number Ninjas | Maths | 8 |
| 🦒 Weird Animals | Animals | 9 |
| 🇮🇳 History of India | Indian history, from the Indus Valley to the Constitution (a serious round: 4 real options, no joke answers, calmer feedback) | 10 |
| 🎁 Mystery Mix | General knowledge, plus the Super Silly Bonus | 8 |

## Score guide

Each right answer is worth 1 point, and the bonus is worth 2, so the top score is **61**. The score bands are 80%, 60%, 40% and 20% of the top score, so they adjust automatically if you add questions.

| Points | Title |
|---|---|
| 49–61 | 🦄 Genius Unicorn |
| 37–48 | 🚀 Rocket Brain |
| 25–36 | 🐨 Clever Koala |
| 13–24 | 🐧 Curious Penguin |
| 0–12 | 🌱 Brave Explorer |

## How to play

Open `index.html` in a web browser. There's nothing to install.

To play it online, turn on GitHub Pages for this repository (**Settings → Pages**, deploy from the `main` branch, root folder). After a minute it is live at `https://mayank-gokarna.github.io/10yrs-kids-quiz/`.

- Tap a round on the home screen to jump straight into it, or press Blast Off to play from the start
- After each round, a "Round complete!" screen shows your stars and lets you pick the next round
- Tap an answer, or press A to D (or 1 to 4) on a keyboard
- Answer options are shuffled every game, so playing again is a fresh challenge
- Progress is saved in the browser, so you can pause and carry on later
- Your best score is remembered on your device

## Changing the questions

All questions live in `questions.js`. Each one looks like this:

```js
{ round: "animals",
  q: "How many hearts does an octopus have? 🐙",
  o: ["3", "1", "2", "Enough to fall in love eight times 💘"],  // correct answer first, joke answer last
  e: "An octopus has blue blood! ..." }                         // the "Did you know?" fact
```

Write the correct answer first; the page shuffles the options. Add `bonus: true` to make a question worth double points. In `ROUNDS`, `serious: true` marks a round with no joke answers: all four options are treated as real choices, and the feedback is calmer.
