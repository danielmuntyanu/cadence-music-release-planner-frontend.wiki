 # Security

Cadence uses **cookie-based JWT authentication**. The browser stores the tokens; JavaScript never sees them.
Server-side details are on the [backend Security page](https://github.com/danielmuntyanu/cadence-music-release-planner-backend/wiki/Security).

## Principles

| Principle | How |
|---|---|
| No tokens in JavaScript | Access and refresh tokens are `HttpOnly` cookies — nothing in `localStorage` or Pinia |
| Every request carries the session | `axios` with `withCredentials: true` |
| CSRF protection | Double-submit token: `XSRF-TOKEN` cookie → `X-XSRF-TOKEN` header |
| HTTPS only | Locally too (mkcert), so `Secure` cookies behave as in production |
| Safe rendering | No `v-html` with user content; links in notes are built as elements |
| Least knowledge | The UI knows only the current user's profile, not the session itself |

## Token refresh

```mermaid
---
config:
  theme: neo-dark
  look: neo
---
sequenceDiagram
    participant C as Components
    participant I as Axios interceptor
    participant A as API

    C->>I: GET /releases
    C->>I: GET /artists
    I->>A: requests (cookies attached)
    A-->>I: 401 · 401 (access token expired)
    I->>A: POST /auth/refresh (once)
    Note over I: the second 401 waits<br/>for the same refresh promise
    A-->>I: 200 · new cookies
    I->>A: retry both requests
    A-->>I: 200 · 200
    I-->>C: data
```

## Interceptor rules

| Rule | Why |
|---|---|
| Refresh only on `401` | `403` means “not allowed”, a refresh would not help |
| One shared refresh promise | Ten parallel failures → one refresh call |
| Each request retried once | No infinite loops |
| No refresh for auth endpoints (`NO_REFRESH_PATHS`) | Login, refresh and logout failures are final |
| Refresh failed → clear user and go to login | The session is really over |

## CSRF

```js
const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  withCredentials: true,     // send cookies cross-origin
  withXSRFToken: true,       // send the XSRF header cross-origin too
  xsrfCookieName: 'XSRF-TOKEN',
  xsrfHeaderName: 'X-XSRF-TOKEN',
})
```

A malicious site can make the browser send cookies, but it cannot read the `XSRF-TOKEN` cookie, so it cannot produce the header.

## Session lifecycle

| Event | Client |
|---|---|
| App start | `GET /users/me` — cookies decide if the user is signed in |
| Login | Server sets cookies; store saves the profile only |
| Logout | `POST /auth/logout`, player stopped, stores reset |
| Expired session | Interceptor refreshes silently; if it fails — login page |

## Files and media

| Concern | Handling |
|---|---|
| Private storage | Images and audio come through signed URLs that expire |
| Uploads | Type and size checked in the browser first; the server checks again |
| Upload URLs | Signed for one key, content type and size; valid 15 minutes |
| Downloads | Fresh 5-minute link per click, never stored |

## Rendering user content

| Content | Approach |
|---|---|
| Notes, bios, lyrics | Rendered as text; `ExpandableText` splits links out and creates `<a>` elements with `rel="noopener noreferrer"` |
| Links | Only `http` and `https` are turned into links |
| Inputs | Max lengths mirror the server's validation |
