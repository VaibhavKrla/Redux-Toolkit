# Project Context: Redux Media Search

## Core Tech Stack
- **Frontend:** React 19 (Vite)
- **State Management:** Redux Toolkit (@reduxjs/toolkit, react-redux)
- **Routing:** React Router DOM v7
- **Styling:** Tailwind CSS 4
- **API Handling:** Axios
- **Notifications:** React Toastify

## Architectural Decisions & Patterns
- **State Slices:** Located in `src/redux/features/`.
- **API Layer:** Centralized in `src/api/mediaApi.js` using environment variables for keys.
- **Components:** Functional components using `useDispatch` and `useSelector` hooks.

## Historical Context & Fixes
- **Import Typo Fix:** Resolved a critical typo where `searchSlice.js` was originally named `seachSlice.js`.
- **API Migration:** Migrated GIF functionality from the discontinued Tenor API to the GIPHY API (`v1/gifs/search`).
- **Git Safety:** `.env` and `error.txt` are explicitly ignored in `.gitignore` to protect API keys.

## Preferred Folder Structure
```text
src/
├── api/            # API request logic (Axios)
├── components/     # Reusable UI components
├── pages/          # Route-level components (Home, Collection)
└── redux/
    ├── store.js    # Store configuration
    └── features/   # Redux slices (search, collection)
```
