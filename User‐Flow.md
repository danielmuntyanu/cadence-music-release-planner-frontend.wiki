# User Flow

From the first visit to a playable release. After login the musician lands on **`/artists`**.

```mermaid
---
config:
  theme: neo-dark
  look: neo
---
flowchart TD
    L([Landing page]) --> A{Has an account?}
    A -- No --> SU[Sign up]
    A -- Yes --> LI[Log in]
    SU --> AR
    LI --> AR

    AR["/artists<br/>Artist list"] --> NA[Create artist]
    NA --> AD
    AR --> AD["/artists/:id<br/>Artist page"]

    AD --> NR[Create release]
    AR --> RL["/releases<br/>Release list"]
    RL --> NR
    NR --> RD
    RL --> RD["/releases/:id<br/>Overview tab"]
    AD --> RD

    RD --> ED[Edit details inline<br/>Replace cover · Notes]
    RD --> TL["/releases/:id/tracklist<br/>Tracklist tab"]

    TL --> AS[Add songs]
    TL --> DR[Drag to reorder]
    TL --> PL[Play release]
    TL --> SD[Song dialog]

    SD --> ST[Change status]
    SD --> LY[Write lyrics]
    SD --> UP[Upload audio versions]
    UP --> PR[Mark primary file]
    PR --> PL
    SD --> DL[Download a version]
```

## Routes

| Route | View | Access |
|---|---|---|
| `/` | Landing | Public |
| `/login`, `/register` | Auth forms | Guests only |
| `/artists` | Artist list — **home after login** | Signed in |
| `/artists/:id` | Artist page | Signed in |
| `/releases` | Release list with filters | Signed in |
| `/releases/:id` | Release — Overview tab | Signed in |
| `/releases/:id/tracklist` | Release — Tracklist tab | Signed in |

<!-- TODO: check the exact login/register paths in router/index.js -->

## Typical session

| Step | The musician… | The app… |
|---|---|---|
| 1 | Logs in | Sets session cookies, opens `/artists` |
| 2 | Opens an artist | Shows the profile and their releases |
| 3 | Creates a release | Opens it on the Overview tab |
| 4 | Fills in details | Saves every field inline, one at a time |
| 5 | Adds songs on the Tracklist tab | Numbers them, updates progress |
| 6 | Uploads a mix | Sends it straight to storage with progress |
| 7 | Moves a song to *Done* | Updates the release progress bar |
| 8 | Presses play | Plays the whole release in tracklist order |

## Guards

| Situation | Result |
|---|---|
| Guest opens a private route | Redirect to login, then back to the requested page |
| Signed-in user opens login or register | Redirect to `/artists` |
| Session expires and cannot be refreshed | Redirect to login |
| A release of another user | “Not found” — the API never reveals it exists |
