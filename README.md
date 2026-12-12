# OMNIX frontend

The OMNIX frontend is a React, TypeScript, and Vite community-operations dashboard prototype for Florida State Roleplay.

## Run locally

```sh
npm install
npm run dev
```

Run the production build with `npm run build`.

## Prototype scope

The current interface uses sample data for departments, staff, applications, and systems. Application status changes are held in browser memory and reset on refresh. The assistant is a UI preview, not a connected AI provider, and no Discord, ER:LC, or application data is connected. A backend, authentication, persistence, and integration setup are still needed before using this for real community operations.

The supplied AI logo is served from `public/omnix-logo.png`. The light/dark appearance preference is saved locally in the browser.
