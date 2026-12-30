# Dragon Shooter (dragon-shooter)

A challenging vertical shooter for ages 8 and up: take down dragons stage by stage, each ending with a boss.

*[日本語の README](README.md)*

▶ [Play](https://ankardo.com/play/dragon-shooter/) (phone in portrait or PC; free, with no ads or sign-up; in Japanese)

<img src="https://ankardo.com/screenshots/dragon-shooter/03.png" width="280" alt="Dragon Shooter">

## How to play

- Press and drag to move your ship; it fires on its own
- Pick up items from enemies to make your shots stronger or add more of them
- Use a bomb with the button at the bottom right
- If you run out of hearts, you start again from stage 1

## Development

Written in TypeScript with PixiJS. You need Node.js 22 or later.

```bash
npm ci
npm run dev     # development server
npm run build   # type check and build
```

| Path | Contents |
|---|---|
| `public/assets/levels/` | Stage data |
| `src/entities/`・`src/strategies/` | Enemies, bosses, and shots, and how they move |
| `src/managers/` | Spawning, collisions, input, and sound |
| `src/core/`・`src/ui/` | The base of the screen, and the score display |

GitHub Actions publishes a preview when changes are merged to `develop`, and the live version when they are merged to `main`.

## Documentation (in Japanese)

- [`CLAUDE.md`](CLAUDE.md): enemy types, how to build stages, and the rules Claude follows
