# Changelog

## 2026-11-29 · Online preview 0.2.0

- Added six-character rooms, seat assignment, invite link, lobby wait and automatic state polling.
- Added Node room API with server-side rule validation, turn authorization and revision checks.
- Added two-client API test for join and legal/illegal turns.
- Room state is in memory and will be lost on server restart; browser UI and cross-device flow need acceptance testing.

## 2026-11-29 · Preview 0.1.1

- Increased contrast and borders for navigation and secondary buttons.
- Clicking a valid destination now immediately ends movement and opens the wall-building phase; zero movement remains an explicit action.
- Replaced text-based corner dropdowns with a four-corner miniature board.
- Hid the internal random seed from setup and generate a fresh value on each game start.
- Online rooms remain a separately scoped server feature; no room code is advertised in this local build.

## 2026-11-29 · Preview 0.1.0

- Built 9 × 9 board, local setup, four skills, three AI difficulty settings, territory scoring, save/restore and replay.
- Added accessible SVG controls, responsive layout and English/Chinese text.
- Ran 22 Node rule tests, all passing.
- Browser visual review remains pending because loopback preview timed out in the authoring environment.
