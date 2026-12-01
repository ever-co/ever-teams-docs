---
id: extensions
title: Browser Extensions
sidebar_label: Browser extensions
sidebar_position: 4
description: Ever Teams browser extension for Chrome (Manifest V3).
---

# Browser Extensions

The Ever Teams browser extension (`apps/extensions`) enables quick time tracking from any browser tab.

## Key Details

| Property      | Value                            |
| ------------- | -------------------------------- |
| **Framework** | [Plasmo](https://www.plasmo.com) |
| **Manifest**  | Chrome MV3                       |
| **Browsers**  | Chrome (only build target)       |
| **Styling**   | Tailwind CSS                     |

## Features

- ✅ Quick timer start/stop from any tab
- ✅ Task selection and switching
- ✅ Current task status display
- ✅ Time tracking summary
- ✅ Quick links to web app

## Architecture

```
apps/extensions/
├── background.ts      # Service worker (timer logic, API calls)
├── popup.tsx           # Extension popup UI
├── options.tsx         # Options page (API and web app addresses)
├── components/         # UI components
├── lib/                # API client, session store, i18n
├── locales/            # Translations
├── hooks/              # Extension-specific hooks
├── typescript/         # TypeScript utility types
└── misc/               # Utility functions
```

### Components

| Component         | Purpose                                           |
| ----------------- | ------------------------------------------------- |
| **background.ts** | Service worker for background timer and API sync  |
| **popup.tsx**     | Main extension popup with timer and task controls |
| **options.tsx**   | Options page: the API and web app addresses       |

## Development

```bash
cd apps/extensions
yarn install
yarn dev
```

### Loading in Chrome

1. Go to `chrome://extensions`
2. Enable **Developer mode**
3. Click **Load unpacked**
4. Select `apps/extensions/build/chrome-mv3-dev`

The steps above load the Chrome (Manifest V3) development build. The same walkthrough also appears in [Installation](../getting-started/installation.md#run-the-browser-extension).

### Production Build

```bash
yarn build
```

From the monorepo root, `yarn build:extensions` builds the extension too (see the [build scripts reference](../getting-started/installation.md#build-scripts-reference)).

## Related Pages

- [Time Tracking](../features/time-tracking.md) — time entries record where they were tracked, including from the extension
- [Applications](./index.md) — how the extension fits with the web, mobile and desktop apps
- [Monorepo Structure](../architecture/monorepo.md) — where `apps/extensions` sits among the other apps and shared packages

## CI/CD

- `extensions.dev.yml` — On push to `develop`, builds and zips the Chrome MV3 extension (`yarn build -- --zip`)
- `extensions.prod.yml` — The same build on push to `main`. Its store-publish step (`PlasmoHQ/bpp`) is commented out, so nothing is submitted to a browser store
