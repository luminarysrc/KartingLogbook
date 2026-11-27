# Karting Logbook

A Telegram Mini App for keeping a karting logbook: every session's lap time, tyre pressures and
chassis setup in one place, so you can see what worked and go back to it.

**Open in Telegram:** [@kartingLogbookBot](https://t.me/kartingLogbookBot/kartinglogbook)
(or in a browser at https://project-cg9zj.vercel.app, without cloud sync)

## Features

- **Log a session:** name, best lap time, cold/hot pressures for all four tyres, heat cycles, tyre batch.
- **Full chassis setup:** front track, caster, camber, toe, Ackermann, ride height, torsion bars, hubs,
  floor-pan tension; rear track, axle stiffness, ride height, seat stays and position, third bearing.
  Plus free-form notes.
- **History** of every session, newest first, with delete.
- **Saved setups:** unique setups collected from your sessions. Start a new session pre-filled with the
  last one.
- **Synced through Telegram:** data lives in Telegram CloudStorage, so it follows your account across
  devices. Large logbooks are split into chunks to fit CloudStorage's 4 KB-per-key limit. Opened outside
  Telegram, it falls back to the browser's localStorage.

The interface is in Russian.

## Stack

Plain HTML, CSS and JavaScript: no framework, no build step. Uses the
[Telegram Web Apps API](https://core.telegram.org/bots/webapps). Hosted on Vercel.

## Run it

- **Locally:** serve the folder with any static server (for example `python3 -m http.server`) and open it
  in a browser. Data is then kept in localStorage.
- **As a Telegram Mini App:** deploy the folder to any static host, then in
  [@BotFather](https://t.me/BotFather) create a bot and set its Mini App / menu button URL to your
  deployment.
