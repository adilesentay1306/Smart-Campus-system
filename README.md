# Smart Campus Room Availability Checker

A single-page React + TypeScript prototype that lets users filter campus rooms by capacity and equipment and check time-slot availability against existing (fictional) bookings. All data is hardcoded in `src/fixtures.ts`; there is no backend, login or secrets.

## Setup

```bash
npm install        # or: npm ci
npm run dev        # start the dev server
```

## Tests and quality checks

```bash
npm test           # Vitest unit tests
npm run lint       # ESLint
npm run typecheck  # TypeScript
```

## Booking rules (AC1-AC6)

- AC1: start time must be in the future (fixed "now" = 09:30)
- AC2: duration must be > 0 and <= 120 minutes
- AC3: overlapping bookings are unavailable
- AC4: blocked rooms are unavailable
- AC5: checks never change existing bookings
- AC6: invalid input shows an understandable message

## Team workflow

Issue -> feature branch -> commit -> pull request -> human review -> merge.
Never push directly to `main`; every PR needs approval from a teammate and passing tests.
