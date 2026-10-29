# Cadence — Frontend

> **The release workspace for independent musicians.**
> Every release, every track, every file — in one place.

A Vue 3 single-page app for managing artists, releases, tracklists, audio versions and artwork, with a global audio player and inline editing. Responsive from phone to desktop, with dark and light themes.

The API lives in its own repository: **[cadence-backend](https://github.com/danielmuntyanu/cadence-music-release-planner-backend/wiki)**.

<img width="1024" height="640" alt="home" src="https://github.com/user-attachments/assets/7e88ea56-04b7-489a-91c2-86113c39b199" />

---

## Highlights

| | |
|---|---|
| 🎧 **Global player** | Play a release in tracklist order or compare versions of one song; music keeps playing across pages, with previous, next and repeat |
| ⬆️ **Direct uploads** | Masters up to 500 MB go straight from the browser to private storage, with progress and cancel |
| ✏️ **Inline editing** | Every field on the release page edits in place: one editor at a time, Enter to save, Esc to cancel |
| ↕️ **Drag-and-drop tracklist** | Optimistic reordering, with keyboard alternatives and recovery when another tab changed the list |
| 🔗 **Shareable filters** | Search, filters, sort and page live in the URL: reload, share or go back without losing them |
| 🔒 **No tokens in JavaScript** | Auth lives in HttpOnly cookies; one refresh request covers any number of parallel `401`s |
| 📱 **Responsive** | Layouts designed for phone, tablet and desktop separately, not just squeezed |
| 🌗 **Two themes** | “Studio Dark” and a soft lavender “Daylight” theme |

## Wiki pages

| Page | Contents |
|---|---|
| [Get Started](Get-Started) | Install, local HTTPS, environment, scripts |
| [Architecture](Architecture) | Project structure, layers and patterns |
| [Features](Features) | What the app does and the details behind it |
| [User Flow](User-Flow) | How a musician moves through the app |
| [Security](Security) | Cookie-based sessions, refresh, CSRF, safe rendering |
| [Testing](Testing) | Tools, conventions and coverage |

## Stack at a glance

| Area | Technology |
|---|---|
| Framework | Vue 3 (`<script setup>`) · Vite |
| UI | Vuetify 4 components · Tailwind CSS 4 utilities · Material Design Icons |
| State | Pinia (setup stores) |
| Routing | Vue Router, nested routes for tabs |
| HTTP | Axios with interceptors |
| Drag and drop | vue-draggable-plus (SortableJS) |
| Tests | Vitest · Vue Test Utils · jsdom · Playwright |
| Code quality | ESLint · Oxlint · Prettier |
