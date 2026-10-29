# Architecture

Components never talk to the API directly. Data flows through four thin layers, each with one job.

```mermaid
---
config:
  theme: neo-dark
  look: neo
---
flowchart LR
    V[Views & components<br/><i>render, user input</i>] --> ST[Pinia stores<br/><i>shared state</i>]
    V --> SV
    ST --> SV[Services<br/><i>one function per endpoint</i>]
    SV --> AX[api.js<br/><i>axios + interceptors</i>]
    AX --> API[(REST API)]
    SV --> M[Models<br/><i>DTO → app shape</i>]
    V --> C[Composables<br/><i>reusable logic</i>]
    V --> K[Constants<br/><i>enums, icons</i>]
```

## Project structure

```
src/
├── components/
│   ├── artists/      ArtistCard, ArtistFields, ArtistImagesSection…
│   ├── releases/     ReleaseCard, ReleaseHeader, ReleaseFiltersBar…
│   │   └── tabs/     ReleaseOverviewTab, ReleaseTracklistTab
│   ├── songs/        SongDialog, SongFilesSection, AudioUploader…
│   ├── player/       PlayerBar
│   ├── media/        ImageInput
│   ├── common/       EditableField, ExpandableText, CopyButton, DownloadButton…
│   └── landing/      Landing page sections
├── composables/      useSubmit, useInlineEdit, useImageUpload
├── constants/        release-phases, song-statuses, genres, icons…
├── models/           release.js, song.js, artist.js, page.js
├── services/         api.js, *.service.js
├── stores/           auth, artists, releases, player
├── utils/            date, song-format, audio-file, image-file, download…
├── views/            ArtistsView, ReleasesView, ReleaseDetailView…
└── test-utils/       mount helpers, fixtures
```

Tests live in `__tests__` folders next to the code they cover.

## Layers

| Layer | Rule | Example |
|---|---|---|
| **Services** | An exported object of arrow functions, one per endpoint; returns models, never raw responses | `songService.reorder(releaseId, songIds)` |
| **Models** | Pure functions turning DTOs into the app's shape, with safe defaults and enum fallbacks | `toRelease(dto)` clamps progress to 0–100, treats only a real `true` as explicit |
| **Stores** | Pinia setup stores: lean state, a `ready` flag, errors logged, not swallowed | `useReleasesStore`, `usePlayerStore` |
| **Composables** | Logic shared by several components | `useInlineEdit` — draft copy, save, one open editor per group |
| **Constants** | Frozen arrays mirroring backend enums, with labels, colors and icons | `SONG_STATUSES`, `RELEASE_PHASES`, `ICONS` |
| **Components** | Props down, events up; no API calls in presentational components | `ReleaseCard` emits `change-phase`, the view saves |

## Patterns

| Pattern | Where | Why |
|---|---|---|
| **Service layer** | `services/*.service.js` | Components stay unaware of URLs and HTTP |
| **Model mappers** | `models/*.js` | One place where server data is validated and normalised |
| **Nested routes for tabs** | `/releases/:id` → Overview, `/releases/:id/tracklist` | Tabs are linkable, survive reloads, work with the back button |
| **URL as state** | `ReleasesView` ↔ `useReleasesStore` | Filters and pagination are shareable; history is not flooded (`router.replace`) |
| **Latest-request guard** | stores and tabs | A slow old response cannot overwrite a newer one |
| **Optimistic updates** | tracklist reordering | Instant feedback; rollback or reload on failure |
| **Provide / inject** | `provideInlineEditGroup` | Only one inline editor open per page, with no prop drilling |
| **Global store + element hand-off** | `usePlayerStore` + `PlayerBar` | The `<audio>` element lives in the DOM once; any page controls it |
| **Single source of truth for icons** | `constants/icons.js` | The same action always looks the same |

## Styling: Vuetify + Tailwind

| Used for | Tool |
|---|---|
| Components: buttons, fields, dialogs, menus, chips | Vuetify 4 |
| Layout, spacing, typography, responsive grids | Tailwind 4 utilities |
| Colors | Vuetify theme tokens (`text-on-surface`, `rgb(var(--v-theme-primary))`) shared by both |

Both themes are defined once as Vuetify themes; Tailwind classes and custom CSS read the same tokens, so every screen switches themes consistently.
