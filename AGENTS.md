# Agent Guide

## Project Shape

- This is a client-side React app built with Create React App (`react-scripts`). There is no configured backend, router, or state-management library; don't introduce one without a feature need.
- `src/index.js` mounts the app in React Strict Mode and imports the global stylesheet. `src/App.js` is the app entry point, `src/index.css` holds global styles, and `public/` contains static assets and the HTML template.
- The app is currently a small scaffold: `src/App.js` contains sample friend records but renders no UI. Treat that data as a starting example, not as a backend contract or proof of balance semantics.
- Keep the implementation simple while the app is small. Extract components into `src/` when doing so makes UI or behavior easier to understand and test.

## Development Checks

- `npm start` runs the local development server.
- `npm run build` checks and produces a production build.
- `npm test -- --watchAll=false` runs the Create React App test runner once. Add focused tests for meaningful state transitions and bill-splitting calculations; this repository does not define a separate lint script.
- See [README.md](README.md) for the scaffold's setup and command details. Check `package.json` before relying on additional scripts or dependencies.

## Implementation Conventions

- Use the existing JavaScript and React setup; there is no TypeScript configuration. Follow nearby formatting: functional components, double-quoted imports/strings, semicolons, and two-space indentation.
- Keep global resets, theme tokens, and shared element styles in `src/index.css`; use clear component-level class names for feature-specific styling. No CSS framework or component library is configured.
- Keep interactive state in React and avoid mutating arrays or objects in state. Derive displayed totals and balances from numeric values instead of maintaining duplicate computed state.
- For money-related behavior, make payer, amount, and balance meaning explicit in the UI and calculations. Validate user-entered values and cover edge cases such as zero totals before presenting a result.
- Use semantic HTML, associated form labels, keyboard-operable controls, and responsive layouts when adding UI. Preserve the existing palette and CSS variables unless the feature calls for a deliberate design change.
- Prefer the dependencies already installed. Add a package only when it solves a concrete need that the existing platform cannot address cleanly.
