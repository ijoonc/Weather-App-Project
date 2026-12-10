# Weather App

A small weather web app from 2023, built with Next.js, React, TypeScript and Tailwind CSS.

Enter a location and click **Add**. Repeat to add another location.

It started from a Next.js starter template.

## Run locally

You need Node.js and npm.

Before starting or building the app, create `.env.local` in the project root with `NEXT_PUBLIC_OPENWEATHER_API_KEY=your_key_here`. Replace `your_key_here` with your own OpenWeatherMap API key. Anyone using the app can see that key.

```
npm install
npm run dev
```

Then open the localhost address that `npm run dev` prints.

Other scripts: `npm run build`, `npm run start`, `npm run lint`.
