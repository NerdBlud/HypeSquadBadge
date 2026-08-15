# Nerdblud HypeSquad Switcher

![Nerdblud HypeSquad Preview](./preview.png)

A seamless, native-UI integrated automation script to modify or remove your Discord HypeSquad badge directly within the client. [**Click to view source**](https://github.com/nerdblud/HypeSquadBadge/raw/master/script.js) (designed for browser console or userscript managers).

**Account Security Standards**: This script is built with zero-token-extraction architecture. It does not scrape, log, or require your authorization token. Instead, it natively piggybacks on Discord's internal `HTTPUtils` network stack to send authenticated requests, ensuring maximum account safety.

---

## Usage Instructions

1. Open Discord in your web browser (or the desktop client with Developer Tools enabled).
2. Press `F12` (or `Ctrl+Shift+I`) to open the Developer Console.
3. Paste the contents of `script.js` into the console and press **Enter**.
4. A native Discord modal will appear on your screen, allowing you to seamlessly switch between Bravery, Brilliance, Balance, or remove your badge entirely.

---

## Project Architecture

This script is engineered to manipulate Discord's internal React component tree and module bundler. It is organized into the following logical flows:

* **Webpack Interceptor**: Hooks into `webpackChunkdiscord_app` to dump and search through Discord's active module cache without reloading the page.
* **Component Finder**: A highly optimized finder function (`WebpackFind`) that maps internal React UI components like `ExpressiveModal`, `Button`, `Text`, and the `Toast` notification system.
* **API Wrapper**: Locates Discord's `HTTPUtils` to wrap `POST` and `DELETE` requests directly to the `/hypesquad/online` endpoint.

---

## Technical Specifications

### 1. Native UI Integration
Instead of injecting clunky HTML/CSS overlays, this script dynamically constructs a React component using Discord's internal `jsx` engine. It renders a pixel-perfect `ExpressiveModal` that perfectly matches the client's design language, complete with hover states and active color outlines.

| HypeSquad House | Internal ID | HEX Color | Tagline |
| :--- | :--- | :--- | :--- |
| **Bravery** | `1` | `#9C84EF` | *Bold, daring, and adventurous* |
| **Brilliance** | `2` | `#F47B67` | *Confident, dedicated, and a lifelong learner* |
| **Balance** | `3` | `#45DDC0` | *Kind, easygoing, and always looking for a story* |

### 2. Implementation Details
* **Zero-Token Tech**: Avoids `localStorage` extraction entirely. By hooking into `HTTPUtils`, requests are inherently signed and authorized by the client's active session.
* **Native Toast Feedback**: Intercepts the `.currentToastMap.has(` module to trigger official Discord popup notifications (green success popups or red error popups) based on the API response payload.
* **React State Management**: Utilizes Discord's internal `useState` hooks to manage hover effects (`setHover`) and asynchronous loading states (`setPending`), preventing users from spamming the API while a request is in flight.

---

## External Dependencies

This tool relies strictly on Discord's internal Webpack modules and requires zero external libraries. It dynamically fetches native assets (like house icons directly from `cdn.discordapp.com`).

---

## Contribution Guidelines

Pull Requests are welcome. To contribute:
1. Open an issue to discuss proposed UI changes or identify API regressions.
2. Ensure any new features maintain the strict zero-token architecture. Do not introduce external dependencies or fetch requests outside of Discord's `HTTPUtils`.
3. Target the `master` branch for all submissions.

---

## Inspired By

Engineered specifically for the **Nerdblud** community.

---

## License

MIT License © 2026. See the `LICENSE` file for details.
