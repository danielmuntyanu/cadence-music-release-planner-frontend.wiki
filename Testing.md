# Testing

## Results

| Metric | Value |
|---|---|
| Tests | **`810`** |
| Statement coverage | **`92.56%`** |

<img width="354" height="741" alt="testing-frontend" src="https://github.com/user-attachments/assets/6afda145-48a1-465a-aa25-6b5eb9f33f4e" />


## Stack

| Tool | Role |
|---|---|
| Vitest | Test runner, mocks, fake timers |
| Vue Test Utils | Mounting components, finding elements, triggering events |
| jsdom | Browser environment in Node |
| @vitest/coverage-v8 | Coverage report |
| Playwright | End-to-end tests in a real browser |

## What is tested

| Level | What it proves | Examples |
|---|---|---|
| **Models** | DTOs map safely, defaults and fallbacks work | `release.spec.js`, `song.spec.js` |
| **Utils** | Formatting, file checks, date handling | `song-format.spec.js`, `audio-file.spec.js` |
| **Services** | Correct URLs, payloads, mapping of responses | `song.service.spec.js` |
| **Stores** | State changes, stale responses ignored, errors reported | `player.spec.js`, `releases.spec.js` |
| **Composables** | Shared logic in isolation | `useInlineEdit.spec.js`, `useSubmit.spec.js` |
| **Components** | Rendering, events, edge cases | `ReleaseCard.spec.js`, `AudioUploader.spec.js`, `SongDialog.spec.js` |
| **Views** | Pages wired together: loading, errors, snackbars | `ReleaseDetailView.spec.js` |

## Conventions

| Convention | Why |
|---|---|
| Tests next to code in `__tests__` | Easy to find, moved together |
| Mount with real Vuetify | Tests see what users see |
| Find by role, label or text, not by CSS internals | Tests survive restyling |
| Services mocked at the module boundary | Components tested without HTTP |
| Fake timers for the player and debounce | Deterministic, fast |
| One behaviour per test, named as a sentence | A failure explains itself |

## Running

```bash
# Watch mode
npm run test:unit

# One run with coverage → coverage/index.html
npx vitest run --coverage

# One file
npx vitest run src/components/releases/__tests__/ReleaseCard.spec.js

# End-to-end
npm run test:e2e
```
