# CareFlow presentation (slide system)

The slide system we built for the 15-minute A2 talk. It is not part of CareFlow Release 1 and has no requirement of its own. It lives in this folder, apart from the app. Instead of screenshots it shows the **real app, live**, in device frames, next to slides written in React.

## Running it

```bash
npm run present        # production build, then the server on http://localhost:3000
```

Open http://localhost:3000/present. **→ / Space / PageDown** next, **← / PageUp** back, **F** full screen, **≡** jump to a step. A presenter remote works, also while a device frame has focus.

`npm run present:pdf` (with the server running) saves every step as one page of `CareFlow-presentation.pdf`.

## How it works

| File | Role |
| --- | --- |
| [src/steps.ts](src/steps.ts) | The script: step 0 (black screen and hook) and 12 numbered steps, each a **slide** or a **live step**. A live step names a moment of the story (minutes from midnight of the night of scenario S2), the personas and pages to show, the text, a hint for what to click, the requirement IDs and an optional alarm tone. |
| [src/Presentation.tsx](src/Presentation.tsx) | The player: navigation, chapter bar, transitions, sound, and the device frames (tablet, phone, desktop). |
| [src/slides.tsx](src/slides.tsx) | The slides. Their content comes from the app's own data: the requirement catalogue (`shared/requirements.ts`), the test results (`shared/verification.ts`) and the NEWS2 functions (`shared/news2.ts`). |
| [src/code.tsx](src/code.tsx) | Cuts code excerpts from the real source file (Vite `?raw` import), so the code slide always matches the repository. |
| [src/present.css](src/present.css) | Layout of the slides and frames, in the app's design tokens. |
| [export-pdf.ts](export-pdf.ts) | PDF handout with Playwright: opens `/present?export` and prints every step. |

What it uses from the app:

- **Story engine** (`server/src/demo/`, demo mode only): `POST /api/demo/goto` sets the ward to any moment of Paul Rochat's night. It replays the story through the real services in one database transaction and then stops the story clock, so nothing changes while the presenter talks. `POST /api/demo/prepare` computes every live step in advance when the presentation opens, so moving to a step takes about a second.
- **Device frames** (`client/src/lib/embed.ts`): each frame is an `<iframe>` named `careflow:<user>:<device>`. In demo mode the app in that frame acts as the named persona without signing in, so Léa's tablet and Dr. Weber's phone can run side by side. The server checks every API call of a frame against that persona's role. The presentation moves a frame to another page with `postMessage`.
- All frames start loading, hidden, on the first step, so a live step only has to switch the page.

The app loads this folder only on `/present` (a lazy import in `client/src/main.tsx`), so it is not in the bundle of the app itself. With `CAREFLOW_DEMO=off` the demo routes and the persona frames are switched off.
