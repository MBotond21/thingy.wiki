## Getting Started

### Prerequisites

1. Clone/download the [Backend Repository](https://github.com/BroGamesJaj/BackThingy) and follow its README for setup.
2. Ensure the backend runs on `http://localhost:3000`.
3. Internet connection is required for third-party music API access.

---

### Installation

```bash
npm install
```

### Running app

```bash
# Start the dev server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

---

## Developer Guide

### Project structure

```bash
├── public/      # Publicly availabe images stored
├── src/         # Source files and folders
    ├── assets/          # Static files
    ├── components/      # Reusable components
    ├── contexts/        # Global state management
    ├── pages/           # Route-level components
```

---

### API Communication

- Uses Fetch to interact with the backend at http://localhost:3000.

- Also uses Fetch to interact with a third-party API: <a href="https://developer.jamendo.com/v3.0/docs">Jamendo</a>

- Backend handles auth, playlists, and search functions.

- Sourced from the third-party API:
    - Tracks
    - Albums
    - Artists

---