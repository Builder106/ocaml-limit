# Record dashboard demos

The demo suite records Playwright walkthroughs and converts them to GIFs for the root README. Install FFmpeg and make sure it is on your `PATH`.

From the repository root:

```bash
cd e2e
npm ci
npm run install:browsers
npm run demo
npm run gifs
```

The reporter writes MP4s to `e2e/demo-output/`. The GIF conversion writes to `assets/demos/`.

The recording targets the [hosted dashboard](https://ocaml-lob.vercel.app/) by default. To record against a running local server, run this from `e2e/`.

```bash
DEMO_URL=http://localhost:8080/ npm run demo
```

## Recording options

| Variable | Default | Purpose |
| --- | --- | --- |
| `DEMO` | `1` via `npm run demo` | Enables the demo fixtures |
| `DEMO_URL` | Hosted dashboard | Dashboard URL |
| `DEMO_HOST_RULES` | Unset | Chromium host resolver rules |
| `DEMO_SLOWMO` | `1200` | Pause after each action in milliseconds |
| `DEMO_TYPE_DELAY` | `70` | Delay per typed character in milliseconds |
| `DEMO_TAIL_MS` | `1500` | Time to hold the final frame in milliseconds |
| `DEMO_DWELL_MS` | `1500` | Default pause from `dwellForDemo()` in milliseconds |

## Add a walkthrough

Add one scenario per feature under `demo/features/`. Reuse the step definitions in `steps/` where possible. Record the demo, convert it, and link the GIF from the root README if it belongs there.

Keep both `00-warmup-*` features. The first Playwright recordings can be empty in demo mode, so the reporter discards the warmups before converting the clips.
