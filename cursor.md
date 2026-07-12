# Test-Project — Cursor AI Context

This file provides project context for Cursor AI. Reference it in chat with `@cursor.md`.

## Project Overview

- **Name:** Test-Project
- **Description:** A Node.js web application built with TypeScript and Next.js.
- **Status:** Initial setup

## Tech Stack

- **Runtime:** Node.js
- **Language:** TypeScript
- **Framework:** Next.js (App Router)
- **UI:** React
- **Package manager:** npm
- **Styling:** (e.g. Tailwind CSS — add when configured)
- **Database:** (if any)

## Project Structure

```
Test-Project/
├── cursor.md
├── src/
│   └── app/           # Next.js App Router pages & layouts
├── public/            # Static assets
├── package.json
└── tsconfig.json
```

## Coding Conventions

- Match existing patterns in the codebase before adding new ones.
- Keep changes focused and minimal.
- Prefer clear names over short or cryptic ones.
- Add comments only for non-obvious logic.

## AI Instructions

When working in this project:

1. Read surrounding code before making changes.
2. Reuse existing utilities and patterns instead of duplicating logic.
3. Do not modify unrelated files.
4. Ask before adding new dependencies.
5. Run tests or lint checks when they exist.

## Commands

```bash
npm install        # Install dependencies
npm run dev        # Start Next.js dev server
npm run build      # Production build
npm run start      # Start production server
npm run lint       # Run ESLint
```

## Notes

- Update this file as the project evolves.
- For advanced rules, use `.cursor/rules/*.mdc` files.
