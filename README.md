# 🔐 Operation Turing

A Caesar cipher decoding game built for the **DEV.to June Solstice Game Jam 2026**, honoring Alan Turing and the codebreakers of Bletchley Park.

**[▶ Play the game](https://aivietnam-aio-felixdoit.github.io/operation-turing/)**

![License: MIT](https://img.shields.io/badge/license-MIT-green)
![Made with](https://img.shields.io/badge/made%20with-HTML%2FCSS%2FJS-blue)

---

## About

WWII, 1942. Enemy messages are flooding in. You're a codebreaker at Bletchley Park, racing against the clock to decode intercepted Caesar cipher transmissions before time runs out.

This game is an ode to **Alan Turing** — the man who broke the Enigma cipher and laid the foundations of modern computer science. The mechanic itself (finding the right shift to reveal a hidden message) is a small, playable echo of the codebreaking work Turing pioneered.

Built for the jam's **Best Ode to Alan Turing** bonus prize category.

## How to play

1. Click **Start mission**
2. Drag the **shift slider** (0–25) until the decoded text below turns into readable English
3. Click **Submit decode** to lock in your answer
4. Decode all 5 messages before the 60-second timer runs out
5. Stuck? Use **Get hint** for a narrowed shift range (costs 5 points)

## Tech stack

- Pure **HTML / CSS / JavaScript** — no frameworks, no dependencies
- Caesar cipher encode/decode implemented from scratch
- CSS keyframe animations (fade-in, shake on wrong answer, flash on correct decode)
- Deployed via **GitHub Pages**

## Run locally

No build step needed — just open the file:

```bash
git clone https://github.com/AIVIETNAM-AIO-felixdoit/operation-turing.git
cd operation-turing
# open index.html in your browser
```

## License

This project is licensed under the [MIT License](./LICENSE).

---

Built by [Felix](https://github.com/AIVIETNAM-AIO-felixdoit) for the DEV.to June Solstice Game Jam 2026.
