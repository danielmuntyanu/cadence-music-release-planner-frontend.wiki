# Features

## Artists

| Feature | Details |
|---|---|
| Artist profiles | Name, bio, avatar and banner images |
| Image upload | Client-side type and size check before upload; the server resizes and strips metadata |
| Artist page | Profile plus the artist's releases |

## Releases

| Feature | Details |
|---|---|
| Release list | Grid or list view, one column on phones, two on desktop |
| Search, filters, sort | Title search, phase, type, artist; sorting in a bottom sheet on mobile |
| URL-synced state | Every filter, sort and page number lives in the query string |
| Horizontal cards | Artwork, artists, phase, progress bar `done / total` songs; the whole card is a link, menus stay clickable |
| Quick actions | Change phase, edit, delete — from the card menu |
| Release header | Cover with zoom, download original and replace buttons |
| Overview tab | Details and artists on the left, notes on the right (up to 10 000 characters, links clickable) |
| Inline editing | Click a field, edit, Enter to save, Esc to cancel; only one editor open at a time |

## Tracklist and songs

| Feature | Details |
|---|---|
| Drag-and-drop order | Optimistic update; rolls back on failure, reloads if the list changed elsewhere |
| Play from the list | Play button in the track number cell |
| Song statuses | Writing → Arrangement → Recording → Mixing & Mastering → Done, each with its color and icon |
| Song dialog | View and edit modes, status menu, explicit flag, ISRC, lyrics |
| Lyrics | Copy and edit buttons, a large editor for long texts |
| Release progress | Derived from song statuses, shown on cards and the header |

## Audio files

| Feature | Details |
|---|---|
| Direct upload | Browser → signed URL → storage; the API never streams the file |
| Progress and cancel | Real upload progress, cancel at any moment |
| Versions | Several files per song, newest first |
| Primary file | One file marks the version used for release playback |
| Download | Original file with the original name, via a short-lived link |

## Global player

```mermaid
---
config:
  theme: neo-dark
  look: neo
---
flowchart LR
    T[Play from tracklist] --> Q1[Queue: primary file<br/>of every song]
    S[Play in song dialog] --> Q2[Queue: all versions<br/>of one song]
    Q1 --> P[PlayerBar]
    Q2 --> P
    P --> N[Next / Previous]
    P --> R[Repeat]
    P --> X[Stops on logout]
```

| Detail | Behaviour |
|---|---|
| Persistent | Survives navigation between pages |
| Previous | Restarts the track if more than 3 seconds have played, otherwise goes back |
| Expired link | Requests a fresh URL once and continues from the same position |
| Layout | Fixed footer; dialogs and snackbars are lifted above it automatically (`--player-bar-height`) |

## Interface

| Feature | Details |
|---|---|
| Themes | Studio Dark and Daylight |
| Responsive | Separate layouts for phone, tablet and desktop |
| Feedback | Snackbars for success and errors, loading states on every async button |
| Consistent icons | One icon map for the whole app |
| Accessibility | Labels on icon buttons, keyboard-friendly dialogs and inline editors |
