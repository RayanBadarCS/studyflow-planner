# StudyFlow

StudyFlow is an offline-first study planner for turning a large goal into one clear next action. It combines a lightweight task list, a focus timer, weekly progress, and a retrieval-practice prompt in a calm, responsive interface.

## Run

Open `index.html` in a modern browser. Tasks are stored in `localStorage`; no account or server is needed.

## Design principles

- One next action keeps planning concrete.
- A visible timebox makes starting easier.
- Progress measures consistency rather than hours.
- Retrieval practice closes the loop on each study block.
- All state stays in the browser by default.

## Security and privacy

Task text is escaped before it is rendered, and the app has no network calls, analytics, or third-party dependencies. Clearing completed tasks removes them from local storage.
