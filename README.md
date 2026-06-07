# 🎮 Mega Lakes Adventure

A **90s arcade-style endless runner** built with vanilla HTML5 Canvas and JavaScript — no frameworks, no build step, fully self-contained in a single `index.html`.

## Play

👉 **[Play Now](https://your-project.vercel.app)** ← update this after deploying

## Characters

| Character | Attack | Jump Height | Style |
|-----------|--------|-------------|-------|
| **Panther** | Claw slash (80px) | High | Dark jungle night |
| **Wildcat** | Claw slash (100px) | Very high | Savanna sunset |
| **Nova** | Spear thrust (180px) | High | Space station |
| **Arrow** | Energy arrow (250px) | Medium | Archery range |

## How to Play

| Action | Keyboard | Mobile |
|--------|----------|--------|
| Jump | `Space` / `↑` | Tap JUMP button |
| Attack | `K` / `X` | Tap ATTACK button |
| Pause | `Esc` / `P` | Tap `II` button |

- **Jump** over ground obstacles to collect coins
- **Attack** air obstacles to destroy them and collect coins
- Coins boost your speed — the more you collect, the faster it gets!
- 3 lives per run; game ends when all lives are lost

## Features

- 4 playable characters with unique spritesheet animations
- 4 parallax-scrolling 90s arcade backgrounds
- Score-based progressive difficulty
- Web Audio API 8-bit sound effects
- CRT scanline + vignette effect
- High score saved in `localStorage`
- Mobile-optimised with on-screen touch controls
- Portrait-mode warning for best landscape experience

## Tech

- Pure HTML5 Canvas (no game engine)
- Vanilla JavaScript — zero dependencies
- Single self-contained `.html` file (~940KB including all sprites as embedded JPEG)
- Deployed as a static site on Vercel

## Development

No build step required. Just open `index.html` in any modern browser.

```bash
git clone https://github.com/YOUR_USERNAME/mega-lakes-adventure.git
cd mega-lakes-adventure
open index.html   # macOS
# or double-click index.html in your file explorer
```

## License

MIT
