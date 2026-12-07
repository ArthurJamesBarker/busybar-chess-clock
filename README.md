# Chess Clock

A two-player chess clock for BUSY Bar. White's time is on the left and
Black's is on the right, on both the front and the back screen.

## Screenshots

![Paused at the start](screenshots/1@8x.png)
![Black to move](screenshots/2@8x.png)
![Under thirty seconds](screenshots/3@8x.png)
![Black ran out of time](screenshots/4@8x.png)

## Features

- Two clocks: the player to move is bright and the other is dimmed.
- Minutes per player and an increment added after each move.
- A clock turns red under thirty seconds.
- At zero the clock flashes `00:00`, the status light blinks red, and the
  back screen shows who won.
- Works offline.

## How to play

1. Set **Minutes** and **Increment** in the app settings.
2. Open **Chess Clock**. The clocks start paused.
3. Press **Start** to begin White's turn. After each move, press **Start**
   again to pass the turn.
4. Press **OK** to pause or resume.
5. When a clock runs out, press **Start** for a new game.
6. Press **Back** to leave.

## Settings

| Setting | Default | Range |
| --- | --- | --- |
| Minutes | 5 | 1–180 |
| Increment (seconds) | 0 | 0–180 |

## License

MIT. See [LICENSE](LICENSE).

## Build and install

Requires Node.js and a BUSY Bar connected over USB.

```sh
npm install
npm run build
npm run app:install
npm run app:run
```
