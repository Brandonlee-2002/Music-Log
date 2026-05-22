# AI Music Journal Log

A personal music listening journal powered by the [Anthropic Claude API](https://anthropic.com). Log songs as you listen, rate them, tag your mood — then get AI-generated weekly insights about your taste, streamed in real time.

**Live demo:** open `index.html` in any browser. No build tools, no server, no dependencies.

## Features

- Log listens with song, artist, album, genre, mood, star rating, and personal notes
- Persistent data via `localStorage` — your journal survives page refreshes
- Live stats: songs logged, average rating, top genre, unique artists
- Weekly insights from Claude — four sections streamed in real time:
  - **Taste profile** — a portrait of your musical personality
  - **Patterns & themes** — trends in your listening habits
  - **Artist deep dives** — why certain artists resonate with you
  - **Recommendations** — new music based on your actual taste
- Zero dependencies — pure HTML, CSS, and vanilla JS

## Tech used

- **Anthropic Messages API** (`claude-sonnet-4-20250514`) with SSE streaming
- **Prompt engineering** to produce four structured `##` sections from one API call
- **Vanilla JS** stream reader with live UI updates as tokens arrive
- **localStorage** for client-side persistence (no backend needed)

## Getting started

1. Clone the repo:
   ```bash
   git clone https://github.com/YOUR_USERNAME/music-journal.git
   cd music-journal
   ```

2. Open `index.html` directly in your browser — no server needed.

3. Get an API key at [console.anthropic.com](https://console.anthropic.com) (requires a small credit top-up — $5 lasts hundreds of requests) and paste it into the app (only needed for insights, not for logging).

4. Log a few songs, then click **Weekly insights**.

## Project structure

```
music-journal/
├── index.html   # entire app — HTML, CSS, and JS in one file
└── README.md
```

## How it works

### 1. Data model

Each listen is stored as a JSON object:

```js
{
  id:     1716300000000,   // timestamp used as unique ID
  title:  "Weightless",
  artist: "Marconi Union",
  album:  "Weightless",
  genre:  "Electronic",
  mood:   "Chill",
  rating: 4,
  notes:  "Perfect for deep work",
  date:   "2026-05-21"
}
```

The array of entries is serialized to `localStorage` on every add/delete.

### 2. Structured prompt for consistent output

The prompt instructs Claude to respond with exactly four `##` sections. This lets us reliably split the output into separate UI cards using simple string matching — no JSON parsing needed:

```js
const start = text.indexOf('## Taste Profile');
const end   = text.indexOf('## Patterns & Themes');
const slice = text.slice(start + header.length, end).trim();
```

### 3. Real-time streaming

Instead of waiting for the full response, the app uses the Anthropic streaming API and reads SSE chunks as they arrive:

```js
const response = await fetch('https://api.anthropic.com/v1/messages', {
  body: JSON.stringify({ stream: true, ... })
});

const reader = response.body.getReader();
while (true) {
  const { done, value } = await reader.read();
  if (done) break;
  // each chunk is a "data: {...}" SSE line
  // extract delta.text and append to the growing string
  // re-render all four sections on every chunk
}
```

The UI re-parses and re-renders all four sections on every incoming token, so insights appear word-by-word as Claude generates them.

## Ideas for extending this

- **Spotify integration** — auto-fill song metadata via the Spotify Web API
- **Export** — download your journal as a Markdown or CSV file
- **Flask backend** — move the API key server-side so it's never exposed in the browser
- **Embed player** — link entries to YouTube or Spotify previews
- **Mood chart** — visualize your listening mood over time with a simple D3 chart
- **Monthly reports** — save past insight reports and compare them over time

## Deploy to GitHub Pages

After pushing to GitHub:

1. Go to your repo → **Settings** → **Pages**
2. Set source to **Deploy from a branch** → `main` / `root`
3. Your app will be live at `https://brandonlee-2002.github.io/Music-Log/`

## License

MIT