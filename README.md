# vibeLaunch

A React + Vite demo app for "vibe coders" showing deployment guidance, with Gemini-powered demos (search chat, live voice, image studio).

## Setup
```bash
npm install
cp .env.example .env.local   # set GEMINI_API_KEY
npm run dev
```

## Scripts
- `npm run dev` start the dev server
- `npm run build` production build
- `npm run preview` preview the build

## Security note
`vite.config.ts` inlines `GEMINI_API_KEY` into the client bundle, so use a restricted key or proxy the calls through a backend before deploying publicly.

## License
MIT
