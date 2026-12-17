# Plan With Love

Plan With Love is a React app for browsing sample tour destinations. Each card shows a photo, a price in rupees, and a short description.

## Features

- **Read more / show less:** Expand or collapse each description independently.
- **Not Interested:** Remove a tour from the current list.
- **Refresh:** When all tours are removed, click **Refresh** to restore the original list without reloading the page.

## Tech stack

React 18, JavaScript, CSS, and Create React App. Tour data lives in the project, so no backend or API key is required. Photos load from the CodeHelp CDN.

## Run locally

Install Node.js and npm, then run:

```bash
git clone https://github.com/rahulsingh157/Plan-With-Love.git
cd Plan-With-Love
npm ci
npm start
```

Open [http://localhost:3000](http://localhost:3000). Run `npm run build` to create a production build in `build/`.

## How it works

- [App.js](src/App.js) holds the tour list in React state, removes tours by ID, and restores the original list.
- [Tours.js](src/components/Tours.js) renders reusable cards and passes tour data and the removal handler as props.
- [Card.js](src/components/Card.js) manages its own expanded or collapsed description.
- [data.js](src/data.js) stores the sample destinations. Prices are examples, not live offers.

## Try it

1. Expand one card and check that the others stay collapsed.
2. Remove a tour and check that only that card disappears.
3. Remove the rest, then click **Refresh** to restore the list.
