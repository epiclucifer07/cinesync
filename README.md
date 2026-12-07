# CineSync

![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=111827)
![TypeScript](https://img.shields.io/badge/TypeScript-7-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white)

CineSync is a dark streaming-interface prototype built with React, TypeScript, and Vite. It explores media browsing, watch-party interactions, and local profile and watchlist flows.

## What is implemented

- A seeded catalog stored in the source tree, with search and genre filtering.
- Local profile, watchlist, history, and download-state flows.
- Watch-party event sync between same-origin tabs using BroadcastChannel and browser storage events.
- API settings for optional catalog metadata configuration.

The catalog is mock data. Offline mode and downloads are local UI state; this repository does not include a production streaming backend or video-download service. Watch-party sync works only between pages on the same origin in a compatible browser.

## Run locally

Use a current Node.js LTS release:

    npm install
    npm run dev

Then open the local URL printed by Vite. Type-check the app and make a production build with:

    npm run lint
    npm run build

The default UI can be explored without API credentials. Optional AI Studio runtime variables are documented in **.env.example**. Do not commit real keys.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Use the included issue and pull request templates for reproducible reports and focused changes.

## License

No license file is present in this repository. Add a license before inviting reuse or redistribution.

