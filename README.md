# Test-Project

A Node.js project in early setup. The goal is to build a web application with TypeScript and Next.js (App Router).

## Status

This repository is in the initial setup phase. Core application code, configuration, and scripts are not yet in place.

## Tech Stack

| Category | Technology |
|----------|------------|
| Runtime | Node.js |
| Language | TypeScript (planned) |
| Framework | Next.js — App Router (planned) |
| UI | React (planned) |
| Package manager | npm |
| Environment variables | [dotenv](https://github.com/motdotla/dotenv) |

## Prerequisites

- [Node.js](https://nodejs.org/) (v12 or later)
- npm (included with Node.js)

## Getting Started

1. Clone the repository:

   ```bash
   git clone <repository-url>
   cd Test-Project
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create a `.env` file in the project root for local environment variables (optional):

   ```bash
   cp .env.example .env
   ```

   > Add a `.env.example` file when you define required variables so others know what to configure.

## Scripts

| Command | Description |
|---------|-------------|
| `npm install` | Install project dependencies |
| `npm test` | Run tests (not configured yet) |

Planned scripts once Next.js is set up:

```bash
npm run dev    # Start development server
npm run build  # Production build
npm run start  # Start production server
npm run lint   # Run ESLint
```

## Project Structure

```
Test-Project/
├── cursor.md          # Cursor AI project context
├── package.json       # Project metadata and dependencies
├── package-lock.json
└── README.md
```

Planned structure:

```
Test-Project/
├── src/
│   └── app/           # Next.js App Router pages & layouts
├── public/            # Static assets
├── tsconfig.json
└── ...
```

## Development

- Follow existing patterns in the codebase before introducing new ones.
- Keep changes focused and minimal.
- Ask before adding new dependencies.

For AI-assisted development in Cursor, see [`cursor.md`](./cursor.md).

## License

ISC
