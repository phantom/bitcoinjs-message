# Repository instructions

## Purpose
This CommonJS package signs and verifies Bitcoin messages, including asynchronous signers and Electrum-compatible SegWit signatures.

## Layout
- `index.js` contains the implementation.
- `index.d.ts` defines the TypeScript API.
- `test/` contains Tape unit tests.

## Commands
- Install dependencies: `npm install`
- Run lint and unit tests: `npm test`
- Run unit tests only: `npm run unit`
- Run StandardJS lint only: `npm run standard`
- Run coverage: `npm run coverage`

## Constraints
Keep the JavaScript implementation and `index.d.ts` API aligned. Code style is enforced by StandardJS, and tests use Tape.
